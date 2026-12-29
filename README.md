# DataPilot

Painel de vendas em Python. Calcula indicadores a partir de um CSV de pedidos, mostra a evolução mensal da receita e responde perguntas em português por meio de um modelo de linguagem, usando as métricas calculadas pelo próprio projeto.

## O que o projeto faz

- **Painel:** receita total, número de pedidos, ticket médio e gráfico de receita por mês, com filtro por categoria.
- **Converse com os dados:** chat que envia a pergunta e as métricas calculadas ao modelo. Usa sempre todos os dados; o filtro do painel não se aplica a ele.

## Dados atuais

O painel lê `data_processed/sales_clean.csv`, com 30 pedidos de 23/01/2025 a 29/12/2025. São 27 concluídos e 3 cancelados, em 8 categorias, 8 cidades e 4 canais (marketplace, site, loja física e aplicativo).

| Indicador | Valor |
| --- | ---: |
| Receita total | R$ 64.515,93 |
| Pedidos concluídos | 27 |
| Unidades vendidas | 77 |
| Clientes únicos | 24 |
| Ticket médio | R$ 2.389,48 |
| Taxa de cancelamento | 10,0% |

Todos os indicadores consideram apenas pedidos concluídos, exceto a taxa de cancelamento, que é calculada sobre todos os pedidos.

### Receita por categoria

| Categoria | Receita |
| --- | ---: |
| Computadores e notebooks | R$ 33.074,05 |
| Móveis ergonômicos | R$ 19.570,55 |
| Acessórios pessoais | R$ 3.886,01 |
| Automação residencial | R$ 2.859,27 |
| Áudio e comunicação | R$ 1.567,42 |
| Periféricos de informática | R$ 1.494,90 |
| Acessórios para escritório | R$ 1.133,22 |
| Iluminação inteligente | R$ 930,51 |

### Receita por mês

| Mês | Receita |
| --- | ---: |
| 2025-01 | R$ 146,90 |
| 2025-02 | R$ 5.777,62 |
| 2025-03 | R$ 712,23 |
| 2025-05 | R$ 5.511,83 |
| 2025-06 | R$ 1.786,82 |
| 2025-07 | R$ 3.879,40 |
| 2025-08 | R$ 16.274,52 |
| 2025-10 | R$ 17.572,74 |
| 2025-11 | R$ 10.247,43 |
| 2025-12 | R$ 2.606,44 |

Abril e setembro não têm pedidos concluídos. O pedido `PED-0017`, cancelado, tem data inválida e por isso não pertence a nenhum mês.

### Duas bases diferentes

`data/sales.csv` é outra base, com 500 pedidos, usada pelo notebook e por `src/preprocess.py`. O arquivo tratado atual **não** foi gerado a partir dela, então os números do notebook (receita de R$ 653.416,96 em 295 pedidos concluídos) não coincidem com os do painel.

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

Use `main.py` como ponto de entrada: `streamlit run src/app.py` falha com `No module named 'src'`, e `python main.py` não inicia o servidor.

## Configuração da IA

O chat usa o [OpenRouter](https://openrouter.ai). Conteúdo do `.env`:

```dotenv
OPENROUTER_API_KEY=sua-chave
OPENROUTER_MODEL=~openai/gpt-mini-latest
```

`OPENROUTER_MODEL` é opcional; o valor acima é o padrão. Sem a chave, o chat apenas pede que ela seja definida.

O repositório ainda não tem `.gitignore`: não inclua o `.env` em commits.

A cada pergunta, `ask_openrouter` envia ao OpenRouter o texto digitado e as métricas agregadas, não as linhas do CSV. As perguntas são independentes: o histórico aparece na tela, mas não é enviado ao modelo. O chat não recebe dados por categoria, produto, cidade ou canal.

`src/llm.py` também contém `run_agent`, uma versão com chamadas de ferramentas que ainda não está ligada à interface.

## Estrutura do projeto

```text
.
├── data/
│   └── sales.csv            # Base original, 500 pedidos
├── data_processed/
│   └── sales_clean.csv      # Base lida pelo painel, 30 pedidos
├── src/
│   ├── app.py               # Interface Streamlit: painel e chat
│   ├── llm.py               # Integração com o OpenRouter
│   ├── metrics.py           # Cálculo dos indicadores
│   └── preprocess.py        # ETL de data/sales.csv
├── main.ipynb               # Análise exploratória e ETL comentado
├── main.py                  # Ponto de entrada da aplicação
├── requirements.txt         # Dependências, incluindo Jupyter
└── pyproject.toml           # Metadados e dependências do projeto
```

## Limitação conhecida: ETL e painel

Não execute `python src/preprocess.py` nem a etapa Load do notebook antes de corrigir a incompatibilidade abaixo. Ambos sobrescrevem `data_processed/sales_clean.csv` com a base de 500 pedidos e gravam em um formato que o painel não lê:

| | Separador | Decimal |
| --- | --- | --- |
| Gravado pelo ETL | `;` | `,` |
| Esperado por `src/app.py` | `,` | `.` |

O resultado é o erro `KeyError: 'status'` ao abrir o painel.

## Tecnologias

Python, pandas, Streamlit, Plotly Express, OpenRouter e Jupyter Notebook.
