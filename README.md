# Self-Attention Mechanism Using NumPy

## Overview

This project explains how the **Self-Attention Mechanism** works using **Python** and **NumPy**. Self-attention is an important part of Transformer models. It helps each input focus on the most important information from other inputs to produce a better output.

---

## Objective

- Understand the basic idea of the Self-Attention mechanism.
- Learn how Query (Q), Key (K), and Value (V) matrices are created.
- Calculate attention scores and attention weights using the Softmax function.
- Generate the final attention output.

---

## Technologies Used

- Python 3
- NumPy

---

## Steps

1. Create random weight matrices for Query, Key, and Value.
2. Generate the Q, K, and V matrices from the input embeddings.
3. Calculate the attention scores using the Query and Key matrices.
4. Scale the attention scores to keep the values balanced.
5. Apply the Softmax function to convert the scores into attention weights.
6. Multiply the attention weights with the Value matrix to get the final attention output.

---

## Formula

```text
Attention(Q, K, V) = Softmax((QKᵀ) / √dₖ) V
```

---

## Output

The screenshot below shows the complete execution of the Self-Attention Mechanism, including the generated Query (Q), Key (K), Value (V) matrices, attention scores, attention weights, and the final attention output.

**Program Output:**

![Program Output](screenshots/output.png)

---

## Learning Outcome

After completing this project, you will:

- Understand how the Self-Attention mechanism works.
- Know the purpose of Query, Key, and Value matrices.
- Learn why scaling is used before applying Softmax.
- Understand how Softmax creates attention weights.
- Learn how the final contextual output is generated.# Self-Attention Mechanism Using NumPy

## Overview

This project explains how the **Self-Attention Mechanism** works using **Python** and **NumPy**. Self-attention is an important part of Transformer models. It helps each input focus on the most important information from other inputs to produce a better output.

---

## Objective

- Understand the basic idea of the Self-Attention mechanism.
- Learn how Query (Q), Key (K), and Value (V) matrices are created.
- Calculate attention scores and attention weights using the Softmax function.
- Generate the final attention output.

---

## Technologies Used

- Python 3
- NumPy

---

## Steps

1. Create random weight matrices for Query, Key, and Value.
2. Generate the Q, K, and V matrices from the input embeddings.
3. Calculate the attention scores using the Query and Key matrices.
4. Scale the attention scores to keep the values balanced.
5. Apply the Softmax function to convert the scores into attention weights.
6. Multiply the attention weights with the Value matrix to get the final attention output.

---

## Formula

```text
Attention(Q, K, V) = Softmax((QKᵀ) / √dₖ) V
```

---

## Output

The screenshot below shows the complete execution of the Self-Attention Mechanism, including the generated Query (Q), Key (K), Value (V) matrices, attention scores, attention weights, and the final attention output.

<img width="704" height="580" alt="WhatsApp Image 2026-07-09 at 1 57 23 PM" src="https://github.com/user-attachments/assets/afe8b44d-2370-46b9-826c-8bf9b690544b" />
<img width="802" height="576" alt="WhatsApp Image 2026-07-09 at 1 58 01 PM" src="https://github.com/user-attachments/assets/6b2d9fe2-9112-4711-83d5-44471a084b3a" />



## Learning Outcome

After completing this project, you will:

- Understand how the Self-Attention mechanism works.
- Know the purpose of Query, Key, and Value matrices.
- Learn why scaling is used before applying Softmax.
- Understand how Softmax creates attention weights.
- Learn how the final contextual output is generated.
