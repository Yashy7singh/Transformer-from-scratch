# Transformer-from-scratch

# 🔧 Transformer from Scratch

A clean and minimal implementation of the Transformer architecture from scratch using Python and PyTorch/Numpy (depending on your stack). This project demonstrates a deep understanding of attention mechanisms, positional encoding, and the full Transformer block without relying on high-level libraries like Hugging Face or PyTorch's `nn.Transformer`.

## 📌 Features

- Full implementation of the Transformer architecture
- Self-Attention and Multi-Head Attention from scratch
- Positional Encoding
- Layer Normalization
- Encoder & Decoder structure
- Masking (padding + look-ahead)
- Training loop for sequence-to-sequence tasks
- (Optional) Custom tokenizer
- (Optional) Trained on translation / text generation dataset

## 🧠 Architecture

```bash
Input Embedding --> Positional Encoding --> 
[N x Encoder Block]
    --> Multi-head Attention
    --> Add & Norm
    --> Feed Forward
    --> Add & Norm
|
|
Decoder Input Embedding --> Positional Encoding --> 
[N x Decoder Block]
    --> Masked Multi-head Attention
    --> Add & Norm
    --> Encoder-Decoder Attention
    --> Add & Norm
    --> Feed Forward
    --> Add & Norm
|
|
Linear + Softmax --> Output
