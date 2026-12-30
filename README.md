# Preditor EEG

**Classificador que compara sinais de EEG de esquizofrenia e transtorno bipolar, e que se abstém quando não tem segurança.**

> Esta é a vitrine de um trabalho acadêmico em equipe. O código e os dados ficam em um repositório privado.

> **Aviso:** ferramenta de estudo. Não é dispositivo médico e não serve para diagnóstico.

![Resultado inconclusivo na Zona Cinzenta, com o mapa 3D dos eletrodos](telas/analise.png)

## O problema
Esquizofrenia e transtorno bipolar podem ter sintomas parecidos, e o tratamento é diferente. O projeto investigou até onde um modelo simples, explicado com Cálculo, separa os dois grupos por EEG.

## Como funciona
1. **Entrada:** três medidas de coerência entre eletrodos (F8-C3 e F3-F8 em Delta, F7-F8 em Theta).
2. **Modelo:** linear, com erro ponderado por classe e pesos limitados por multiplicadores de Lagrange.
3. **Treino:** gradiente descendente implementado do zero em Python.
4. **Decisão:** se o escore fica entre −0,20 e +0,20, o caso cai na **Zona Cinzenta** e o modelo não responde.

```mermaid
flowchart LR
  E[3 coerências do EEG] --> Z[Escore z]
  Z --> D{Escore entre -0,20 e +0,20?}
  D -->|sim| N[Zona Cinzenta: não decide]
  D -->|não| R[Aponta o grupo mais próximo]
```

## Resultados
Conjunto BRMH, com 184 pessoas (117 com esquizofrenia e 67 com transtorno bipolar), em validação cruzada de 5 dobras:

| Medida | Valor |
|---|---|
| ROC-AUC | 0,5899 |
| Acurácia balanceada, decidindo todos os casos | 54,76% |
| Acurácia balanceada, só nos casos decididos | 64,93% |
| Casos em que o modelo decide | 38,04% |

Teste externo com 45 registros da Universidade Estatal de Moscou: decidiu 12, acertou 11 e se absteve em 33.

## Limites
- A separação é modesta: uma AUC de 0,59 está perto do acaso (0,50).
- O teste externo teve só 12 decisões, pouco para generalizar.
- As três medidas foram escolhidas olhando o conjunto inteiro, o que pode deixar a validação otimista.

## Interface
Aplicação web local com mapa 3D dos eletrodos, atlas anatômico, entrada manual ou por CSV e explicação do escore. Os exames enviados não são gravados.

![Entrada manual e atlas anatômico](telas/atlas.png)

## Tecnologias
Python, NumPy, pandas, FastAPI, JavaScript, Three.js, D3 e pytest (111 testes aprovados).

## Equipe e participação
Trabalho da disciplina de Cálculo, Ciência da Computação, UFPB (dezembro de 2026), feito por uma equipe de 5 pessoas.

**Alane Dantas:** código preditivo e testes cegos.

## Dados
[EEG Psychiatric Disorders Dataset](https://www.kaggle.com/datasets/shivamback/eeg-psychiatric-disorders-dataset) (Kaggle). Esta vitrine não contém dados de pacientes; as telas usam valores de exemplo.

## Contato
[LinkedIn](https://www.linkedin.com/in/alane-dantas/) | [GitHub](https://github.com/AlaneDantass)
