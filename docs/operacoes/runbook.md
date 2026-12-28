# Runbook

- Antes de deploy: verificar branch gasa e SHA, build de código próprio, CI e volumes persistentes; conferir backup restaurável. Nunca alterar main para implementar personalização.
- Antes de migration: backup de banco, arquivos e chaves; ensaio de restore e rollback em ambiente descartável; aprovação explícita do operador.
- Após deploy autorizado: health, login, sincronização, integração irmã e logs sem dados sensíveis; registrar SHA, resultado e rollback. Não registrar URLs privadas ou tokens.
- Para IA: validar endpoint e modelo com dados sintéticos e chaves injetadas em runtime; não registrar credenciais nem histórico pessoal.