## Perguntas Desafio

- Qual filme recomendar para uma pessoa que você não conhece?
  - The Lord of the Rings: The Return of the King (2003) — Filme de drama e aventura que são genêros bem avaliados, também possui alta avaliação crítica. 

- Quais os principais fatores relacionados com alta expectativa de faturamento de um filme?
  - Gênero (ação, aventura, super‑herói tendem a faturar mais).
  - Orçamento e produção (efeitos, escala).
  - Elenco (atores/atrizes).
  - Diretor 

- Quais insights podem ser tirados com a coluna `Overview`? É possível inferir o gênero do filme a partir dessa coluna?
  
    - Sim — é viável com modelos de NLP (TF‑IDF + classificação, embeddings + rede neural, ou fine‑tune de BERT). 

    Tentei aplicar o TF-IDF para extrair informações relevantes da feature Overview e obtive resultados interessantes. A partir dessa abordagem, acredito que seria possível inferir o gênero dos filmes com base nessas informações.


