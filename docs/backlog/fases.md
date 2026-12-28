# Roadmap detalhado — openNutrition

Plano de evolução não implementado. As duas aplicações devem continuar independentes e interoperar por API. Não alterar main; preservar dados e licenças. Etapas devem ser recortadas em issues antes de execução.

## Fase 01

**Localização brasileira — STEP-001**

- Estado: backlog; demandante, owner, issue e autorização a vincular.
- Dependência: aprovação do escopo e baseline.
- Objetivo e escopo: Adicionar locale pt-BR sem remover pt-PT; mapear BCP 47, formatação e fala pt-BR; traduzir o dicionário, completar chaves, preferências e testes. Propor DEFAULT_LANG preservando preferência do usuário.
- Aceite: Paridade de chaves, seleção persistida, fallback pt-BR/pt, formatação brasileira, testes unitários e fluxo UI passam.
- Fora de escopo: alterações não autorizadas em produção, segredos, dados pessoais, reescrita do projeto e distribuição de ativos sem licença.
- Evidência: a registrar por SHA, testes, PR, riscos e pendências.

## Fase 02

**Manifest e MCP — STEP-002**

- Estado: backlog; demandante, owner, issue e autorização a vincular.
- Dependência: fase 01.
- Objetivo e escopo: Reutilizar AI_PROVIDER=openai-compatible e OPENAI_COMPAT_*; validar modelo multimodal e consentimento. Propor MCP com ferramentas de resumo e registro via API autorizada, escopos mínimos, isolamento e confirmação de escrita.
- Aceite: Testar com provider mock, erro/timeout, autenticação e isolamento; não enviar dados reais ao Manifest em teste; não expor segredo ou ferramenta sem autorização.
- Fora de escopo: alterações não autorizadas em produção, segredos, dados pessoais, reescrita do projeto e distribuição de ativos sem licença.
- Evidência: a registrar por SHA, testes, PR, riscos e pendências.

## Fase 03

**Persistência e backups — STEP-003**

- Estado: backlog; demandante, owner, issue e autorização a vincular.
- Dependência: fase 02.
- Objetivo e escopo: Manter PostgreSQL/Drizzle nativo. Revisar migrations, volume de uploads, backup/restore de banco e arquivos, compatibilidade com upgrades. Não compartilhar schema com openGym.
- Aceite: Teste de restauração em ambiente descartável; contagens, integridade, isolamento, concorrência e comparação dos registros; migração real só com aprovação e backup.
- Fora de escopo: alterações não autorizadas em produção, segredos, dados pessoais, reescrita do projeto e distribuição de ativos sem licença.
- Evidência: a registrar por SHA, testes, PR, riscos e pendências.

## Fase 04

**Navegação e identidade — STEP-004**

- Estado: backlog; demandante, owner, issue e autorização a vincular.
- Dependência: fase 03.
- Objetivo e escopo: Adicionar navegação de retorno a openGym e integração via contrato versionado existente; avaliar suporte OIDC e implementação incremental; separar usuários e consentimento; não acessar diretamente banco do irmão.
- Aceite: Fluxos mobile/web, pareamento revogável, escopos e segregação por usuário; comportamento offline/erro; aceite visual humano.
- Fora de escopo: alterações não autorizadas em produção, segredos, dados pessoais, reescrita do projeto e distribuição de ativos sem licença.
- Evidência: a registrar por SHA, testes, PR, riscos e pendências.

## Fase 05

**Aplicativo integrado — STEP-005**

- Estado: backlog; demandante, owner, issue e autorização a vincular.
- Dependência: fase 04.
- Objetivo e escopo: Manter app atual; validar integração com shell openGym, links, câmera e fluxos offline. Evitar duplicar código e respeitar licenças de dados, marca e imagens.
- Aceite: Testes de instalação, atualização e pareamento em ambiente controlado; sem release/store/deploy automático; aceite humano.
- Fora de escopo: alterações não autorizadas em produção, segredos, dados pessoais, reescrita do projeto e distribuição de ativos sem licença.
- Evidência: a registrar por SHA, testes, PR, riscos e pendências.
