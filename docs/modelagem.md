# Modelo de dados
1. Baixe a base pelo link do README. Importe a tabela financials.
2. No Power Query, remova espaços nos nomes das colunas, confira valores nulos e tipos. Date deve ser data; valores monetários, decimal; Units Sold, decimal (preservar frações); categorias, texto.
3. Crie a tabela DAX:
```dax
Calendario =
ADDCOLUMNS(
 CALENDAR(DATE(YEAR(MIN(financials[Date])),1,1), DATE(YEAR(MAX(financials[Date])),12,31)),
 "Ano", YEAR([Date]),
 "Mes", FORMAT([Date],"mmm"),
 "MesNumero", MONTH([Date]),
 "AnoMes", FORMAT([Date],"yyyy-MM")
)
```
4. Marque como tabela de datas, ordene Mes por MesNumero e relacione Calendario[Date] (1) a financials[Date] (*) com filtro unidirecional.
5. Crie as medidas individualmente. Formate margens e variações como porcentagem. Use moeda conforme a base; não converta para reais sem taxa.
6. Não interprete meses ausentes como vendas zero sem verificar cobertura temporal.
