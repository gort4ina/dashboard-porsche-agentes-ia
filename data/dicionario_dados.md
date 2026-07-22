# Dicionário de Dados

A base demonstrativa é sintética e foi criada apenas para fins educacionais.

| Campo | Tipo | Regra |
|---|---|---|
| ID_Venda | texto | identificador único da transação |
| Data_Venda | data | data válida no padrão ISO durante importação |
| Modelo | texto | família do veículo |
| Regiao | texto | região comercial |
| Motorizacao | texto | Gasolina, Híbrido ou Elétrico |
| Canal | texto | Concessionária, Digital ou Venda Direta |
| Quantidade | inteiro | número positivo de unidades |
| Preco_Lista | moeda | preço unitário antes do desconto |
| Desconto | moeda | desconto total da transação |
| Receita_Liquida | moeda | `Quantidade × Preco_Lista − Desconto` |
| Custo | moeda | custo sintético utilizado na demonstração |
| Meta_Receita | moeda | meta sintética vinculada à transação |
| Status | texto | Concluída ou Cancelada |
| Ano | inteiro | ano derivado de Data_Venda |
| Mes_Num | inteiro | mês numérico derivado de Data_Venda |
| Mes | texto | abreviação do mês |
| Margem_Bruta | moeda | `Receita_Liquida − Custo` para vendas concluídas |
| Margem_Pct | percentual | `Margem_Bruta ÷ Receita_Liquida` |

## Observações

- Cancelamentos possuem receita e margem iguais a zero na base tratada.
- Os valores não representam resultados reais da Porsche.
- Novas categorias devem ser adicionadas às listas de apoio antes de atualizar os filtros.

