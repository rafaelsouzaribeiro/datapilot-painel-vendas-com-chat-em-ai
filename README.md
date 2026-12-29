# DataPilot

Painel de vendas em Python. Calcula indicadores a partir de um CSV de pedidos, mostra a receita por mês e responde perguntas em português com um modelo de linguagem, usando as métricas calculadas pelo próprio projeto.

## O que o projeto faz

- **Painel:** receita total, número de pedidos, ticket médio e gráfico de receita por mês, com filtro por categoria.
- **Converse com os dados:** chat que envia a pergunta e as métricas calculadas ao modelo. Usa sempre todos os dados; o filtro do painel não se aplica a ele.

## Como executar

Requer Python 3.11 ou superior. Execute tudo a partir da raiz do projeto.

1. Crie e ative um ambiente virtual (no Windows, ative com `.venv\Scripts\activate`):

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

2. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

3. Para usar o chat, crie um arquivo `.env` na raiz (veja [Configuração da IA](#configuração-da-ia)). O painel funciona sem ele.

4. Inicie a aplicação:

   ```bash
   streamlit run main.py
   ```

## Dados

`data_processed/sales_clean.csv` tem 500 pedidos de 01/01/2025 a 31/12/2025, sem valores ausentes nem duplicatas: 295 concluídos e 205 cancelados. São 14 produtos em 5 categorias, 12 cidades, 4 canais e 99 clientes.

| Indicador | Valor |
| --- | ---: |
| Receita total | R$ 653.416,96 |
| Pedidos concluídos | 295 |
| Unidades vendidas | 890 |
| Clientes únicos | 94 |
| Ticket médio | R$ 2.214,97 |
| Taxa de cancelamento | 41,0% |

Os indicadores e as tabelas abaixo consideram apenas pedidos concluídos. A exceção é a taxa de cancelamento, calculada sobre todos os pedidos.

### Receita por mês

Dezembro teve a maior receita do ano, e novembro, a menor.

| Mês | Pedidos | Receita |
| --- | ---: | ---: |
| 2025-01 | 21 | R$ 44.506,19 |
| 2025-02 | 24 | R$ 46.705,60 |
| 2025-03 | 23 | R$ 41.956,85 |
| 2025-04 | 29 | R$ 57.568,92 |
| 2025-05 | 31 | R$ 60.088,68 |
| 2025-06 | 20 | R$ 47.450,12 |
| 2025-07 | 24 | R$ 62.217,73 |
| 2025-08 | 16 | R$ 47.156,26 |
| 2025-09 | 32 | R$ 64.338,78 |
| 2025-10 | 26 | R$ 56.678,77 |
| 2025-11 | 17 | R$ 39.114,24 |
| 2025-12 | 32 | R$ 85.634,82 |

### Receita por categoria

| Categoria | Pedidos | Receita | Participação |
| --- | ---: | ---: | ---: |
| Acessórios | 74 | R$ 149.505,11 | 22,9% |
| Utilidades | 63 | R$ 142.747,34 | 21,8% |
| Casa Inteligente | 61 | R$ 132.317,02 | 20,3% |
| Eletrônicos | 49 | R$ 114.715,39 | 17,6% |
| Móveis | 48 | R$ 114.132,10 | 17,5% |

### Receita por canal

| Canal | Pedidos | Receita | Participação |
| --- | ---: | ---: | ---: |
| Marketplace | 80 | R$ 187.038,46 | 28,6% |
| Aplicativo | 70 | R$ 177.529,25 | 27,2% |
| Site | 72 | R$ 153.804,89 | 23,5% |
| Loja física | 73 | R$ 135.044,36 | 20,7% |

### Cinco produtos com maior receita

| Produto | Unidades | Receita |
| --- | ---: | ---: |
| Notebook Pulse 14 | 84 | R$ 74.815,62 |
| Garrafa Térmica | 72 | R$ 63.376,52 |
| Mesa Office | 90 | R$ 60.110,70 |
| Luminária de Mesa | 86 | R$ 59.770,94 |
| Headset Cloud | 59 | R$ 54.313,27 |

### Colunas

| Coluna | Descrição |
| --- | --- |
| `pedido_id` | Identificador do pedido, como `PED-0001` |
| `data` | Data do pedido, em `AAAA-MM-DD` |
| `produto`, `categoria` | Item vendido e sua categoria |
| `cliente_id` | Identificador do cliente, como `CLI-019` |
| `cidade`, `canal` | Local e canal da venda |
| `quantidade`, `preco_unitario` | Unidades e preço por unidade, em reais |
| `status` | `concluido` ou `cancelado` |
| `receita` | Calculada: `quantidade` × `preco_unitario` |
| `mes` | Calculada: mês do pedido, em `AAAA-MM` |

`receita` também é preenchida nos pedidos cancelados. Para chegar aos valores acima, filtre `status` por `concluido`.

## Como os dados são tratados

Ao carregar os dados, o painel lê `data/sales.csv`, padroniza textos, status e tipos, cria `receita` e `mes` e **regrava** `data_processed/sales_clean.csv`. Portanto:

- Para mudar os dados, edite `data/sales.csv`. Alterações feitas em `sales_clean.csv` são perdidas.
- O resultado fica em cache. Depois de editar a base, reinicie a aplicação ou limpe o cache pelo menu do Streamlit.

`src/preprocess.py` e o notebook `main.ipynb` têm um ETL próprio, que não é necessário para abrir o painel. Eles também removem duplicatas e registros inválidos, etapa que o painel não faz, e gravam o mesmo arquivo em outro formato:

| | Separador | Decimal |
| --- | --- | --- |
| Painel (`src/app.py`) | `,` | `.` |
| ETL (`src/preprocess.py` e notebook) | `;` | `,` |

O painel sobrescreve a versão do ETL na próxima carga. Com a base atual, os indicadores são os mesmos nos dois casos.

## Configuração da IA

O chat usa o [OpenRouter](https://openrouter.ai). Conteúdo do `.env`:

```dotenv
OPENROUTER_API_KEY=sua-chave
OPENROUTER_MODEL=~openai/gpt-mini-latest
```

`OPENROUTER_MODEL` é opcional; o valor acima é o padrão. Sem a chave, o chat apenas pede que ela seja definida. O `.env` já está no `.gitignore`.

A cada pergunta, o projeto envia ao OpenRouter o texto digitado e as métricas agregadas, não as linhas do CSV. Isso traz dois limites:

- O modelo só conhece os indicadores gerais e a receita por mês. Ele não recebe dados por categoria, produto, cidade ou canal.
- As perguntas são independentes: o histórico aparece na tela, mas não é enviado ao modelo.

`src/llm.py` também contém `run_agent`, uma versão com chamadas de ferramentas que ainda não está ligada à interface.

## Estrutura do projeto

```text
.
├── data/
│   └── sales.csv            # Base original, 500 pedidos
├── data_processed/
│   └── sales_clean.csv      # Base tratada, gerada pelo painel
├── src/
│   ├── app.py               # Interface Streamlit: carga, painel e chat
│   ├── llm.py               # Integração com o OpenRouter
│   ├── metrics.py           # Cálculo dos indicadores
│   └── preprocess.py        # ETL independente do painel
├── main.ipynb               # Análise exploratória e ETL comentado
├── main.py                  # Ponto de entrada da aplicação
├── requirements.txt         # Dependências, incluindo Jupyter
└── pyproject.toml           # Metadados e dependências do projeto
```

## Tecnologias

Python, pandas, Streamlit, Plotly Express, OpenRouter e Jupyter Notebook.
