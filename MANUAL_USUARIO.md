# Manual do Usuário — Denis Gamer Tools BETA 1

## Instalação

1. Baixe o APK da [página de Releases](../../releases)
2. Verifique a integridade: `Get-FileHash .\DenisGamerTools.apk -Algorithm SHA256`
3. Compare com o hash em [CHECKSUMS.md](CHECKSUMS.md)
4. No Android, permita instalação de fontes desconhecidas
5. Instale o APK

## Atualização

1. Baixe o novo APK da release correspondente
2. Verifique o SHA-256
3. Instale sobre a versão anterior (históricos e preferências são preservados)
4. Não desinstale a versão anterior antes de instalar a nova

## Funcionalidades Principais

### Conversão ISO/GOD
- Selecione uma ISO válida de Xbox 360
- Escolha nome personalizado (opcional)
- Aguarde a conversão completar
- O arquivo GOD será gerado no destino selecionado
- A ISO original é sempre preservada

### Extração ZIP
- Selecione um arquivo ZIP
- O conteúdo será extraído no diretório escolhido
- O ZIP original é preservado por padrão
- Identificação passiva de RAR4/RAR5 (extração não disponível na BETA)

### FTP Gamer
- Configure o endereço IP e porta do Xbox 360
- Transfira arquivos GOD diretamente para o console
- Monitoramento de progresso em tempo real

### USB TRANSFER
- Conecte o dispositivo USB OTG ao Android
- Copie arquivos GOD para o pendrive formatado FAT32
- Insira o pendrive no Xbox 360

### Monitoramento Universal
- Acompanhe todas as operações em andamento
- Notificações foreground durante operações longas
- Cancelamento seguro com preservação da origem

### Biblioteca Pública RGH
- Navegue pela comunidade de jogos compatíveis
- Envie seus próprios títulos (requer conta)
- Avaliações e comentários da comunidade

### Central de Suporte
- Abra chamados técnicos
- Acompanhe respostas administrativas
- Histórico completo de interações

## Solução de Problemas

| Problema | Solução |
|----------|---------|
| APK não instala | Verifique SHA-256; habilite fontes desconhecidas |
| Conversão falha | Verifique integridade da ISO; libere espaço |
| FTP não conecta | Verifique IP, porta e firewall do Xbox |
| App trava | Reinicie o app; verifique RAM disponível |
| Dados sumiram após update | Não ocorreu; verifique se instalou sobre a versão anterior |

## Requisitos Mínimos

- Android 10 (API 29) ou superior
- 2 GB RAM mínimo (4 GB recomendado)
- Espaço livre igual ao dobro do maior arquivo processado
- Conexão internet para biblioteca e suporte (opcional)
