# Contexto — atualizado em 2026-12-02

## O que existe
- Site do mestre (katsuflow.com.br) e painel admin (admin.katsuflow.com.br)
- Alunos, responsáveis, modalidades, faixas e listas de graduação
- Cobrança: mensalidades geradas por job, cobranças avulsas com categorias,
  link de pagamento com valor escolhido (InfinitePay), e-mail de cobrança
- Dashboard com dados reais, configurações da conta, deploy com Docker + Caddy
- Telegram removido (PR #14); o site é o único canal
- Fluxo de agentes pronto: arquiteto → ux → dev → qa/revisor/seguranca,
  usando specs/, design/ e docs/seguranca/ (ainda vazios)

## Em andamento
- Branch chore/agents-setup: CLAUDE.md, CONTEXTO.md, pastas dos agentes e
  typos ignorando specs/, design/ e docs/ (texto em pt-BR)

## Decisões vigentes
- Academias atuais são beta de feedback; vender a partir de jan/fev 2027
- Specs e telas ficam no repositório (specs/, design/); o Obsidian fica para
  notas e estudo; a estrutura segue o padrão dos agentes (docs/ voltou)
- Ações de UI ficam perto do conteúdo (Editar dentro do card)
- Commits e PRs só no nome do Thiago, sem assinatura do Claude
- Sem testes e2e ainda: o qa propõe a config do Playwright na primeira spec

## Próximo
- Primeira spec (specs/001-*) com o arquiteto: tema a definir com o Thiago
