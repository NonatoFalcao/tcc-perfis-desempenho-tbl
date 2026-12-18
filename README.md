# Perfis de Desempenho em Avaliações Team-Based Learning

Código do Trabalho de Conclusão de Curso **"Identificação de Perfis de Desempenho e sua Relação com Fatores Socioeconômicos em Avaliações Team-Based Learning por meio de Técnicas de Machine Learning: um Estudo no CESUPA"**, apresentado ao curso de Bacharelado em Ciência da Computação do Centro Universitário do Pará (CESUPA), 2026.

**Autores:** Raimundo Nonato de Oliveira Falcão Neto e Guilherme Maciel dos Santos
**Orientadora:** Profa. Me. Polyana Santos Fonseca Nascimento
**Coorientador:** Prof. Dr. Vitor Hugo Freitas Gomes

## Sobre os dados

Os dados **não estão incluídos** neste repositório. As notas das avaliações TBL e as respostas do formulário socioeconômico envolvem informações de estudantes e foram utilizadas mediante aprovação do Comitê de Ética em Pesquisa do CESUPA, sob compromisso de sigilo. A matrícula foi usada apenas como identificador temporário no pré-processamento e no cruzamento das bases e é removida após o cruzamento.

## Estrutura

Os notebooks devem ser executados nesta ordem, pois cada etapa lê arquivos gerados pela anterior:

| Ordem | Notebook | Etapa |
|---|---|---|
| 1 | `agrupamento_notas/clustering.ipynb` | Tratamento das notas, nota relativa e agrupamento (K-Means, DBSCAN, Fuzzy C-Means, SOM) |
| 2 | `agrupamento_socioeconomicas/clustering.ipynb` | Tratamento do formulário, codificação e agrupamento socioeconômico (K-Means, SOM) |
| 3 | `associacao_fatores/associacao.ipynb` | Qui-quadrado, V de Cramér, permutação de Monte Carlo, ANOVA e Apriori |
| 4 | `associacao_fatores/associacao_genero.ipynb` | Análise de sensibilidade do gênero (categoria "Outro" mantida separadamente) |
| 5 | `classificacao/classificacao_cat_agrupada.ipynb` | Classificação (MLP, Árvore de Decisão, Random Forest, SVM, Regressão Logística, XGBoost) |
| 6 | `resultados/analise_resultados.ipynb` | Visualizações complementares |

## Requisitos

Python 3.11 com as bibliotecas:

```
numpy pandas matplotlib seaborn scipy statsmodels scikit-learn
xgboost tensorflow scikeras optuna minisom scikit-fuzzy mlxtend
```

## Reprodutibilidade

As análises usam sementes fixas. O treinamento da rede neural (MLP), porém, não é totalmente determinístico, e novas execuções podem produzir valores ligeiramente diferentes dos reportados no trabalho.

## Licença

MIT. Veja o arquivo `LICENSE`.
