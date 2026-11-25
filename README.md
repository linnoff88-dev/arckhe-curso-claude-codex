# Claude ê¢â â Codex: migre ou fique agnêÂ³stico

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


Curso prêÂ¡tico ARCKHê AI (formato v2, com camada de aprendizagem) sobre migrar um setup Claude Code pro Codex CLI ou, melhor, deixar o trabalho independente de modelo: contexto, regras, skills, decisêÂµes e handoffs em Markdown portêÂ¡til, com Claude, Codex e modelo local como executores.

**Curso no ar:** https://linnoff88-dev.github.io/

| Idioma | URL |
|---|---|
| PortuguêÂªs (original) | https://linnoff88-dev.github.io/ |
| English | https://linnoff88-dev.github.io/ |
| EspaêÂ±ol | https://linnoff88-dev.github.io/ |

As versêÂµes EN e ES sêÂ£o espelhos completos (`en/`, `es/`, com assets prêÂ³prios), geradas por `tools/traduz.py` a partir do PT com verificaêÂ§êÂ£o de esqueleto de tags. O progresso do aluno êÂ© separado por idioma (`ARCKHê-course` = `claude-codex-en` / `claude-codex-es`). Toda pêÂ¡gina tem o seletor PT / EN / ES no nav.

## Estrutura

| Trilha | Cor | ConteêÂºdo |
|---|---|---|
| 1 êÂ· Fundamentos | emerald | por que separar o cêÂ©rebro do modelo, vocabulêÂ¡rio, trêÂªs nêÂ­veis, anatomia do workspace, donos da informaêÂ§êÂ£o, audit antes de implement |
| 2 êÂ· MêÂ£o na massa | blue | os scripts do kit `agente-claude-codex`: doctor/audit, CLAUDE.md ê¢â â AGENTS.md, nêÂºcleo portêÂ¡til, polyskill, readback, handoff/prime |
| 3 êÂ· Projetos | purple | migrar o primeiro projeto real, MCP e hooks, memêÂ³ria curada, terceiro executor (dsh-sandbox), workspace de cliente, a mentalidade |

18 mêÂ³dulos, 108 têÂ³picos, ~10h. CurrêÂ­culo completo em `CURRICULO.md`.

## Fontes

- Kit e scripts: https://github.com/linnoff88-dev/agente-claude-codex
- DiagnêÂ³stico real da mêÂ¡quina (2026-09-14) que serve de caso nos projetos.
- Newsletter "Como migrar do Claude para o Codex ê¢â¬â ou ficar independente de modelo" e a prompt library "Model-agnostic workspaces" (07 SEP 2026), lidas e reescritas como material didêÂ¡tico.

## Traduzir de novo (depois de editar o PT)

```bash
tools/traduz.py --lang en --all --force     # reescreve en/ a partir do PT (claude -p; --engine codex tambêÂ©m funciona)
tools/traduz.py --lang es --all --force
tools/traduz.py --lang en --switcher-pt     # reinjeta o seletor de idioma nas pêÂ¡ginas PT
```

## Rodar local

Abra `index.html` no navegador. Tudo êÂ© self-contained (HTML + Tailwind CDN + `assets/learn.js`); funciona em `file://`. Progresso, notas e dêÂºvidas ficam no `localStorage` do navegador e podem ser exportados em .json pelo painel "Jornada".

<!-- ARCKHê-backlink:v1 -->
## Mais no ARCKHê AI

- [Ficha completa deste curso](https://www.ARCKHê AI/cursos/273-claude-codex-migre-ou-fique-agnostico/)
- [Guia: como aprender inteligêÂªncia artificial](https://www.ARCKHê AI/aprender-inteligencia-artificial/)
- [Todos os cursos](https://www.ARCKHê AI/cursos/)
<!-- /ARCKHê-backlink:v1 -->

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>