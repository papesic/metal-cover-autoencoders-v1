# Metal Album Cover Autoencoders (v1)


This project explores if convolutional autoencoders (CAE) and conditional variational autoencoders (CVAE) can learn **stylistic patterns in metal album artwork**.

It is an **exploratory first version (v1)**. The goal was to test if unsupervised and weakly supervised models can capture layout, color, and stylistic cues across metal subgenres. Results are mixed but highlight important lessons in representation learning and conditional generative modeling.

Full details: [`report/Metal_Cover_Autoencoders_v1.pdf`](report/Metal_Cover_Autoencoders_v1.pdf)

---

## Key Features
- Dataset: 5,400 metal album covers (from [Worldwide Music Artists Dataset](https://www.kaggle.com/datasets/harshdprajapati/worldwide-music-artists-dataset-with-image))
- Models:  
  - **CAE** – convolutional autoencoder for unsupervised latent space exploration  
  - **CVAE** – conditional VAE with genre embeddings for weakly supervised generation  
- Evaluation: reconstructions, t-SNE clustering, retrieval, interpolations, genre-conditioned generation

