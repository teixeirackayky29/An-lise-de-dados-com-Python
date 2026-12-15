<div align="center">
  <h1>📊 Análise de Dados com Python</h1>
  <p><strong>Portfólio de Exercícios Práticos — Bootcamp Data Analytics | Generation Brasil</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
    <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas" />
    <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />
    <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white" alt="Matplotlib" />
    <img src="https://img.shields.io/badge/Seaborn-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Seaborn" />
    <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter" />
  </p>
</div>

---

## 🎯 Sobre o Repositório

Este repositório reúne minha evolução prática na trilha de **Análise de Dados com Python**, desenvolvida durante o bootcamp de **Data Analytics da Generation Brasil**. 

Os notebooks documentam o ciclo completo de trabalho de um Analista de Dados: desde a ingestão de dados brutos e saneamento de inconsistências reais até a manipulação estratégica, visualização orientada a insights e Análise Exploratória de Dados (EDA) aplicada a negócios.

---

## 🗺️ Visão Geral dos Exercícios

| # | Módulo / Notebook | Domínio | Principais Habilidades |
| :-: | :--- | :--- | :--- |
| **01** | Carregamento de Dados | 🏥 Saúde | Ingestão multiformato (`CSV`, `Excel`, `JSON`), inspeção de DataFrames |
| **02** | Limpeza de Dados | 🏥 Saúde | Tratamento de nulos, duplicatas, padronização de datas/textos e *outliers* |
| **03** | Manipulação de Dados | 🏥 Saúde | Filtros, agregações (`groupby`), cruzamento de tabelas e métricas de negócio |
| **04** | Visualização de Dados | 🏥 Saúde | Storytelling com dados (`Pergunta -> Dados -> Visualização -> Resultado -> Insight`) |
| **05** | Análise Exploratória (EDA) | ⚽ Varejo Esportivo | Diagnóstico estatístico, distribuições e comportamento de vendas por jogos |
| **06** | Avaliação de Fim de Unidade | 🛒 Varejo | Desafio prático de ponta a ponta: limpeza de anomalias, gráficos e conclusões |

---

## 📂 Detalhamento dos Projetos

### 🏥 Ciclo 1: Análise de Atendimentos Hospitalares (Exercícios 01 a 04)

> Série progressiva construída sobre uma base de **100 atendimentos hospitalares**, evoluindo do dado bruto até a geração de recomendações gerenciais.

#### 🔹 01. Carregamento de Dados com Python e Pandas
* **Desafio:** Receber os mesmos 100 atendimentos hospitalares em diferentes formatos de arquivo e consolidá-los em DataFrames.
* **Práticas:** Leitura de arquivos (`read_csv`, `read_excel`, `read_json`), verificação de tipos de dados (`dtypes`), dimensões (`shape`) e visualização inicial (`head`, `info`).

#### 🔹 02. Limpeza de Dados com Python e Pandas
* **Desafio:** Sanear uma base real repleta de problemas: registros duplicados, textos inconsistentes, datas em formatos misturados, valores impossíveis, dados ausentes e *outliers*.
* **Entrega:** Criação das bases limpas e confiáveis `pac` (pacientes) e `atend` (atendimentos), prontas para análise.

#### 🔹 03. Manipulação de Dados
* **Desafio:** Transformar dados limpos em respostas para perguntas operacionais e financeiras do hospital:
  * *Quanto o hospital gasta por cidade?*
  * *Qual tipo de atendimento é mais caro em cada departamento?*
  * *Qual perfil de paciente enfrenta maior tempo de espera?*
* **Práticas:** Agrupamentos, ordenações, cálculos estatísticos e criação de colunas derivadas.

#### 🔹 04. Visualização de Dados
* **Desafio:** Traduzir resumos numéricos em comunicação visual clara utilizando **Pandas** (preparação) e **Matplotlib / Seaborn** (plotagem).
* **Metodologia aplicada em cada gráfico:**
  ```text
  Pergunta -> Dados -> Visualização -> Resultado -> Insight
  ```
* **Foco:** Diferenciar a leitura descritiva do gráfico (*Resultado*) da interpretação estratégica responsável (*Insight*), sem extrapolar o que os dados comprovam.

---

### ⚽ Ciclo 2: Análise Exploratória de Dados — EDA (Exercícios 05 e 06)

#### 🔹 05. Análise Exploratória de Dados — Loja Oficial do Aurora Futebol Clube
* **Contexto:** Atuação como analista de dados da loja oficial de um clube mineiro centenário (fundado em 1925), avaliando vendas de camisas oficiais, ingressos e acessórios ao longo do campeonato.
* **Objetivo:** Compreender a estrutura, confiabilidade e distribuição dos dados antes de tirar conclusões, investigando como o calendário de jogos impacta o desempenho comercial.

#### 🔹 06. Avaliação de Fim de Unidade: Análise Exploratória de Dados (EDA)
* **Contexto:** Desafio prático guiado para consolidar os conhecimentos da unidade em uma base de vendas.
* **Entregas:** Identificação e limpeza de anomalias, construção de visualizações exploratórias e documentação analítica das descobertas.

---

## 🛠️ Tecnologias e Ferramentas

* **Linguagem:** Python 3
* **Manipulação e Análise:** Pandas, NumPy
* **Visualização de Dados:** Matplotlib, Seaborn
* **Ambiente de Desenvolvimento:** Jupyter Notebook / Google Colab

---

## 🚀 Como Executar os Projetos

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/teixeirackayky29/analise-de-dados-com-python.git](https://github.com/teixeirackayky29/analise-de-dados-com-python.git)
   ```

2. **Acesse a pasta do projeto:**
   ```bash
   cd analise-de-dados-com-python
   ```

3. **Instale as dependências necessárias:**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

4. **Inicie o Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```

---

## 👤 Autor

**Kayky Candido Teixeira**  
*Analista de Dados em formação | Generation Brasil*

[![GitHub](https://img.shields.io/badge/GitHub-teixeirackayky29-181717?style=flat-square&logo=github)](https://github.com/teixeirackayky29)
