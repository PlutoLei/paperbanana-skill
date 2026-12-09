We pretrain an image encoder and a text encoder jointly with a contrastive objective.
A batch of N image-caption pairs is encoded: images pass through a Vision Transformer
(patch embedding, 12 transformer layers) and captions pass through a Text Transformer
(token embedding, 12 transformer layers). Each encoder ends with a linear projection
into a shared 512-dimensional embedding space, followed by L2 normalization.
We compute the N x N cosine-similarity matrix between all image and text embeddings,
scaled by a learnable temperature. A symmetric cross-entropy loss treats the N matching
pairs on the diagonal as positives and all other pairs as negatives. At inference, the
text encoder embeds class prompts ("a photo of a {label}") for zero-shot classification.
