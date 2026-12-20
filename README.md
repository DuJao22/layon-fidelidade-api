# Fidelidade API — Layon Dev
Cartão fidelidade com selos para vitrine de roupas e cardápio (sublink por loja).
- Rodar local: `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python app.py` (porta 5000)
- PIN da loja (carimbo/resgate): env `LOJA_PIN`, padrão demo `1234` — trocar no Render.
- Hospedagem (decisão de João): serviço/produto no **Render** (Blueprint a
  partir deste repo/pasta) e banco durável **fora do Render, no SQLite
  Cloud** — ver "Banco no SQLite Cloud" abaixo. Sem a connection string,
  roda em SQLite local efêmero (só dev/transição; pode zerar em redeploy).
- Google Wallet: aguardando conta de emissor. Apple Wallet: requer Apple Developer.

## Google Wallet (passe nativo)
Endpoint `GET /api/cartoes/<codigo>/wallet/google` gera o link "Salvar no Google Wallet"
(JWT RS256 com LoyaltyClass/LoyaltyObject: loja, selos, prêmio, QR e locations/geofence).
Sem as envs abaixo responde 503 listando o que falta — não é limitação de hospedagem:
- `GOOGLE_WALLET_ISSUER_ID` — ID do emissor no Google Pay & Wallet Console
- `GOOGLE_WALLET_SERVICE_ACCOUNT_JSON` — JSON do service account (ou base64 dele)
- `GOOGLE_WALLET_LOJA_LOCATIONS_JSON` (opcional) — `{"slug":[lat,lng]}` para o passe
  aparecer na tela bloqueada quando o cliente estiver perto da loja
Apple Wallet segue exigindo certificado Apple Developer pago; no iPhone o caminho
atual é "Adicionar à Tela de Início" (PWA) nos apps.

## Self-service (Kiwify -> token de cadastro -> loja dinâmica -> painel)

Produto Kiwify de R$ 100 único; primeiros 30 sem mensalidade, depois
R$ 29,90/mês. Implementação em `selfservice.py` (importado por `app.py`;
os endpoints do cartão fidelidade não mudam). Fluxo: compra aprovada ->
webhook assinado ocupa vaga e gera token de uso único (7 dias, só o hash
SHA-256 no banco) -> lojista cadastra a loja em `/ativar/<token>` nos apps
-> loja dinâmica entra no ar na hora no sublink `/<slug>` com cartão em
`/<slug>/cartao`. Reembolso/chargeback desativa a loja, invalida o token
e libera a vaga. Pix/boleto gerado só registra, não libera nada.

### Endpoints
- `POST /api/webhooks/kiwify?signature=<hmac-sha1-hex>` — webhook da Kiwify
  (idempotente por `order_id` + `webhook_event_type`)
- `GET /api/vagas` — `{ocupadas, total: 30, restantes, sem_mensalidade_disponivel}`
  contando só pedidos aprovados ativos
- `GET /api/ativar/<token>` — `status: valido|expirado|usado|invalido`,
  e-mail mascarado e expiração (rate limit 30/min por IP)
- `POST /api/ativar/<token>/concluir` — cria a loja (nicho
  `roupa|hamburgueria`, slug, cor com contraste garantido, WhatsApp
  normalizado com 55, prêmio/meta, senha do painel, 1–50 produtos) e
  queima o token; slug repetido = 409, inválido/reservado = 400
- `GET /api/lojas-dinamicas/<slug>` — público, só loja ativa (inativa = 404
  "loja indisponível"); devolve loja + produtos para o frontend renderizar
- `POST /api/painel/login` `{slug, email, senha}` — JWT HS256 de 7 dias
  (rate limit 30/min por IP)
- `GET|PUT /api/painel/loja` com `Authorization: Bearer <jwt>` — ver/editar
  nome, cidade, cor, WhatsApp, Instagram, prêmio, meta e produtos
  (a lista de produtos enviada substitui a atual, validada)

### Variáveis de ambiente
- `SQLITE_CLOUD_CONNECTION_STRING` — connection string do banco durável no
  SQLite Cloud (fora do Render). Declarada no `render.yaml` com
  `sync: false`: o valor é colado pelo próprio João no painel do Render,
  nunca no repo/chat. Definida = banco no SQLite Cloud; ausente = SQLite
  local efêmero de dev/transição. Ver "Banco no SQLite Cloud".
- `KIWIFY_WEBHOOK_TOKEN` — **obrigatória** para o webhook: token longo e
  aleatório cadastrado na Kiwify, usado como chave do HMAC-SHA1 sobre o
  corpo cru. Sem ela o webhook responde 503 honesto; assinatura errada, 401.
  Guardar só no Render, nunca no repo/chat.
- `PAINEL_SECRET` — segredo do JWT do painel (32+ caracteres). Sem ela, é
  derivado do `KIWIFY_WEBHOOK_TOKEN`; sem nenhuma das duas, login = 503.
- `LOJA_PIN` — PIN de carimbo/resgate do cartão (padrão demo `1234`, trocar).
- `DATABASE_PATH` — caminho do SQLite **local de fallback** (padrão:
  `fidelidade.db` ao lado do app; no Render, `/tmp/fidelidade.db`). Só é
  usado quando `SQLITE_CLOUD_CONNECTION_STRING` não está definida.
- `KIWIFY_WEBHOOK_DEBUG_TOKEN=1` — **só teste local**: inclui o token de
  cadastro na resposta do webhook. Nunca ligar em produção.
- `VITRINE_URL` / `CARDAPIO_URL` (opcionais) — bases dos apps usadas nos
  links de ativação/loja/cartão (padrão: os domínios demo atuais na Vercel).
- Google Wallet (opcionais, ver seção acima): `GOOGLE_WALLET_ISSUER_ID`,
  `GOOGLE_WALLET_SERVICE_ACCOUNT_JSON`, `GOOGLE_WALLET_LOJA_LOCATIONS_JSON`.

### Cadastrar o webhook na Kiwify
1. Definir `KIWIFY_WEBHOOK_TOKEN` (token longo aleatório) e `PAINEL_SECRET`
   nas envs do serviço no Render e fazer o deploy.
2. Na Kiwify: **Apps -> Webhooks -> Criar webhook**.
3. URL: `https://<servico>.onrender.com/api/webhooks/kiwify`
4. Selecionar o produto de R$ 100 e os gatilhos: **compra aprovada**,
   **compra reembolsada**, **chargeback**, **Pix gerado** e **boleto gerado**
   (assinatura/mensalidade entra quando o produto pós-30 existir).
5. Colar o **mesmo token** do passo 1 no campo de token do webhook.
6. Usar **Testar Webhook** no painel e conferir a resposta 200; a Kiwify não
   tem sandbox, então a primeira venda real também deve ser conferida no
   dashboard antes de anunciar automação total.

## Banco no SQLite Cloud

Decisão de João: a página/serviço fica hospedado no **Render** e o banco
durável fica **fora do Render, no SQLite Cloud** (o disco do Render free é
efêmero e zeraria pedidos, tokens e lojas em redeploy). A camada em
`database.py` seleciona o backend pela env: com
`SQLITE_CLOUD_CONNECTION_STRING` definida, conecta no SQLite Cloud com o
driver oficial `sqlitecloud`; **sem a env, o serviço roda em SQLite local
efêmero (`DATABASE_PATH`) — só dev/transição**, sem durabilidade.

> Histórico da conta: na conta do João, a criação de projetos no SQLite
> Cloud estava desativada e ele decidiu esperar a liberação. Não assuma
> que já liberou: o passo 1 abaixo só funciona quando a conta liberar.

Passo exato para o João ligar o banco durável:

1. Quando a conta liberar, entrar no **SQLite Cloud** e criar o
   projeto/banco deste serviço.
2. No painel do SQLite Cloud, copiar a **connection string** do banco.
3. Colar **ele mesmo** (nunca pelo chat, nunca no repo) no Render:
   serviço `layon-fidelidade-api` -> **Environment** ->
   `SQLITE_CLOUD_CONNECTION_STRING` -> colar o valor -> salvar. No
   `render.yaml` ela está declarada com `sync: false` justamente para o
   valor viver só no painel (idem `KIWIFY_WEBHOOK_TOKEN` e
   `PAINEL_SECRET`).
4. Fazer o **redeploy** do serviço no Render.
5. Conferir `GET /api/health`: deve responder `"banco": "sqlite-cloud"`.
   Se responder `"banco": "sqlite3-local"`, a env não chegou ao serviço
   (nome errado ou redeploy pendente) e ele segue no banco efêmero. O
   health nunca expõe a connection string nem o host — só o nome do
   backend.

As tabelas são criadas com `CREATE TABLE IF NOT EXISTS` na primeira
conexão, então o banco novo no SQLite Cloud sobe vazio e se inicializa
sozinho. Dados que estiverem só no SQLite local efêmero **não** migram
automaticamente: ligar o SQLite Cloud antes de ter cliente pagante
evita perda.

### Testes
`python -m unittest test_selfservice -v` — Flask test_client + SQLite
temporário + envs de teste; cobre assinatura, idempotência, Pix sem
liberação, token (status/reuso/expiração), cadastro roupa e hamburgueria,
slug, loja pública, login/edição, reembolso/chargeback, vagas pós-30,
regressão do cartão fidelidade e a seleção de backend (sem env = local;
com env fictícia + driver mockado, sem rede = sqlite-cloud, incluindo
health sem vazar a env).

### Limites honestos do gratuito
- **Sem a connection string, o banco é efêmero:** no fallback local do
  Render free, redeploy pode zerar pedidos, tokens e lojas. O caminho
  durável decidido é o SQLite Cloud (seção acima) — ligar antes de ter
  cliente pagante; enquanto a conta não liberar a criação de projetos,
  tratar todo dado local como descartável.
- **E-mail ainda não é enviado de verdade:** o link de ativação é gravado em
  `outbox_emails` (com os links `/ativar/<token>` dos dois domínios) para o
  provedor transacional futuro. Até lá, entregar o link pela página de
  obrigado/WhatsApp assistido — não prometer e-mail automático.
- **Fotos de produto** são só URLs (`imagem_url` http/https ou vazia); upload
  com armazenamento permanente ainda não existe.
- **Render free hiberna:** o ping do UptimeRobot mitiga; o webhook é
  idempotente, então reenvio da Kiwify não duplica vaga nem token.
