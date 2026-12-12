# Estimativa de rating a partir da qualidade das jogadas

Projeto de reconhecimento de padrões que estima o rating de um jogador de xadrez a partir de métricas extraídas da partida (erros, blunders e perda média de avaliação), usando o motor Stockfish.

O fluxo completo está no notebook `main.ipynb`: extração do dataset a partir de um PGN do Lichess, treino de regressores e comparação de erros.

## O que o projeto faz

1. Lê partidas do dump PGN `lichess_db_standard_rated_2013-01.pgn`.
2. Analisa cada lance com o Stockfish (profundidade 8).
3. Gera o CSV `lichess_dataset.csv` com uma linha por jogador (brancas e pretas).
4. Treina modelos para prever `rating` a partir das features da partida.
5. Compara MAE e RMSE entre os modelos.

A amostragem equilibra faixas de rating: até 1000 partidas por faixa (`< 1200`, `1200–1600`, `1600–2000`, `≥ 2000`). No treino atual o CSV tem **4000** linhas.

## Features

| Coluna | Significado |
| --- | --- |
| `rating` | Elo do jogador (alvo) |
| `move_count` | Número de lances da partida |
| `acpl` | Perda média de centipawns (Average Centipawn Loss) |
| `blunders` | Lances com perda > 300 cp |
| `mistakes` | Lances com perda entre 100 e 300 cp |
| `first_blunder` | Lance do primeiro blunder (ou o último lance, se não houver) |
| `first_mistake` | Lance do primeiro mistake (ou o último lance, se não houver) |

O modelo usa todas as colunas acima, **exceto** `rating`.

## Modelos e resultados

Divisão 80/20, `random_state=42`, features padronizadas com `StandardScaler`.

| Modelo | RMSE | MAE |
| --- | --- | --- |
| MLPRegressor | 273.13 | 225.41 |
| RandomForestRegressor | 279.08 | 226.15 |
| SGDRegressor | 281.82 | 234.58 |
| LinearSVR | 345.88 | 285.53 |

O `MLPRegressor` teve o menor erro. O `RandomForestRegressor` também gera um gráfico de importância das variáveis.

## Como executar

### Dependências

Python 3.11+ (a biblioteca `chess` 2.x exige isso).

```bash
pip install -r requirements.txt
```

O Stockfish não vem no `requirements.txt`. No Ubuntu/Debian (e no Colab):

```bash
sudo apt install stockfish
```

O notebook espera o binário em `/usr/games/stockfish`. Ajuste `STOCKFISH_PATH` se o caminho for outro.

### Dataset

Baixe o dump PGN do Lichess (janeiro de 2013) e coloque o arquivo na raiz do projeto com o nome:

```text
lichess_db_standard_rated_2013-01.pgn
```

Fonte: [database.lichess.org](https://database.lichess.org/).

### Notebook

Abra e execute `main.ipynb` na ordem das células.

A extração do CSV é lenta: cada lance passa pelo Stockfish. A célula de análise já interrompe quando todas as faixas atingem a meta. Se `lichess_dataset.csv` já existir, você pode pular a extração e ir direto para o treino.

## Estrutura

```text
.
├── main.ipynb              # extração + treino
├── requirements.txt
├── lichess_dataset.csv     # gerado (não versionado)
└── lichess_db_standard_rated_2013-01.pgn   # dump local
```
