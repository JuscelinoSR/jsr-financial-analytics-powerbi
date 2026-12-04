# Relatório — duas páginas
Canvas 1280 x 720, menu lateral de 100 px, fundo escuro, verde para destaque.

## Página 1 — Visão executiva
| Visual | Campos |
|---|---|
| Cartões | Receita Total, Lucro Total, Margem de Lucro, Unidades Vendidas |
| Linha | Calendario[AnoMes], Receita Total |
| Barras | Product, Receita Total |
| Rosca | Segment, Receita Total |
| Segmentadores | Calendario[Ano], Country, Product |

## Página 2 — Rentabilidade
| Visual | Campos |
|---|---|
| Cartões | Custo Total, Descontos Totais, Taxa de Desconto, Margem de Lucro |
| Barras | Country, Lucro Total |
| Colunas | Product, Margem de Lucro |
| Matriz | Segment e Product nas linhas; Receita, Lucro, Margem nos valores |
| Segmentadores | Ano, Country, Segment |

## Interação
- Insira botões de navegação de página com os SVGs de design/icons. Configure ação Navegação de página e destino correspondente.
- Sincronize os segmentadores de Ano e Country entre páginas.
- Na página 1 sobreponha dois gráficos de evolução (linha e colunas), ambos com AnoMes e Receita. Use painel Seleção para alternar visibilidade.
- Crie bookmarks Linha e Colunas, limitados aos visuais selecionados, com Dados desativado para preservar filtros. Vincule dois botões aos bookmarks.
- Crie bookmark Limpar filtros com Dados ativado, segmentadores limpos e visuais selecionados adequadamente; vincule ao botão de reset.
- Formatação condicional da matriz: lucro negativo em vermelho, positivo em verde.
- Tooltips: receita, lucro, margem e unidades. Verifique contraste e ordem de tabulação.
