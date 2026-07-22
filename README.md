# Dashboard Analítico Porsche com Agentes de IA

Projeto desenvolvido como parte do desafio **"Criando uma Dashboard da Porsche com Agentes de IA"**, da [Digital Innovation One (DIO)](https://www.dio.me/).

O objetivo é demonstrar como agentes de inteligência artificial podem apoiar a preparação dos dados, a definição de indicadores, a criação de fórmulas, a organização visual e a validação de um dashboard analítico no Microsoft Excel. A solução permite analisar vendas e, quando os campos estiverem disponíveis, características de desempenho dos veículos.

> **Aviso:** este é um projeto educacional e independente. Não possui vínculo oficial com a Porsche AG. A marca, os nomes dos modelos e os elementos visuais citados pertencem aos respectivos titulares.

## Visão geral

O fluxo do projeto transforma uma base bruta de vendas em uma solução analítica organizada em quatro camadas:

1. **Entrada:** arquivo CSV ou planilha com os registros originais;
2. **Tratamento:** padronização de datas, textos, categorias, valores e registros duplicados;
3. **Análise:** cálculo de KPIs, criação de Tabelas Dinâmicas e identificação de tendências;
4. **Apresentação:** dashboard interativo com cartões, gráficos, segmentações e linha do tempo.

Os agentes de IA atuam como assistentes especializados. Os resultados produzidos por eles são revisados antes da publicação, principalmente fórmulas, tipos de dados, cálculos financeiros e conclusões analíticas.

![Prévia do dashboard](docs/imagens/dashboard_preview.png)

O repositório já inclui uma planilha funcional com dados sintéticos. Os filtros por listas suspensas atualizam os cartões e os gráficos de receita por período, modelo e região.

## Objetivos do projeto

- Automatizar etapas repetitivas da análise de dados com agentes de IA;
- Estruturar uma base confiável e adequada ao Excel;
- Criar indicadores comerciais relevantes para o segmento automotivo premium;
- Desenvolver um dashboard limpo, interativo e de fácil leitura;
- Registrar os prompts, decisões, validações e limitações do processo;
- Demonstrar competências em Excel, análise de dados, visualização e engenharia de prompt.

## Arquitetura dos agentes

| Agente | Responsabilidade | Entrada | Saída esperada |
|---|---|---|---|
| Orquestrador | Dividir o trabalho, definir a ordem das tarefas e consolidar as entregas | Objetivo, base e regras do projeto | Plano de execução e checklist |
| Qualidade de Dados | Auditar estrutura, tipos, nulos, duplicidades e inconsistências | Base bruta | Relatório de qualidade e regras de limpeza |
| Analista de Negócio | Definir KPIs, fórmulas, dimensões e perguntas analíticas | Base tratada e dicionário de dados | Catálogo de métricas e insights verificáveis |
| Especialista em Excel e UX | Criar tabelas, fórmulas, Tabelas Dinâmicas, gráficos, filtros e layout | KPIs e base tratada | Especificação do dashboard |
| Revisor de Qualidade | Conferir fórmulas, filtros, totais, legibilidade e coerência visual | Arquivo final e checklist | Relatório de validação |

### Limites dos agentes

Os agentes não devem:

- inventar valores, colunas ou fontes ausentes;
- alterar a base original sem registrar a transformação;
- misturar receita, volume, margem e desempenho técnico em uma mesma unidade;
- apresentar correlação como causalidade;
- publicar conclusões sem indicar os filtros aplicados;
- utilizar logotipos, fotografias ou fontes proprietárias sem autorização de uso.

## System Prompt principal

O prompt abaixo pode ser adaptado para Claude Code, ChatGPT, GPTs personalizados ou outro agente capaz de analisar arquivos e produzir instruções para Excel.

```text
Você é um agente especialista em Excel avançado, qualidade de dados,
Business Intelligence, visualização de dados e análise do mercado automotivo.

OBJETIVO
Transformar a base fornecida em uma especificação completa para um dashboard
analítico de vendas e, se existirem campos adequados, de desempenho dos modelos
Porsche. A entrega deve ser limpa, verificável, profissional e reproduzível.

ESCOPO
1. Auditar a base antes de sugerir qualquer gráfico ou fórmula.
2. Identificar colunas, tipos, chaves, valores nulos, duplicidades e categorias
   inconsistentes.
3. Propor regras de limpeza sem apagar ou inventar dados.
4. Criar um dicionário de dados e separar dimensões de medidas.
5. Definir KPIs somente quando houver campos suficientes para calculá-los.
6. Escrever fórmulas compatíveis com Excel e explicar suas dependências.
7. Propor Tabelas Dinâmicas, gráficos, segmentações e uma linha do tempo.
8. Criar um checklist de validação com testes de reconciliação dos totais.

REGRAS DE QUALIDADE
- Nunca invente registros, metas, margens, custos ou resultados.
- Quando faltar uma coluna, declare: "não calculável com a base atual".
- Preserve uma aba imutável chamada Base_Original.
- Registre cada transformação em uma aba chamada Dicionario_Regras.
- Converta a base tratada em uma Tabela do Excel chamada tb_vendas.
- Use referências estruturadas e evite intervalos fixos sempre que possível.
- Diferencie claramente fato, dimensão, medida, coluna calculada e parâmetro.
- Informe o denominador de todos os percentuais.
- Valide valores monetários, datas, unidades e divisões por zero.
- Não trate hipóteses ou inferências como fatos.

IDENTIDADE VISUAL
- Priorize tema claro, alto contraste, espaço em branco e poucos elementos.
- Use preto/grafite e tons neutros como base; vermelho apenas como destaque.
- Evite gradientes, efeitos 3D, excesso de bordas e cores decorativas.
- Use fonte disponível no Excel, como Aptos ou Arial, caso não exista licença
  para uma fonte proprietária.
- Não use logotipo ou imagens protegidas sem autorização.

FORMATO DA RESPOSTA
A. Diagnóstico da base
B. Regras de tratamento
C. Dicionário de dados
D. KPIs com definição, fórmula e campos necessários
E. Arquitetura das abas
F. Tabelas Dinâmicas e gráficos
G. Layout do dashboard
H. Checklist de testes
I. Limitações e decisões pendentes

Antes de concluir, confirme que cada KPI pode ser recalculado diretamente a
partir da base e destaque qualquer item que dependa de informação ausente.
```

## Prompts por etapa

### 1. Auditoria e limpeza

```text
Analise o arquivo anexado sem modificar a aba original. Apresente uma tabela com:
coluna, tipo atual, tipo esperado, percentual de nulos, quantidade de valores
únicos, exemplos de inconsistência e tratamento recomendado. Identifique também
duplicidades pela chave [ID_Venda] e combinações suspeitas de Data, Modelo,
Concessionaria e Valor_Venda. Não preencha valores ausentes sem uma regra explícita.
```

### 2. Definição dos KPIs

```text
Com base exclusivamente no dicionário de dados fornecido, proponha KPIs para
receita, volume, preço médio, margem, cumprimento de meta, crescimento e mix.
Para cada KPI, informe definição de negócio, fórmula matemática, campos exigidos,
granularidade, formato, filtros aplicáveis e teste de validação. Marque como
"não calculável" qualquer indicador que dependa de um campo inexistente.
```

### 3. Layout e visualização

```text
Crie uma especificação de dashboard Excel em formato 16:9. Use tema claro,
neutros de alto contraste e vermelho somente para destaques. Organize filtros no
topo, Big Numbers na primeira faixa, tendência temporal no centro e composição
por modelo/região na parte inferior. Para cada visual, informe objetivo, campos,
agregação, ordenação, formato e interação com as segmentações.
```

### 4. Revisão final

```text
Atue como auditor independente. Compare os totais do dashboard com a base,
teste combinações de filtros, procure divisões por zero, períodos incompletos,
duplicidades, gráficos truncados, escalas enganosas e fórmulas com intervalos
fixos. Entregue uma lista de testes com status APROVADO, REPROVADO ou PENDENTE,
e descreva a evidência necessária para corrigir cada falha.
```

## Arquitetura da base de dados

Para um projeto compacto, a aba `Base_Tratada` pode conter uma única tabela no nível de **uma linha por venda ou pedido**. Para bases maiores, recomenda-se utilizar o Modelo de Dados/Power Pivot com uma estrutura em estrela.

### Tabela fato: `Fato_Vendas`

| Campo | Tipo | Descrição |
|---|---|---|
| ID_Venda | Texto | Identificador único da transação |
| Data_Venda | Data | Data de faturamento ou fechamento |
| ID_Modelo | Texto | Chave do modelo/versão |
| ID_Concessionaria | Texto | Chave da unidade de venda |
| ID_Cliente | Texto | Identificador anonimizado do cliente |
| Quantidade | Inteiro | Unidades vendidas |
| Preco_Lista | Moeda | Preço unitário de tabela |
| Desconto | Moeda | Desconto concedido |
| Receita_Liquida | Moeda | Receita após descontos |
| Custo | Moeda | Custo associado, quando disponível |
| Meta_Receita | Moeda | Meta do período/unidade, quando disponível |
| Status | Texto | Concluída, cancelada, devolvida etc. |

### Dimensões recomendadas

- `Dim_Data`: data, dia, mês, número do mês, trimestre e ano;
- `Dim_Modelo`: família, modelo, versão, motorização, combustível e segmento;
- `Dim_Regiao`: concessionária, cidade, estado, país e região;
- `Dim_Cliente`: segmento do cliente, mantendo dados pessoais anonimizados;
- `Dim_Canal`: loja, venda direta, digital ou parceiro.

### Tabela opcional: `Dim_Desempenho_Modelo`

Quando o conjunto de dados incluir especificações técnicas, utilize uma tabela separada com uma linha por versão e ano-modelo:

| Campo | Unidade |
|---|---|
| Potencia | cv ou kW, sem misturar unidades |
| Torque | Nm |
| Aceleracao_0_100 | segundos |
| Velocidade_Maxima | km/h |
| Autonomia_Eletrica | km |
| Consumo | unidade padronizada |

As métricas técnicas não devem ser somadas. Elas servem para comparação entre versões, médias claramente identificadas ou análise de relação com preço e volume.

## Tratamento inicial

1. Manter `Base_Original` sem alterações;
2. Carregar e transformar os dados com Power Query, quando disponível;
3. Padronizar cabeçalhos sem espaços e caracteres especiais;
4. Definir datas, números, moedas e percentuais com tipos corretos;
5. Aplicar `ARRUMAR`, `LIMPAR` e padronização de caixa somente quando necessário;
6. Criar uma chave única e investigar duplicidades antes de removê-las;
7. Padronizar nomes de modelos, regiões, canais e status por tabelas de referência;
8. Separar campos compostos, como cidade/UF;
9. Registrar nulos como nulos, sem substituir automaticamente por zero;
10. Converter o resultado em Tabela do Excel e nomeá-la `tb_vendas`.

## KPIs e Big Numbers

| KPI | Definição | Fórmula conceitual |
|---|---|---|
| Receita líquida | Valor efetivamente vendido | `SOMA(Receita_Liquida)` |
| Unidades vendidas | Volume concluído | `SOMA(Quantidade)` |
| Preço médio por unidade | Receita por veículo | `Receita líquida / Unidades` |
| Margem bruta | Resultado antes das despesas | `Receita líquida - Custo` |
| Margem bruta % | Rentabilidade relativa | `Margem bruta / Receita líquida` |
| Atingimento da meta | Realizado em relação ao planejado | `Receita líquida / Meta` |
| Crescimento YoY | Evolução contra o mesmo período anterior | `(Atual - Ano anterior) / Ano anterior` |
| Crescimento MoM | Evolução contra o mês anterior | `(Atual - Mês anterior) / Mês anterior` |
| Desconto médio % | Intensidade de desconto | `Desconto / Preço de lista` |
| Participação por modelo | Peso de cada modelo nas vendas | `Unidades do modelo / Unidades totais` |
| Mix eletrificado | Participação de BEV/PHEV | `Unidades eletrificadas / Unidades totais` |
| Ticket médio por transação | Receita por pedido | `Receita líquida / Vendas distintas` |

Os cinco cartões principais recomendados são: **Receita Líquida**, **Unidades Vendidas**, **Preço Médio**, **Margem Bruta %** e **Atingimento da Meta**. Se custo ou meta não estiverem disponíveis, substitua-os por **Crescimento YoY** e **Modelo Mais Vendido**.

### Exemplos de fórmulas

Considerando a tabela `tb_vendas`:

```excel
=SOMASES(tb_vendas[Receita_Liquida];tb_vendas[Status];"Concluída")
=SOMASES(tb_vendas[Quantidade];tb_vendas[Status];"Concluída")
=SEERRO(Receita_Liquida/Unidades_Vendidas;0)
=SEERRO((Receita_Liquida-Custo_Total)/Receita_Liquida;0)
=SEERRO(Receita_Liquida/Meta_Receita;0)
```

Os nomes de funções e o separador podem variar conforme o idioma e a configuração regional do Excel.

## Arquitetura do arquivo Excel

| Aba | Finalidade |
|---|---|
| `README` | Objetivo, versão, autor e instruções rápidas |
| `Base_Original` | Dados recebidos, preservados sem edição |
| `Base_Tratada` | Tabela limpa utilizada nas análises |
| `Dicionario_Regras` | Definições dos campos e histórico de transformações |
| `Calendario` | Dimensão de datas, se utilizado Modelo de Dados |
| `Calculos` | Tabelas Dinâmicas, medidas e áreas auxiliares |
| `Dashboard` | Painel final interativo |
| `Validacao` | Reconciliação dos números e checklist de testes |

## Layout do dashboard

### Faixa superior

- Título e período selecionado;
- Segmentações por ano, região, modelo, motorização e canal;
- Linha do tempo para navegação mensal ou trimestral.

### Primeira linha

- Cinco cartões de Big Numbers;
- Variação contra o período anterior em tamanho menor;
- Sinalização positiva, neutra ou negativa com texto e cor.

### Área analítica

- **Gráfico de linha:** receita e/ou unidades ao longo do tempo;
- **Barras horizontais:** ranking de modelos por receita ou volume;
- **Colunas:** desempenho por região ou concessionária;
- **Barras 100% empilhadas:** composição por motorização;
- **Dispersão opcional:** preço médio versus volume, com tamanho pela receita;
- **Tabela de detalhe:** modelo, unidades, receita, margem e variação.

Evite gráficos 3D, velocímetros decorativos, excesso de cores e eixos cortados sem indicação. Use títulos que expressem a pergunta respondida, como **"Quais modelos concentram a maior receita?"**.

## Direção visual

- Tema claro como padrão;
- Fundo branco ou cinza muito claro;
- Texto em preto/grafite de alto contraste;
- Cinzas para contexto e hierarquia;
- Vermelho apenas para seleção, alerta ou destaque;
- Cartões com bastante espaço interno e bordas discretas;
- Fonte Aptos, Arial ou outra fonte licenciada e disponível;
- Alinhamento por grade e espaçamento consistente;
- Formato monetário abreviado nos cartões e completo nos detalhes.

A direção foi inspirada em princípios públicos do Porsche Design System, como preferência por tema claro, conjunto limitado de cores, contraste acessível, hierarquia tipográfica e uso consistente de grade e espaçamento. Ela não reproduz nem substitui o manual oficial da marca.

## Passo a passo de construção

1. Importar o arquivo de dados para a aba `Base_Original`;
2. Criar uma consulta no Power Query e aplicar as regras de limpeza;
3. Carregar o resultado em `Base_Tratada` como `tb_vendas`;
4. Criar o dicionário de dados e registrar as transformações;
5. Montar Tabelas Dinâmicas ou medidas no Modelo de Dados;
6. Calcular e reconciliar os KPIs com a base;
7. Criar gráficos dinâmicos vinculados à mesma fonte;
8. Inserir segmentações e linha do tempo;
9. Conectar os filtros a todas as Tabelas Dinâmicas relevantes;
10. Aplicar o layout e a formatação visual;
11. Executar os testes da aba `Validacao`;
12. Ocultar somente as abas auxiliares que não precisam ser usadas pelo público;
13. Atualizar todas as consultas e salvar a versão final.

## Como utilizar

1. Baixe e abra o arquivo `.xlsx` no Microsoft Excel;
2. Se solicitado, habilite a atualização das conexões de dados;
3. Acesse a aba `Dashboard`;
4. Utilize as listas suspensas para filtrar região, modelo e motorização;
5. Selecione `Todos` para retornar à visão geral;
6. Use **Dados > Atualizar Tudo** após substituir ou acrescentar dados na tabela de origem.

> Para criar e configurar todos os tipos de segmentação, conexões e Tabelas Dinâmicas, recomenda-se utilizar a versão desktop do Excel.

## Validação e critérios de aceite

- [ ] A soma da receita do dashboard é igual à soma das vendas válidas da base;
- [ ] Cancelamentos e devoluções seguem uma regra documentada;
- [ ] O ID da venda é único ou as duplicidades estão justificadas;
- [ ] Não existem fórmulas com erros `#N/D`, `#VALOR!` ou `#DIV/0!`;
- [ ] Todos os cartões respondem aos filtros aplicáveis;
- [ ] As segmentações estão conectadas às Tabelas Dinâmicas corretas;
- [ ] Percentuais exibem numerador e denominador coerentes;
- [ ] Datas incompletas não são comparadas como períodos completos;
- [ ] Unidades técnicas estão padronizadas;
- [ ] Gráficos possuem títulos, unidades e escalas legíveis;
- [ ] Conclusões podem ser reproduzidas diretamente a partir da base;
- [ ] Dados pessoais foram removidos ou anonimizados.

## Tecnologias e ferramentas

- Microsoft Excel;
- Power Query;
- Tabelas e Gráficos Dinâmicos;
- Segmentação de Dados e Linha do Tempo;
- Power Pivot/Modelo de Dados, opcional;
- Agente de IA, como ChatGPT, Claude Code ou GPT personalizado;
- Markdown e GitHub para documentação e versionamento.

## Estrutura sugerida do repositório

```text
dashboard-porsche-agentes-ia/
├── README.md
├── dashboard/
│   └── dashboard_porsche.xlsx
├── data/
│   ├── base_exemplo.csv
│   └── dicionario_dados.md
├── docs/
│   ├── prompts.md
│   ├── arquitetura_agentes.md
│   └── imagens/
│       └── dashboard_preview.png
└── LICENSE
```

## Evidências recomendadas para entrega

- Captura de tela do dashboard final;
- Base de exemplo sem dados pessoais ou confidenciais;
- Arquivo Excel com filtros funcionais;
- Prompts utilizados e principais respostas da IA;
- Registro das transformações executadas;
- Checklist de validação preenchido;
- Breve relato sobre decisões humanas, limitações e aprendizados.

## Limitações

- A qualidade dos resultados depende da qualidade e da granularidade da base;
- Margem, meta, crescimento e participação só podem ser calculados com os campos adequados;
- As respostas dos agentes devem ser verificadas antes de alterar fórmulas ou decisões de negócio;
- Uma base demonstrativa não representa necessariamente resultados reais da Porsche;
- O Excel pode apresentar diferenças de funções, separadores e recursos conforme versão e idioma.

## Aprendizados

O projeto demonstra que agentes de IA podem acelerar o diagnóstico de dados, sugerir métricas, documentar regras e apoiar a construção visual. A confiabilidade, entretanto, depende de boas instruções, contexto suficiente, validações determinísticas e revisão humana. O principal ganho não está apenas em gerar um dashboard, mas em criar um processo analítico reproduzível e auditável.

## Referências

- [Porsche Design System](https://designsystem.porsche.com/)
- [Visão geral de Tabelas e Gráficos Dinâmicos — Microsoft](https://support.microsoft.com/en-us/excel/overview-of-pivottables-and-pivotcharts)
- [Usar segmentações para filtrar dados — Microsoft](https://support.microsoft.com/en-us/excel/get-started/use-slicers-to-filter-data)
- [Criar e compartilhar um dashboard no Excel — Microsoft](https://support.microsoft.com/en-us/excel/create-and-share-a-dashboard-with-excel-and-microsoft-groups)

## Autor

Desenvolvido por **Carlos** como projeto de portfólio para a DIO.

## Licença

Este projeto pode ser disponibilizado sob a licença MIT. Antes da publicação, confira se todos os dados, imagens, fontes e demais recursos incluídos permitem redistribuição pública.
