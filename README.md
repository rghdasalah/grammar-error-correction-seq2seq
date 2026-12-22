# Grammar Error Correction on C4

Compares three text models for correcting English grammar, trained on one million sentence pairs from the C4 200M dataset:

1. Bag-of-Words replacement baseline
2. LSTM encoder-decoder
3. LSTM encoder-decoder with attention

After three epochs the training loss was 1.57 without attention and 0.52 with attention. The notebook also has the decoding and evaluation code (exact match, GLEU) and sample outputs. Email addresses that appeared in the web text samples were removed.

Data and trained weights are not included. The notebook downloads the dataset through `kagglehub`.

Requirements: `tensorflow numpy pandas nltk kagglehub tqdm`
