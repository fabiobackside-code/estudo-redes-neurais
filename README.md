# Estudo de Redes Neurais — Classificador de Animais

Projeto de estudo prático sobre redes neurais artificiais usando **TensorFlow.js**. O objetivo é entender os fundamentos de como uma rede neural aprende a classificar dados, aplicando o conceito em um problema concreto: **classificar animais por categoria zoológica**.

---

## O que o projeto faz

Treina uma rede neural para classificar animais em 5 categorias:

- **Mamíferos**
- **Répteis**
- **Aves**
- **Anfíbios**
- **Peixes**

A partir de características como termorregulação, habitat, número de patas, capacidade de voo e categoria alimentar, o modelo aprende a distinguir as classes e depois prediz a categoria de animais que nunca viu antes.

---

## Conceitos explorados

### Representação dos dados (Feature Engineering)
As características dos animais são convertidas para vetores numéricos usando **one-hot encoding**:

```
[térmica_endo, térmica_ecto, habitat_terrestre, habitat_aéreo, habitat_aquático,
 patas_0, patas_2, patas_4, voa_sim, voa_não, alimentação_carnívoro, alimentação_herbívoro]
```

Exemplo — Onça: `[1, 0, 1, 0, 0, 0, 0, 1, 0, 1, 1, 0]`

### Arquitetura da rede
- **Camada de entrada:** 12 features
- **Camada oculta:** 80 neurônios com ativação **ReLU** — filtra sinais irrelevantes, deixando passar apenas os padrões positivos
- **Camada de saída:** 5 neurônios com ativação **Softmax** — converte os scores em probabilidades que somam 100%

### Treinamento
- **Otimizador:** Adam (Adaptive Moment Estimation) — ajusta os pesos de forma inteligente aprendendo com o histórico de erros e acertos
- **Loss function:** Categorical Crossentropy — mede o quão errada está a previsão comparada com o label correto (one-hot encoded)
- **Epochs:** 200 passagens pelo dataset com shuffle para evitar viés

---

## Dataset de treino

14 animais com suas características e labels corretos:

| Animal      | Classe     |
|-------------|------------|
| Onça        | Mamífero   |
| Cobra       | Réptil     |
| Águia       | Ave        |
| Tubarão     | Peixe      |
| Sapo        | Anfíbio    |
| Cavalo      | Mamífero   |
| Vaca        | Mamífero   |
| Coelho      | Mamífero   |
| Pomba       | Ave        |
| Tartaruga   | Réptil     |
| Jacaré      | Réptil     |
| Salamandra  | Anfíbio    |
| Axolote     | Anfíbio    |
| Bagre       | Peixe      |

---

## Animais de teste (predição)

Após o treino, o modelo prediz a classe de 5 animais inéditos:

| Animal    | Esperado   |
|-----------|------------|
| Pantera   | Mamífero   |
| Urubu     | Ave        |
| Crocodilo | Réptil     |
| Arraia    | Peixe      |
| Rã        | Anfíbio    |

---

## Estrutura do projeto

```
estudo-redes-neurais/
└── animais/
    ├── index.js        # Código principal: treino, predição e resultados
    └── package.json    # Dependências (TensorFlow.js)
```

---

## Como executar

```bash
cd animais
npm install
npm start
```

O script usa `--watch`, então relança automaticamente ao salvar alterações.

**Saída esperada:**
```
Pantera: mamíferos (99.xx%)
Urubu: aves (99.xx%)
Crocodilo: repteis (99.xx%)
Arraia: peixes (99.xx%)
Rã: anfíbios (99.xx%)
```

---

## Dependências

| Pacote | Versão |
|--------|--------|
| [@tensorflow/tfjs](https://www.tensorflow.org/js) | ^4.22.0 |

---

## Contexto

Este projeto faz parte de um laboratório de estudos de **Pós-Graduação em Inteligência Artificial**, com foco em entender na prática como redes neurais:

- Recebem e processam dados numéricos
- Aprendem padrões através de repetição (epochs)
- Generalizam para dados novos (predição)
