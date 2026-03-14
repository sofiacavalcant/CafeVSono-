# cafe e qualidade do sono

projeto de análise de dados focado em entender como o consumo de café afeta o sono das pessoas.

## sobre o projeto

a empresa Health&Life Analytics queria entender melhor o perfil dos clientes e como hábitos como café, estresse e atividade física se relacionam com a qualidade do sono. usei um dataset sintético com 10 mil registros pra isso.

## o que tem aqui

```
cafe_sono_analysis.ipynb           -> notebook com toda a análise
dados_cafe_sono_10000.csv          -> dataset original
dataset_processado_final.csv       -> dados após o preprocessamento
melhor_modelo_qualidade_sono.pkl   -> modelo salvo
scaler.pkl                         -> normalizador
fig_*.png                          -> graficos gerados
```

## como rodar

precisa ter python 3.8+ e as bibliotecas abaixo:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

abre o notebook no jupyter ou google colab e roda as células em ordem.

## o que foi feito

**EDA**: análise inicial dos dados, distribuições, correlações, nulos etc

**visualizações**: gráficos comparando café x sono, estresse x sono, segmentação por gênero e faixa etária, heatmap de cafeína x estresse

**modelo**: testei 3 modelos de classificação pra prever a qualidade do sono. o melhor foi Regressão Logística com ~99% de acurácia

## resultados

| modelo | acurácia |
|--------|----------|
| Regressao Logistica | 99.15% |
| Gradient Boosting | 97.25% |
| Random Forest | 97.20% |

## principais achados

- quem bebe mais café tende a dormir menos horas
- estresse é o fator que mais influencia a qualidade do sono
- atividade física tem uma relação positiva com o sono
- gênero não faz muita diferença nesse dataset
