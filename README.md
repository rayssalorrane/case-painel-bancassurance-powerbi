# Painel de Performance · Bancassurance (Power BI)

Painel em Power BI para analisar a produção de uma corretora de seguros que atua no modelo **bancassurance**: assistências e seguros vendidos dentro de financiamentos de veículos.

O projeto nasceu de um case técnico de processo seletivo para a vaga de Analista de Inteligência e Performance. Depois da entrega, evoluí o painel para uma segunda versão, focada em contar a história dos dados.

![Painel v2](imagens/painel_v2_analise.png)

## Principais resultados

| | 2023 | 2024 | 2025 (jan–jun) |
|---|---|---|---|
| Prêmio | R$ 31,5 mi | R$ 45,2 mi | R$ 24,0 mi |
| Comissão paga aos agentes | R$ 18,4 mi | R$ 24,8 mi | R$ 13,0 mi |
| Ticket médio | R$ 649 | R$ 736 | R$ 882 |
| Financiamentos | 19.428 | 20.504 | 8.893 |
| Produtos vendidos | 48.616 | 61.386 | 27.177 |

- **O prêmio cresce mais rápido que os financiamentos.** Em 2024, o prêmio subiu 43% com apenas 6% a mais de financiamentos. No 1º semestre de 2025, o prêmio subiu 22% mesmo com 10% menos financiamentos.
- **O motor é a venda cruzada e o ticket.** A penetração de Assistência Residencial passou de 68% para 92% dos financiamentos (2023 → 2024), a de Roubo e Furto saiu de 2% e chegou a 34% em 2025, e o ticket médio subiu de R$ 649 para R$ 882.
- **Há oportunidade nos agentes.** No 1º semestre de 2025, 10 agentes têm muitos financiamentos e poucas vendas por financiamento. Se chegassem à mediana de 2,7 produtos por financiamento, o prêmio seria cerca de R$ 3,7 mi maior (estimativa: produtos adicionais × ticket médio).

## As duas versões

| | v1 · entrega do case | v2 · análise |
|---|---|---|
| Pasta | `painel_v1_entrega.*` | `painel_v2_analise.*` |
| Objetivo | Atender aos requisitos do case | Explicar o que move o prêmio |
| Destaques | KPIs com variação anual, penetração por grupo, ranking de agentes, comissão por porte | Prêmio mensal × ano anterior, penetração e ticket por grupo × ano anterior, dispersão de agentes, frases de conclusão calculadas em DAX |

Requisitos do case: uma página de 1920 × 1080 com, obrigatoriamente, prêmio, penetração por grupo de produto (produtos do grupo ÷ financiamentos), ticket médio e comissão paga aos agentes, usando apenas recursos nativos do Power BI.

![Painel v1](imagens/painel_v1_entrega.png)

## Modelo de dados

Cinco tabelas em esquema estrela. `Datas` e `Agentes` filtram as duas tabelas de fatos. `Produtos` filtra apenas `Producao`.

```mermaid
erDiagram
    Datas ||--o{ Financiamentos : "DtEmissao"
    Datas ||--o{ Producao : "Emissao"
    Agentes ||--o{ Financiamentos : "CodAgente"
    Agentes ||--o{ Producao : "CdAgente"
    Produtos ||--o{ Producao : "Produto"
```

| Tabela | Conteúdo |
|---|---|
| `Financiamentos` | Um financiamento de veículo por linha (data, segmento do cliente, agente, ano do veículo) |
| `Producao` | Uma venda de produto dentro de um financiamento por linha (data, produto, agente, valor do prêmio) |
| `Datas` | Calendário, marcado como tabela de datas, com colunas de ano, mês e dia da semana |
| `Produtos` | Grupo do produto, duração, tipo e taxa de comissão do agente |
| `Agentes` | Nome, grupo (G1/G2) e porte (Pequeno, Médio, Grande) |

## Destaques de DAX

Todas as medidas estão documentadas em [`docs/medidas_dax.md`](docs/medidas_dax.md). Alguns pontos:

- **Penetração por grupo:** `DIVIDE ( [Qtd Vendas], [Qtd Financiamentos] )`. Como `Financiamentos` não se relaciona com `Produtos`, o denominador continua sendo o total de financiamentos quando o grupo de produto está no eixo, que é exatamente a definição pedida.
- **Comissão:** `SUMX` linha a linha com a taxa do produto via `RELATED`.
- **Mesmo período do ano anterior:** desloca o intervalo de datas selecionado em 12 meses com `DATESBETWEEN` e `EDATE`, limitado à última data com dados. Retorna em branco quando a base não tem o ano anterior (2023), para não mostrar uma variação enganosa.
- **Frases automáticas:** medidas de texto que comparam prêmio e financiamentos, encontram o grupo com maior avanço de penetração (`TOPN`) e identificam agentes acima da mediana de volume e abaixo da mediana de venda cruzada (`MEDIANX`), estimando o prêmio potencial.
- **Formatação condicional por medida:** cor da variação nos cartões, alerta de baixa venda cruzada no ranking e destaque dos agentes de oportunidade no gráfico de dispersão.

## Como abrir

Os dados do case pertencem à empresa do processo seletivo e **não estão neste repositório**. O projeto está no formato PBIP (Power BI Project), que guarda o relatório e o modelo como arquivos de texto, sem dados.

1. Abra `painel_v2_analise.pbip` ou `painel_v1_entrega.pbip` no Power BI Desktop.
2. Em **Transformar dados → Gerenciar parâmetros**, aponte `CaminhoArquivo` para uma planilha com as abas `1.Base_Financiamentos`, `2.Base_Produção`, `3.Datas`, `4.Produtos` e `5.Agentes`.
3. Clique em **Atualizar**.

## Ferramentas e uso de IA

- Power BI Desktop (formato PBIP, relatório em PBIR e modelo em TMDL).
- O painel foi construído com apoio do **Claude** (Anthropic), conforme permitido no case. Ele gerou os arquivos do projeto, as medidas e os textos, e eu validei os números e as decisões de análise.
- Na v2, as medidas foram validadas com consultas DAX diretamente no modelo aberto, via **Power BI Modeling MCP Server** (servidor oficial da Microsoft). Como a configuração manual no app do Claude não funcionou, o servidor foi instalado como extensão `.mcpb`.

## Próximos passos

- Análise estatística em Python com previsão de prêmio e de penetração.

---

Autora: **Rayssa Lorrane Costa Souza**
