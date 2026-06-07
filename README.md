# Análise de Redes Complexas: Interações Sociais no Filme Titanic (1997)

![Status do Projeto](https://img.shields.io/badge/Status-Concluído-brightgreen)
![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![NetworkX](https://img.shields.io/badge/NetworkX-Análise_de_Grafos-orange)

Projeto de análise de redes complexas utilizando Python e NetworkX para investigar a estrutura social e as relações entre personagens do filme *Titanic (1997)*.

<p align="center">
  <img src="images/grafo.png" width="700">
</p>

---

## 📌 Visão Geral

Redes complexas estão presentes em diversos sistemas do mundo real, como redes sociais, sistemas biológicos e infraestrutura de comunicação. Neste projeto, as interações entre personagens do filme *Titanic (1997)* foram modeladas como um grafo não-direcionado, onde os nós representam os personagens e as arestas indicam interações entre eles extraídas do roteiro do filme. 

A aplicação de métricas clássicas de Teoria dos Grafos e Análise de Redes Sociais (SNA) permitiu quantificar a influência dos personagens, detectar comunidades estruturais, avaliar a robustez da rede contra falhas e identificar padrões emergentes da narrativa de forma puramente computacional.

O trabalho foi desenvolvido no contexto da disciplina **Comunicação e Redes** do **Bacharelado em Ciência e Tecnologia (BC&T)** da **Universidade Federal do ABC (UFABC)**.

---

## 🔬 Técnicas Utilizadas

Durante a análise foram aplicadas técnicas clássicas de Teoria dos Grafos e Análise de Redes Sociais (SNA):

| Técnica | Objetivo |
|----------|----------|
| Degree Centrality | Identificar personagens com maior número de conexões |
| Closeness Centrality | Avaliar proximidade estrutural na rede |
| Betweenness Centrality | Detectar personagens que atuam como pontes |
| Eigenvector Centrality | Medir influência considerando a importância dos vizinhos |
| Louvain Community Detection | Identificar comunidades e agrupamentos |
| K-Core Decomposition | Encontrar o núcleo estrutural da rede |
| Robustness Analysis | Avaliar resistência da rede à remoção de nós |

---

## 📊 Principais Resultados

A análise da rede revelou padrões estruturais consistentes com a narrativa do filme e com propriedades observadas em redes sociais reais.

- Jack Dawson, Rose DeWitt Bukater e Cal Hockley apareceram como os personagens mais centrais da rede.
- A detecção de comunidades refletiu a divisão social entre diferentes grupos de passageiros e tripulantes.
- O coeficiente de agrupamento elevado (0,7437) indicou forte formação de grupos coesos.
- A rede mostrou-se resistente a remoções aleatórias, mas altamente vulnerável à remoção de personagens centrais.
- A estrutura apresentou características compatíveis com redes do tipo small-world e scale-free.

Os detalhes completos da análise podem ser encontrados no notebook do projeto.

---

## 📸 Visualizações

### Grafo Completo da Rede

<p align="center">
  <img src="images/grafo_titanic.png" alt="Grafo da Rede de Personagens do Titanic" width="700">
</p>

### Comunidades Detectadas

<p align="center">
  <img src="images/comunidades.png" alt="Comunidades da Rede" width="700">
</p>

### Distribuição dos Graus

<p align="center">
  <img src="images/distribuicao_graus.png" alt="Distribuição de Graus" width="700">
</p>

### Robustez da Rede

<p align="center">
  <img src="images/robustez.png" alt="Análise de Robustez" width="700">
</p>

---

## 🔧 Stack do Projeto

O desenvolvimento do projeto utilizou as seguintes tecnologias e ecossistemas:

| Categoria | Ferramentas |
|:---|:---|
| **Linguagem** | Python |
| **Bibliotecas** | NetworkX, python-louvain, Pandas, NumPy, Matplotlib |
| **Ambiente** | Jupyter Notebook |
| **Visualização** | Gephi |

---

## 📂 Estrutura do Repositório

```text
.
├── images/
│   ├── comunidades.png
│   ├── distribuicao_graus.png
│   ├── grafo_titanic.png
│   ├── grafo.png
│   └── robustez.png
├── LICENSE
├── pyproject.toml
├── README.md
├── titanic_network_analysis.ipynb
└── uv.lock
```
---

## 📦 O Dataset

O arquivo `828.gexf` não está incluso neste repositório.
Faça o download diretamente da fonte original:

> Kaminski, J., Schober, M., Albaladejo, R., Zastupailo, O., & Hidalgo, C. (2018).
> *Moviegalaxies — Social Networks in Movies*. Harvard Dataverse.
> https://doi.org/10.7910/DVN/T4HBA3

Após o download, coloque o arquivo na raiz do repositório antes de executar o notebook.

---

## 🚀 Como Executar

Clone o repositório:

```bash
git clone https://github.com/dasein216/titanic-network-analysis.git
cd titanic-network-analysis
```

Instale as dependências com [uv](https://docs.astral.sh/uv/):

```bash
uv sync
```

Execute o notebook:

```bash
uv run jupyter notebook titanic_network_analysis.ipynb
```
---

## 🔮 Próximos passos

- Análise temporal da evolução das relações.
- Aplicação de técnicas de aprendizado de máquina em grafos (Graph Neural Networks).
- Implementação de visualizações dinâmicas e interativas.
- Comparação entre diferentes algoritmos de detecção de comunidades.

---

## 👥 Autoria

Projeto desenvolvido em colaboração por **Victor Hugo dos Santos Affonso** e **Larissa Laís Barbosa e Silva**.

---

## 📄 Licença
Este projeto está licenciado sob a licença MIT. Consulte o arquivo LICENSE para mais informações.