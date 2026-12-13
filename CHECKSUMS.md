# Verificação de Integridade — Denis Gamer Tools

Todos os APKs distribuídos são acompanhados de hashes SHA-256 para verificação de autenticidade.

## Como Verificar

### Windows (PowerShell)
```powershell
Get-FileHash .\DenisGamerTools-BETA1.apk -Algorithm SHA256
```

### Linux / macOS
```bash
sha256sum DenisGamerTools-BETA1.apk
```

### Android (via app)
Utilize a função ""Verificar SHA-256"" na Central de Análises do próprio aplicativo.

## Hashes Publicados

| Versão | Arquivo | SHA-256 | Data |
|--------|---------|---------|------|
| BETA 1 | *(a publicar)* | *(a publicar)* | 20/12/2026 |
| BETA 2 | *(a publicar)* | *(a publicar)* | 28/12/2026 |

⚠️ **Nunca instale um APK cujo hash não corresponda ao valor publicado aqui.** Isso pode indicar adulteração ou corrupção do arquivo.

## Chave de Assinatura

Todas as versões (BETA 1, BETA 2, Oficial V1.0) são assinadas com a mesma chave de produção. O certificado público será publicado nesta seção após a geração da keystore.

| Campo | Valor |
|-------|-------|
| Alias | denis-gamer-tools-production |
| Algoritmo | RSA 3072 |
| SHA-256 Certificado | *(a publicar após geração da keystore)* |
