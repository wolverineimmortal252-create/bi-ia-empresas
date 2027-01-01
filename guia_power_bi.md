# BI: Crescimento da produtividade com IA nas empresas (2025-2026)

Dados em `dados_ia_empresas.xlsx` (tabela **Indicadores**). Cada linha traz a fonte e o link.

## Como montar no Power BI Desktop

1. Instale o **Power BI Desktop** pela Microsoft Store (gratuito).
2. **Obter dados > Pasta de trabalho do Excel**, escolha o arquivo, marque **Indicadores** e clique em **Carregar**.
3. Confira se a coluna `valor` está como número decimal.
4. Em cada visual, use `valor` no eixo e filtre pela coluna `grupo` (painel **Filtros**).

| Página | Visual | Filtro `grupo` | Eixo | Legenda |
|---|---|---|---|---|
| Adoção | Colunas agrupadas | adocao | periodo | |
| Adoção | Colunas agrupadas | brasil | periodo | |
| Expansão | Colunas agrupadas | escala | indicador | periodo |
| Produtividade | Barras | ganho | indicador | |
| Entregas e riscos | Barras | entrega, risco | indicador | grupo |
| Valor | Cartões | valor | | |

5. Crie uma tabela com `indicador`, `fonte` e `url` para a página de fontes.

Não some valores de linhas diferentes: são percentuais de pesquisas distintas. Use "Não resumir" ou "Máximo".

## Vantagens da IA

- **Automação:** rascunhos de código, testes, documentação, triagem de chamados e relatórios.
- **Agilidade:** mais tarefas concluídas e início mais rápido das demandas.
- **Correção de bugs:** ajuda a localizar a causa, sugerir correções e criar testes.

## Limites (importante citar no trabalho)

- Os ganhos vêm de estudos e pesquisas diferentes e não são comparáveis diretamente.
- Boa parte é percepção dos entrevistados.
- A telemetria da Faros mostra mais entregas, mas também mais bugs, incidentes e tempo de revisão. É dado de uma empresa fornecedora.
- Revisão humana e testes continuam necessários.
- Não há ainda número fechado do fim de 2026; as medições mais recentes são de meados do ano.
