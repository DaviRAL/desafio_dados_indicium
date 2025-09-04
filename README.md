# Desafio Indicium — Previsão de IMDB_Rating

Resumo
- Notebook principal: `primeiro_teste.ipynb`
- Dataset: `data/desafio_indicium_imdb.csv`
- Objetivo: treinar e ajustar um RandomForest para prever `IMDB_Rating` e salvar o pipeline treinado em `.pkl`.

Pré-requisitos (Windows)
- Python 3.8+
- Recomenda-se criar um ambiente virtual:
  - python -m venv .venv
  - .venv\Scripts\activate

Instalação das dependências
- Se existir `requirements.txt`:
  - pip install -r requirements.txt
- Ou instalar pacotes usados no notebook:
  - pip install numpy pandas scikit-learn joblib xgboost lightgbm category_encoders transformers torch matplotlib seaborn tqdm wordcloud

Como executar
1. Abrir o notebook no Jupyter Notebook / JupyterLab ou no VS Code (com extensão Jupyter).
2. Certificar-se de que o caminho do dataset (`data/desafio_indicium_imdb.csv`) está correto.
3. Executar as células na ordem (EDA → pré-processamento → transformação → tuning).
   - A célula de tuning treina o RandomizedSearchCV sobre um pipeline (pré-processador + RandomForest).
   - O tuning pode demorar dependendo do `n_iter`, `cv` e `n_jobs`.

Rodando o notebook automaticamente (opcional)
- Executar todo o notebook pela linha de comando:
  - jupyter nbconvert --to notebook --execute primeiro_teste.ipynb --ExecutePreprocessor.timeout=600

Modelo salvo
- Após o tuning o pipeline (pré-processador + modelo) será salvo em:
  - `random_forest_best.pkl` (arquivo gerado no diretório do projeto)

Como carregar o modelo em Python
```python
import joblib
import pandas as pd

model = joblib.load("random_forest_best.pkl")  # contém pipeline completo
# Exemplo: usar dados brutos (mesmas colunas do X usado no treino)
X_new = pd.DataFrame([{
    "Released_Year": 2020,
    "Meta_score": 70,
    "Runtime": 120,
    "Gross": 100000000,
    "No_of_Votes": 50000,
    "Genre": "Drama"
    # incluir outras colunas esperadas pelo preprocessor
}])
pred = model.predict(X_new)
print(pred)
```

Observações
- Ajuste o espaço de busca e `n_iter` para equilibrar tempo de execução e qualidade.
- Verifique que as colunas de `X_new` correspondem exatamente às colunas esperadas pelo `preprocessor`.
- Salve `requirements.txt` se pretende reproduzir o ambiente