# Fidelidade API — Layon Dev
Cartão fidelidade com selos para vitrine de roupas e cardápio (sublink por loja).
- Rodar local: `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python app.py` (porta 5000)
- PIN da loja (carimbo/resgate): env `LOJA_PIN`, padrão demo `1234` — trocar no Render.
- Render free: Blueprint a partir deste repo/pasta; disco efêmero (SQLite pode zerar em redeploy).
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
