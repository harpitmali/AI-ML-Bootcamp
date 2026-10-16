# Day 49 — Transformer Architecture and Multi-Head Attention

## 1. Transformer Architecture

A Transformer is an architecture built from repeated blocks containing attention and feed-forward components, along with mechanisms such as residual connections and normalization.

A simplified encoder-style block:

Input  
→ Multi-Head Self-Attention  
→ Residual Addition + LayerNorm  
→ Feed-Forward Network  
→ Residual Addition + LayerNorm  
→ Output

The exact arrangement varies by architecture.

## 2. Encoder vs Decoder

**Encoder:** Produces contextual representations of an input sequence.

**Decoder:** Produces output sequences. In the original encoder-decoder Transformer, it includes masked self-attention and cross-attention to encoder representations.

**Decoder-only LLM:** Uses stacked decoder-style Transformer blocks for autoregressive language generation.

Causal attention prevents a token position from attending to future positions.

## 3. Multi-Head Attention

Multiple attention heads use separate learned projections to perform attention computations in different representation subspaces.

Each head processes representations derived from the same input sequence. The sentence is not divided into separate groups of words.

For each head:

Q = XW_Q  
K = XW_K  
V = XW_V

Attention(Q, K, V) = softmax(QKᵀ / √d_k)V

The outputs of the heads are concatenated and passed through an output projection.

MultiHead(Q, K, V) = Concat(Head_1, ..., Head_h)W_O

## 4. Important Shapes

For the simplified configuration:

- Sequence length = 3
- d_model = 4
- Number of heads = 2
- Head dimension = 2

Input X: (3, 4)

Q, K, V before splitting: (3, 4)

Q, K, V after splitting and transposing: (2, 3, 2)

Attention scores: (2, 3, 3)

Head outputs: (2, 3, 2)

Concatenated output: (3, 4)

Final output projection: (3, 4)

For standard equal-sized heads:

d_model = num_heads × head_dim

## 5. Feed-Forward Network (FFN)

The FFN transforms each token representation independently across sequence positions.

A simplified FFN:

FFN(x) = W_2 ReLU(W_1x + b_1) + b_2

Typical shape transformation:

d_model → d_ff → d_model

Example:

4 → 8 → 4

The hidden representation expands and then returns to the model width.

## 6. Residual Connections

A residual connection adds the original input to a sublayer's output:

Y = X + F(X)

In code:

Y = X + attention_output

The tensors must have compatible shapes.

Residual connections provide direct paths for information and gradients through deep networks.

Addition is different from concatenation.

## 7. Layer Normalization

LayerNorm normalizes features within each token representation.

For an input with shape (sequence_length, d_model), the features are normalized along the last dimension.

Normalized value:

x_hat = (x - mean) / sqrt(variance + epsilon)

LayerNorm also uses learnable scale and shift parameters, gamma and beta.

## 8. Simplified Transformer Block

Attention sublayer:

A = MultiHeadAttention(X)

H = LayerNorm(X + A)

Feed-forward sublayer:

F = FFN(H)

Y = LayerNorm(H + F)

The output retains the sequence length and d_model width, making it compatible with the next block.

This is the post-LayerNorm arrangement studied in this example. Many modern decoder-only LLMs use pre-LayerNorm variants.

## 9. What I Implemented in NumPy

- Multi-head attention with Q/K/V projections
- Splitting and transposing attention heads
- Scaled dot-product attention
- Softmax attention weights
- Concatenation and output projection
- Feed-forward network with ReLU
- Residual additions
- Layer normalization
- Simplified Transformer-block forward pass

The projection matrices were randomly initialized. These exercises demonstrate forward-pass mechanics, not a trained language model.

## 10. Key Mental Model

Attention: gathers information across token positions.

FFN: transforms each token's representation.

Residual connection: adds the original representation to the sublayer output.

LayerNorm: normalizes features within each token representation.

Multi-head attention: combines several learned attention computations.

Transformer block: puts these components together.

Next learning stage: proper PyTorch fundamentals, then practical model building.