# Arquitetura

## Hoje
Next.js + API /api/v1 + PostgreSQL/Drizzle; cliente mobile; provider IA opcional. Guias oficiais: [architecture.md](../architecture.md).

## Proposta
Separar bancos e serviços; integrar via APIs versionadas e tokens por usuário; compartilhar gateway de IA sem expor credenciais no frontend; consentimento e autorização explícitos. Preservar o schema PostgreSQL nativo e a compatibilidade com a integração irmã. Login único via OIDC somente após avaliação de viabilidade. Não compartilhar cookies, identidade ou bancos diretamente. Nenhuma proposta implementada neste registro.
