# Projeto

Um Projeto de Machine Learning que utiliza uma **Rede Neural Convolucional (CNN)** para prever o peso de Pokémon a partir de suas imagens.

---

## Descrição

Este projeto treina um modelo de Deep Learning usando imagens de Pokémon para prever seus pesos reais.

Além da imagem, o modelo também utiliza uma feature auxiliar chamada **pixel ratio**, que representa a proporção de pixels visíveis do Pokémon.

---

## Tecnologias utilizadas

* Python 3.12+
* PyTorch
* Torchvision
* Torchmetrics
* Pandas
* NumPy
* Pillow

---

## Estrutura do projeto

```
projeto/
│
├── pokemon.ipynb
├── pokemon.csv
├── sprites/
│   └── sprites/
│       └── pokemon/
│           ├── 1.png
│           ├── 2.png
│           └── ...
```

---

## Instalação

### 1. Clone o repositório

```
git clone https://github.com/l-Luiz-Henrique-l/PokeML.git
cd seu-repositorio
```

---

### 2. Instale as dependências

```
pip install torch torchvision torchaudio pandas numpy pillow torchmetrics sympy==1.12
```

---

## Preparação dos dados

### 1. Baixar sprites

```
git clone https://github.com/PokeAPI/sprites.git
```

Certifique-se de que as imagens estão em:

```
sprites/sprites/pokemon/
```

## ▶️ Como executar

Abra o notebook:

```
pokemon.ipynb
```

E execute todas as células.

---

## Métricas avaliadas

* RMSE (Root Mean Squared Error)
* Pearson Correlation (Correlação Linear)
* Spearman Correlation (Correlação de Rank)
* Outlier Rate
---

## Licença

Este projeto é open-source e pode ser utilizado para fins educacionais :D.
