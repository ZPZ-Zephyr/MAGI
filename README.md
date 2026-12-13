# MAGI — Método de Avaliação Geográfica Incremental

## Sobre o projeto

O Método de Avaliação Geográfica Incremental (MAGI) foi desenvolvido como Trabalho de Conclusão de Curso em Ciência da Computação por Renan Zampeze.

O método tem como objetivo avaliar a contribuição incremental de atributos geográficos na predição de preços imobiliários, considerando diferentes cenários preditivos e estratégias de divisão dos dados.

A implementação utiliza o algoritmo XGBoost para o treinamento dos modelos preditivos e a técnica SHAP para a interpretação das previsões.

## Estrutura do repositório

- `dados/`: base de dados original e base enriquecida com informações geográficas.
- `notebooks/`: implementação do método e experimentos realizados.
- `resultados/`: resultados da análise de robustez espacial e das comparações entre cenários.
- `requirements.txt`: versões de referência das bibliotecas.
- `README.md`: descrição do projeto e instruções de execução.

## Base de dados

O trabalho utiliza a base House Sales in King County, composta por 21.613 registros de transações imobiliárias realizadas entre 2014 e 2015.

- `kc_house_data.csv`: base de dados original.
- `kc_house_data_pois.csv`: base enriquecida com distâncias aos pontos de interesse obtidos do OpenStreetMap.

## Cenários preditivos

- C1: características físicas dos imóveis.
- C2: C1 acrescido das coordenadas geográficas.
- C3: C2 acrescido das distâncias aos pontos de interesse.
- C4: C3 acrescido dos atributos de vizinhança disponíveis na base original.

## Ambiente computacional

Os experimentos foram realizados no Google Colab, utilizando a linguagem Python.

Versão de referência do Python: 3.13.18.

As versões de referência das bibliotecas estão disponíveis no arquivo `requirements.txt`. Essas versões foram identificadas posteriormente aos experimentos originais, com exceção da OSMnx, cuja versão foi estimada.

## Instruções de execução

1. Faça o download ou clone o repositório.
2. Abra os notebooks no Google Colab.
3. Instale as dependências utilizando o arquivo `requirements.txt`.
4. Ajuste os caminhos dos arquivos conforme o ambiente de execução.
5. Execute os notebooks na seguinte ordem:

   - 01 - Main - Renan Zampeze.ipynb
   - 02 - Validacao Agrupada - Renan Zampeze.ipynb
   - 03 - Análise Robustez Espacial - Renan Zampeze.ipynb

O notebook `TCC - Renan Zampeze - Versão Final.ipynb` preserva os resultados utilizados na elaboração do artigo.

## Reprodutibilidade

Os notebooks, as bases de dados e os resultados experimentais são organizados de modo a favorecer a reprodução dos experimentos.

Recomenda-se utilizar a base enriquecida disponibilizada no repositório, uma vez que novas consultas ao OpenStreetMap podem retornar informações diferentes daquelas obtidas durante a pesquisa.

Os notebooks 02 e 03 podem ser executados utilizando os arquivos CSV fornecidos, sem repetir a consulta ao OpenStreetMap.

As versões de referência das bibliotecas ainda não foram verificadas mediante uma nova execução integral dos experimentos.

## Autor

Renan Zampeze

Trabalho de Conclusão de Curso em Ciência da Computação — 2026.