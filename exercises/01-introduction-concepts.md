# Exercício 1: introdução à ciência de dados e ao aprendizado de máquina

Respostas do autor. Os enunciados foram resumidos.

## 1. Método flexível ou inflexível?

| Cenário | Resposta | Justificativa |
|---|---|---|
| (a) n muito grande e p pequeno | Flexível | Modelos não paramétricos exigem mais dados, e aqui eles estão disponíveis. |
| (b) p muito grande e n pequeno | Inflexível | Com poucas observações, é mais seguro assumir uma forma fixa, como a linear. |
| (c) Relação altamente não linear | Flexível | Modelos não paramétricos não assumem linearidade entre preditores e resposta. |
| (d) Variância do erro extremamente alta | Inflexível | Um modelo flexível se ajustaria aos ruídos dos dados. |

## 2. Classificação ou regressão? Inferência ou previsão?

| Cenário | Problema | Interesse | n | p |
|---|---|---|---|---|
| (a) Fatores que afetam o salário do CEO nas 500 maiores empresas dos EUA | Regressão | Inferência | 500 | 3 (lucro, número de funcionários e setor) |
| (b) Sucesso ou fracasso de um novo produto, com base em 20 produtos semelhantes | Classificação | Previsão | 20 | 13 (preço, orçamento de marketing, preço da concorrência e outras dez variáveis) |
| (c) Variação semanal da taxa USD/Euro em 2012 | Regressão | Previsão | 52 | 3 (variações dos mercados dos EUA, britânico e alemão) |

## 3. Aplicações reais

### Classificação

| Aplicação | Resposta | Preditores | Objetivo |
|---|---|---|---|
| Detecção de fraude em transações financeiras | Transação fraudulenta (sim/não) | Valor da transação, localização, histórico do cliente, tipo de compra, hora do dia | Previsão, para agir imediatamente |
| Diagnóstico médico assistido por IA | Doença presente (sim/não) | Idade, sexo, sintomas, exames laboratoriais, histórico familiar | Previsão, para apoiar decisões clínicas |
| Churn de clientes em telecom | Cancelamento nos próximos 3 meses (sim/não) | Tempo de contrato, uso de dados, reclamações, valor da fatura, interações com suporte | Previsão, para aplicar ações de retenção |

### Regressão

| Aplicação | Resposta | Preditores | Objetivo |
|---|---|---|---|
| Precificação de imóveis | Preço do imóvel (R$) | Localização, metragem, número de quartos, idade do imóvel, vagas de garagem | Previsão, para definir estratégias de mercado |
| Demanda de energia | Consumo de energia (MWh) | Temperatura, umidade, hora do dia, dia da semana, histórico de consumo | Previsão, para otimizar a operação e evitar sobrecarga |
| Relação entre publicidade e vendas | Vendas mensais (R$) | Gastos em TV, rádio, internet e promoções | Inferência, para entender o impacto de cada canal |

### Agrupamento

- **Segmentação de clientes em e-commerce:** agrupar clientes por padrões de compra, frequência, ticket médio e categorias preferidas para criar campanhas personalizadas.
- **Agrupamento de documentos por tópicos:** organizar automaticamente notícias, artigos científicos ou posts de redes sociais por temas semelhantes.
- **Padrões geoespaciais em crimes:** agrupar ocorrências por localização, horário e tipo de crime para identificar hotspots e apoiar políticas de segurança.

## 4. Abordagem paramétrica e não paramétrica

| Característica | Paramétrica | Não paramétrica |
|---|---|---|
| Modelo | Assume uma forma funcional fixa para a relação entre preditores e resposta. | Não assume forma pré-definida; a relação é aprendida diretamente dos dados. |
| Complexidade | Mais simples, com menos parâmetros a estimar. | Mais complexa; geralmente requer mais dados para um bom desempenho. |
| Flexibilidade | Limitada pela forma funcional escolhida. | Alta, com melhor adaptação a relações não lineares. |
| Exemplos | Regressão linear, regressão logística, LDA. | KNN, árvores de decisão, SVM com kernel. |

**Vantagens da abordagem paramétrica:** ajuste mais simples e rápido, menor variância, menor necessidade de dados e interpretação mais fácil.

**Desvantagens:** viés de especificação quando a forma escolhida está errada, baixa flexibilidade e menor adaptação a padrões mais sutis.

## 5. Dataset Auto

- **Preditores quantitativos:** cylinders, displacement, horsepower, weight, acceleration e year. A variável mpg também é quantitativa e é a resposta no último item.
- **Preditores qualitativos:** origin e name.
- **Previsão de mpg:** o peso parece ser o preditor mais adequado, porque o consumo em mpg diminui quando o peso aumenta (correlação de -0,83). Displacement (-0,81), horsepower e cylinders (-0,78) também são úteis. A correlação de acceleration é mais fraca (0,42).
