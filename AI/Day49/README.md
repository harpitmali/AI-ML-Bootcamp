# Day 49 — Transformer Architecture

## Overview

This module explores how multi-head attention fits into a Transformer architecture and how the main components of a simplified Transformer block work together.

## Topics Covered

- Transformer architecture
- Encoder, decoder, and decoder-only LLM concepts
- Multi-head self-attention
- Query, Key, and Value projections
- Scaled dot-product attention
- Tensor shapes and head dimensions
- Concatenation and output projection
- Feed-forward networks
- Residual connections
- Layer normalization
- Simplified Transformer-block implementation

## Implementations

The exercises use NumPy to demonstrate attention projections, multiple attention heads, attention weights, feed-forward transformations, residual connections, LayerNorm, and a simplified Transformer-block forward pass.

## Main Attention Formula

Attention(Q, K, V) = softmax(QKᵀ / √d_k)V

## Main Learning Outcome

Understand the components of a Transformer block, reason about their tensor dimensions, and implement a simplified forward pass before progressing to PyTorch.

## Limitations

The NumPy exercises use randomly initialized parameters and are not a trained language model. The simplified block does not include every feature of a production Transformer.

## Environment

Python 3 and NumPy are required for the NumPy exercises.