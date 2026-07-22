# Arquitetura dos Agentes

## Fluxo de trabalho

1. O **Orquestrador** recebe o objetivo, verifica os arquivos e distribui as etapas.
2. O **Agente de Qualidade** audita a base e recomenda tratamentos.
3. O **Analista de Negócio** define KPIs possíveis e suas regras.
4. O **Especialista em Excel e UX** cria a estrutura do painel.
5. O **Revisor de Qualidade** reconcilia números e registra pendências.
6. O responsável pelo projeto aprova a versão destinada à publicação.

## Contrato de entrada e saída

| Agente | Entrada mínima | Saída | Critério de aceite |
|---|---|---|---|
| Orquestrador | objetivo, arquivos e restrições | plano e checklist | todas as tarefas possuem responsável |
| Qualidade | base e chave esperada | perfil da base e regras | nenhuma exclusão sem justificativa |
| Analista | base tratada e dicionário | catálogo de KPIs | cada KPI possui fórmula e campos |
| Excel/UX | métricas aprovadas | planilha e layout | números rastreáveis até a base |
| Revisor | planilha final | relatório de testes | totais reconciliados e erros tratados |

## Guardrails

- Proibido inventar valores ou completar nulos sem regra aprovada.
- A aba `Base_Original` deve permanecer imutável.
- Transformações devem ser descritas em `Dicionario_Regras`.
- Percentuais devem registrar numerador e denominador.
- Comparações devem respeitar períodos completos e unidades equivalentes.
- Dados pessoais devem ser removidos ou anonimizados.
- Informações sintéticas devem ser identificadas como demonstrativas.
- A aprovação final permanece humana.

## Rastreabilidade

O arquivo Excel contém uma aba `Validacao` com controles de receita, quantidade, margem e unicidade. Os prompts ficam versionados neste diretório e a base demonstrativa acompanha o repositório.

