# Fidelidade API — Layon Dev
Cartão fidelidade com selos para vitrine de roupas e cardápio (sublink por loja).
- Rodar local: `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python app.py` (porta 5000)
- PIN da loja (carimbo/resgate): env `LOJA_PIN`, padrão demo `1234` — trocar no Render.
- Render free: Blueprint a partir deste repo/pasta; disco efêmero (SQLite pode zerar em redeploy).
- Google Wallet: aguardando conta de emissor. Apple Wallet: requer Apple Developer.
