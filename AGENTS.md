<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# Gestão das personalizações Gasa

- Preserve `main` para sincronizar o upstream; personalizações entram em `gasa` por PR a partir de branches isoladas. Não faça force-push nem sobrescreva trabalho alheio.
- Leia [MAPA.md](MAPA.md), [estado atual](docs/estado-atual.md), [steps](docs/steps.md) e [tarefas](docs/tarefas/MAPA.md). Confirme SHA, tracker e escopo autorizado; as fases são planejamento, não autorização de execução.
- Não alterar produção, credenciais, mídia licenciada ou dados reais sem autorização. Não publicar segredos, dados pessoais nem configuração privada neste fork público.
- Faça mudanças pequenas, teste, revise, registre evidência por SHA, atualize mapas/estado/steps e abra PR para aceite humano. Não faça merge automático.
