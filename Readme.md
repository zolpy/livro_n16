# Lotofácil: Estatística e Análises Computacionais com Python

Este repositório contém os notebooks e recursos práticos apresentados no livro **"Lotofácil: Estatística e Análises Computacionais com Python"**, de autoria de **Luiz Brandão**.

O objetivo deste projeto é aplicar o rigor da ciência de dados e da estatística para analisar padrões históricos da Lotofácil, utilizando algoritmos desenvolvidos em Python e interfaces interativas via Gradio.

## 🚀 O que você encontrará aqui?

Neste repositório, estão disponíveis os notebooks (.ipynb) projetados para execução direta no **Google Colab**. Eles cobrem desde a base teórica até o desenvolvimento do **Simulador de Elite**.

### 🛠 Funcionalidades Principais:
* **Filtro de Inéditos:** Cruzamento em tempo real com o banco de dados histórico para evitar jogos que já foram sorteados.
* **Análise de Paridade e Primos:** Algoritmos para filtragem de jogos fora dos padrões estatísticos ideais.
* **Métrica da Moldura e DNA:** Controle geométrico e de repetição do concurso anterior.
* **Simulador Interativo:** Interface construída com Gradio para geração de jogos de alta performance.

## 📂 Organização do Repositório

* `/notebooks`: Arquivos do Google Colab com o código-fonte detalhado.
* `/dados`: Link para a base histórica utilizada (ou instruções para download).
* `README.md`: Documentação principal do projeto.

## 💻 Como utilizar

1. Acesse o notebook de interesse na pasta `/notebooks`.
2. Clique no botão **"Open in Colab"** (se disponível) ou faça o upload do arquivo para o seu [Google Colab](https://colab.research.google.com/).
3. Certifique-se de montar o seu Google Drive para que o código possa acessar a base de dados em Excel conforme as instruções nos notebooks.

```python
from google.colab import drive
drive.mount('/content/drive')
