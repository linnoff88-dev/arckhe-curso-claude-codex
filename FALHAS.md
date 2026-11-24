# Falhas (mais recente no topo)

| data | o que quebrou | menor correÃ§Ã£o | prompt \| infra |
|---|---|---|---|
| 2026-09-21 | Barra com seletor PT/EN/ES extrapolava tela de 390 px (574 px) | Permitir quebra das duas linhas de navegaÃ§Ã£o em telas estreitas nas trÃªs ediÃ§Ãµes | infra |
| 2026-09-16 | traduz.py: regex do seletor de idioma (`.*?</span></span>`) engolia ~90 linhas (nav, TOC) ao substituir um seletor existente; 9 pÃ¡ginas EN/ES truncadas passaram no checador de esqueleto porque o corte era depois da checagem | terminar a regex em `</a></span>` (fim real do bloco) e checar `id="theme-toggle"`/`data-ARCKHÉ-toc` depois do pÃ³s-processamento | prompt |
| 2026-09-16 | traduz.py: placeholders `<seu-projeto>` em code box eram tratados como tag HTML no comparador; 13 mÃ³dulos prÃ¡ticos por idioma rejeitados | comparar sÃ³ tags HTML reais (lista de nomes) | prompt |
| 2026-09-16 | apÃ³strofo em string JS traduzida (`'That's it'`) quebrava o `registerCheck` | escapar `'` nas linhas `N: '...'` dos scripts + regra no prompt | prompt |
