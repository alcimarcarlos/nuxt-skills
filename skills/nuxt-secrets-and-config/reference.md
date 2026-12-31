## Nuxt Secrets & Config — reference

### Checklist “copiar e colar”

- **Separação**
  - `runtimeConfig.public`: ok para browser
  - `runtimeConfig`: server-only

- **Regras**
  - Nunca versionar `.env`
  - Nunca colocar token em `nuxt.config.*`
  - Nunca colocar token em `app/**`

- **CI**
  - Rodar secret scan em PR
  - Bloquear merge se detectar tokens/keys

### Convenção de envs (exemplo)

```bash
API_BASE_URL="https://api.example.com/v1"
API_V2_BASE_URL="https://api.example.com/v2"

MERCHANT_PRIMARY_BEARER_TOKEN="..."
MERCHANT_SECONDARY_BEARER_TOKEN="..."
MERCHANT_SANDBOX_BEARER_TOKEN="..."
```

