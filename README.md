# 🧮 Calculadora de Rescisão CLT (Python & Pandas)

Este projeto automatiza o cálculo de verbas rescisórias trabalhistas, transformando regras da CLT em lógica de programação eficiente para análise de dados.

## 🛠️ Tecnologias e Conceitos
- **Pandas**: Manipulação de `datetime` para contagem de tempo de serviço e estruturação de DataFrames.
- **NumPy**: Uso de `np.where` e `np.select` para processamento de tabelas progressivas (INSS) e condicionais de verbas.
- **Regras de Negócio**: Cálculo de 13º (regra dos 15 dias), Férias + 1/3, Aviso Prévio Indenizado (Lei 12.506/11) e Multa de 40% do FGTS.

## 📋 Funcionalidades
- **Entrada Dinâmica**: Coleta dados de admissão, demissão e salário via console.
- **Deduções Automáticas**: Cálculo progressivo de INSS sobre saldo de salário e 13º.
- **Relatório Detalhado**: Emissão de um holerite formatado com colunas de Referência (REF), Proventos e Descontos.

## 🚀 Como usar
1. Instale as dependências: `pip install pandas numpy`
2. Execute o script: `python calculadora_rescisao.py`

---

### 📊 Demonstração do Resultado
Abaixo, o print da execução do sistema gerando o holerite detalhado:

![Resultado da Calculadora](resultado.png)

---
**Projeto desenvolvido para portfólio de Análise de Dados.**
