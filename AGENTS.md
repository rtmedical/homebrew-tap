# AGENTS.md

<!-- RTMEDICAL_REPO_ENGINEERING_POLICY_BEGIN v1 2026-12-21 -->
## Política organizacional RTMedical — autonomia, CI e gestão de risco

Esta seção complementa as regras deste repositório para todos os agentes; não depende do repositório `rtmedical/agents`.
- **Autonomia:** execute tarefas e integrações autorizadas sem aprovações operacionais rotineiras. Preserve escopo Jira, permissões, suspensões e gates locais; registre decisões, evidências e bloqueios, avançando nas atividades independentes.
- **CI self-hosted:** utilize exclusivamente infraestrutura RTMedical autorizada e os labels vigentes do projeto. Não use runners GitHub-hosted como fallback nem contrate serviços.
- **Lotes:** antes de merges individuais, avalie PRs compatíveis e registre a decisão. Onde houver adoção aprovada da SSO-330, respeite seus pins, manifesto, proveniência e provas de árvore. A SSO-330 trata de integração em lotes e não substitui as demais políticas. Sem adoção local, mantenha o fluxo aprovado e proponha a mudança pelo processo do projeto.
- **Integração:** utilize a fila/orquestrador compartilhado quando disponível e autorizado, sem presumir sua implantação. Faça squash quando exigido pelo projeto, após testes e revisões obrigatórios; confira base/head e correspondência entre conteúdo validado e integrado, incluindo os gates pós-merge. Não faça push direto na branch principal, force-push ou bypass.
- **Rastreabilidade:** vincule ticket, PR, autores, commits, configuração, resultados e proveniência por alteração. Integração por composição não é merge individual fictício. Relate PASS, FAIL, BLOCKED ou NOT_RUN conforme evidência real.
- **Recursos:** evite execuções redundantes com reutilização verificável, preservando independência das validações, lockfiles, toolchains, limites de CPU/RAM/GPU/I/O e isolamento de caches. Gerencie worktrees conforme o procedimento local e limpe apenas recursos próprios/inativos, preservando alterações e evidências.
- **FMEA e riscos:** avalie o impacto de cada alteração sobre perigos, modos de falha e controles. Atualize FMEA e demais registros de risco quando aplicável, ou justifique a ausência de impacto; mantenha os vínculos risco → requisito → implementação/versão → verificação.
- **Gates de segurança:** batching, cache e autonomia não dispensam testes, regressões, revisões nem critérios do plano de risco/SGQ. Avalie interações entre PRs e valide a composição integrada; não afrouxe tolerâncias, goldens, referências ou critérios para obter aprovação.
- **Responsabilidades:** aceite de risco residual, mudanças de critérios e liberação do produto seguem os responsáveis e aprovações definidos no SGQ/procedimentos locais. CI verde, revisão de agentes ou merge não constituem validação clínica nem declaração de conformidade.

A regra local mais restritiva prevalece. Esta seção não autoriza operações clínicas nem amplia permissões.
<!-- RTMEDICAL_REPO_ENGINEERING_POLICY_END -->
