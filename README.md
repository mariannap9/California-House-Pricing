# Projeto de ML de ponta a ponta — California Housing

Projeto da disciplina de **Inteligência Artificial e Computacional** (4º
período), baseado no Capítulo 2 do livro *Hands-On Machine Learning*, de
Aurélien Géron. Implementa, de ponta a ponta, um projeto de Machine
Learning para estimar o **valor mediano dos imóveis** de distritos
censitários da Califórnia (dados do censo de 1990).

## Estrutura do repositório

```
.
├── notebooks/
│   └── Projeto_ML_California_SeuNome.ipynb   # notebook completo (executado)
├── data/        # dataset baixado automaticamente pelo notebook (não versionado)
├── models/      # modelo salvo pelo notebook (não versionado)
├── requirements.txt
└── README.md
```

> Antes de entregar no Google Classroom, renomeie o notebook trocando
> `SeuNome` pelo seu nome completo, conforme pedido no enunciado
> (`Projeto_ML_California_NomeSobrenome.ipynb`).

## O que o notebook contém

1. **Estudo guiado** — as 8 etapas de um projeto de ML (entendimento do
   problema, obtenção dos dados, exploração, divisão treino/teste,
   amostragem estratificada, preparação dos dados com `Pipeline`/
   `ColumnTransformer`, seleção e treinamento de modelos, validação
   cruzada, ajuste de hiperparâmetros com `GridSearchCV`/
   `RandomizedSearchCV`, análise de erros, avaliação final no teste e
   simulação de deploy/monitoramento).
2. **Desafios complementares:**
   - Desafio 1 — Engenharia de atributos (`bedrooms_per_room`)
   - Desafio 2 — Amostragem aleatória vs. estratificada
   - Desafio 3 — Novo ajuste de hiperparâmetros (`max_depth`,
     `min_samples_split`)
   - Desafio 4 — Análise dos 10 maiores erros de previsão
3. **5 questões conceituais** sobre o projeto (regressão supervisionada,
   separação treino/teste, MAE vs. RMSE, Pipeline, overfitting).
4. **Conclusões finais** sobre o problema de negócio, desempenho obtido,
   atributos mais relevantes, limitações e próximos passos.

## Como executar

```bash
# criar e ativar um ambiente virtual
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# instalar as dependências
pip install -r requirements.txt

# abrir o notebook
jupyter lab notebooks/Projeto_ML_California_SeuNome.ipynb
```

O próprio notebook baixa o dataset (`housing.csv`, a mesma base clássica
do livro) na primeira execução, caso ele ainda não exista em `data/`.

## Dataset

[California Housing Prices](https://raw.githubusercontent.com/ageron/handson-ml/master/datasets/housing/housing.csv)
— derivado do censo da Califórnia de 1990 (StatLib repository), com uma
coluna categórica (`ocean_proximity`) adicionada por Aurélien Géron para
fins didáticos.

## Resultado resumido

O modelo final (Random Forest ajustado por `RandomizedSearchCV`) obteve,
no conjunto de teste reservado:

| Métrica | Valor |
|---|---|
| RMSE | ≈ US$ 46.912 |
| MAE | ≈ US$ 31.258 |
| R² | ≈ 0,83 |

Detalhes, limitações e discussão completa dos resultados estão no próprio
notebook (seções "Avaliação final", "Desafios" e "Conclusões finais").

## Licença / uso

Projeto acadêmico, para fins de aprendizagem. O dataset é de domínio
público (StatLib / censo dos EUA de 1990); decisões financeiras reais
exigem dados atualizados e validação adicional.
