# CryptoCard PWA — Documentação Completa

## Visão Geral
App PWA (Progressive Web App) completo para Android/iOS/Desktop que:
- Lê QR Code de endereços de carteiras cripto
- Consulta saldo em tempo real via BlockCypher API
- Emite cartões virtuais de crédito e débito
- Integra com Lithic, Marqeta e Stripe Issuing
- Funciona offline (Service Worker)
- Instalável como app nativo

---

## Funcionalidades

### Autenticação
- Cadastro e login local (localStorage seguro)
- Demo: `admin@demo.com` / `demo1234`
- Sessão persistente entre acessões

### Leitura de QR Code
- Câmera nativa via html5-qrcode
- Detecção automática de rede (BTC, ETH, LTC, DOGE, SOL, BNB)
- Input manual de endereço como fallback
- Formatos suportados: `bitcoin:addr`, `ethereum:addr`, endereço puro

### Consulta de Saldo
- **BlockCypher API** (redes suportadas): BTC, ETH, LTC, DOGE
- **CoinGecko** para conversão USD e BRL em tempo real
- Histórico de transações (últimas 10)
- Atualização automática

### Cartões Virtuais
- **Débito**: gasto direto do saldo cripto
- **Crédito**: limite baseado em colateral cripto
- Exibe: número completo, validade, CVV, nome do titular
- Flip animado para revelar CVV
- Toggle para ocultar/revelar dados sensíveis

### Integrações de Emissão

#### Lithic.com (recomendado para produção)
```
API Key → Settings → Lithic
Endpoint: https://sandbox.lithic.com/v1 (sandbox)
Endpoint: https://api.lithic.com/v1 (produção)
Docs: https://docs.lithic.com
```

#### Marqeta.com
```
Application Token + Master Access Token → Settings → Marqeta
Endpoint: https://sandbox.marqeta.com/v3 (sandbox)
Endpoint: https://api.marqeta.com/v3 (produção)
Docs: https://www.marqeta.com/docs
```

#### Stripe Issuing
```
⚠️ Requer backend seguro (Node.js/Python/etc.)
Stripe secret keys NUNCA devem ficar no client-side
Configure um proxy backend que receba requests do app
Docs: https://stripe.com/docs/issuing
```

---

## Configuração BlockCypher

1. Acesse https://www.blockcypher.com
2. Crie uma conta gratuita
3. Copie seu API Token
4. No app: Configurações → BlockCypher → Cole o token
5. O plano gratuito permite 200 requests/hora

**Sem token**: 3 requests/hora (suficiente para demos)

---

## Deploy para Produção

### Vercel (recomendado)
```bash
npm install -g vercel
vercel --prod
```

### Netlify
```bash
netlify deploy --prod --dir=.
```

### Apache/Nginx (VPS)
```nginx
server {
  listen 443 ssl http2;
  server_name seu-dominio.com;
  root /var/www/cryptocard;
  
  # HTTPS obrigatório para câmera e PWA
  ssl_certificate /etc/letsencrypt/live/seu-dominio.com/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/seu-dominio.com/privkey.pem;
  
  location / {
    try_files $uri $uri/ /index.html;
  }
  
  # Headers para PWA
  add_header Service-Worker-Allowed "/";
  add_header X-Content-Type-Options nosniff;
  
  # Caching
  location ~* \.(js|css|png|jpg|ico|svg)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
  }
}
```

### Android APK via TWA (Trusted Web Activity)
```bash
# Instale bubblewrap
npm install -g @bubblewrap/cli
bubblewrap init --manifest https://seu-dominio.com/manifest.json
bubblewrap build
# Gera APK em app/build/outputs/apk/release/
```

---

## Ícones PWA

Gere os ícones em: https://maskable.app/editor

Salve em `/icons/`:
- `icon-72.png`
- `icon-96.png`
- `icon-128.png`
- `icon-192.png`
- `icon-512.png`

---

## Segurança — Produção

### Para Stripe (OBRIGATÓRIO)
Crie um backend proxy em Node.js:
```javascript
// server.js
const stripe = require('stripe')(process.env.STRIPE_SECRET_KEY);
const express = require('express');
const app = express();
app.use(express.json());

app.post('/api/issue-card', async (req, res) => {
  const { name, type, limit } = req.body;
  // Autentique o usuário aqui
  const card = await stripe.issuing.cards.create({
    currency: 'usd',
    type: type === 'credit' ? 'virtual' : 'virtual',
    cardholder: req.body.cardholderId,
    spending_controls: { spending_limits: [{ amount: limit * 100, interval: 'monthly' }] }
  });
  res.json(card);
});

app.listen(3000);
```

### Variáveis de ambiente recomendadas
```env
BLOCKCYPHER_TOKEN=seu_token
LITHIC_API_KEY=sua_chave
MARQETA_APP_TOKEN=seu_token
MARQETA_MASTER_TOKEN=seu_master
STRIPE_SECRET_KEY=sk_live_...
```

---

## Estrutura de arquivos
```
cryptocard-pwa/
├── index.html      # App completo (SPA)
├── manifest.json   # PWA manifest
├── sw.js          # Service Worker
├── icons/         # Ícones PWA
│   ├── icon-72.png
│   ├── icon-96.png
│   ├── icon-128.png
│   ├── icon-192.png
│   └── icon-512.png
└── README.md
```

---

## APIs Externas Utilizadas

| Serviço | Uso | Plano Gratuito |
|---------|-----|----------------|
| BlockCypher | Saldo + transações BTC/ETH/LTC/DOGE | 200 req/hora |
| CoinGecko | Taxa de câmbio cripto→USD/BRL | 10-30 req/min |
| Lithic | Emissão de cartão virtual | Sandbox gratuito |
| Marqeta | Programa de cartão | Sandbox gratuito |
| Stripe Issuing | Emissão via Stripe | Sandbox gratuito |

---

## Limitações & Notas

1. **Solana, BNB, MATIC**: BlockCypher não suporta — use RPC direto (Alchemy, Ankr, etc.) como extensão futura
2. **Stripe client-side**: Por segurança, Stripe requer backend — os outros provedores (Lithic, Marqeta) suportam client-side no sandbox
3. **CORS**: Em produção, algumas APIs podem bloquear requests diretos do browser — use um backend proxy
4. **Câmera**: HTTPS é obrigatório para acesso à câmera
5. **PWA Install**: Funciona no Chrome Android automaticamente; iOS requer "Adicionar à tela inicial" via Safari

---

*CryptoCard v1.0.0 — Construído para produção real*
