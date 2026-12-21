# Dataset do Campeonato Brasileiro de Futebol - 2003 até 2026

Jogos, gols, cartões e estatísticas da Série A do Campeonato Brasileiro desde 2003, e, a partir de 2018,
os boletins financeiros (público, renda e despesas), as súmulas e as escalas de arbitragem da CBF.
Fontes: Google, ge (globoesporte.com) e CBF (súmulas, boletins financeiros e API de escalas).

## Arquivos

| Arquivo | Uma linha por | Temporadas |
|---|---|---|
| `campeonato-brasileiro-full.csv` | partida | 2003–2026 |
| `campeonato-brasileiro-gols.csv` | gol | 2014–2026 |
| `campeonato-brasileiro-cartoes.csv` | cartão | 2014–2026 |
| `campeonato-brasileiro-estatisticas-full.csv` | clube em cada partida | 2015–2026 (2014 parcial) |
| `campeonato-brasileiro-boletins.csv` | partida (boletim financeiro) | 2018–2026 |
| `campeonato-brasileiro-boletins-ingressos.csv` | setor de ingresso | 2018–2026 |
| `campeonato-brasileiro-boletins-despesas.csv` | item de despesa ou retenção | 2018–2026 |
| `campeonato-brasileiro-sumulas.csv` | partida (súmula) | 2018–2026 |
| `campeonato-brasileiro-arbitragem.csv` | oficial em cada partida | 2018–2026 |
| `campeonato-brasileiro-arbitros.csv` | oficial de arbitragem | 2018–2026 |
| `data/brasileirao-<ano>.json` | partidas de cada temporada, agrupadas por rodada | 2003–2026 |

Os arquivos se ligam pelo ID da partida (`ID` no `full` e nos `boletins`, `partida_id` nos demais).
A descrição de cada coluna, a cobertura e as observações sobre os dados estão em [Legenda.txt](Legenda.txt).

A temporada 2020 terminou em fevereiro de 2021: os jogos de janeiro e fevereiro de 2021 são da temporada 2020.

## Notebooks

`notebooks/financeiro-bilheteria.ipynb` analisa os boletins financeiros de 2018 a 2026: arrecadação, para onde vai
o dinheiro da bilheteria (estádio, segurança, arbitragem, taxas, INSS e IRRF), jogos com prejuízo, clubes, estádios,
tipos de ingresso e o efeito do público no resultado. Roda com os arquivos atuais, aqui e no Kaggle.

Os demais notebooks em `notebooks/` foram escritos para uma versão antiga do `campeonato-brasileiro-full.csv`
(colunas `Data`, `Placar`, `Vencedor`...) e não rodam com o arquivo atual sem ajustes.

## Licença

Os dados e os notebooks estão sob a licença [Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.pt-br)
([LICENSE](LICENSE)). Você pode usar, adaptar e redistribuir, inclusive para fins comerciais, desde que dê o crédito:

> Adão Duque, *Dataset do Campeonato Brasileiro de Futebol*, https://github.com/adaoduque/Brasileirao_Dataset

## Contato

Dúvidas, sugestões, críticas, favor utilizar um dos canais:<br />
E-mail: adaoduquesn@gmail.com<br />
Telegram: @adaoDuque<br />
