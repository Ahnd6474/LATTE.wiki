## Library Usage Example

You can interact with the model programmatically using the `vae_module` package.
The snippet below demonstrates how to load the pretrained checkpoint and encode a sequence:

```python
from vae_module import Tokenizer, Config, load_vae, encode

cfg = Config(model_path="models/vae_epoch380.pt")
tokenizer = Tokenizer.from_esm()
model = load_vae(cfg, vocab_size=len(tokenizer.vocab),
                 pad_idx=tokenizer.pad_idx, bos_idx=tokenizer.bos_idx)

z = encode(model, "MKTFFVLLL", tokenizer, cfg.max_len)
```

The resulting tensor `z` contains the latent representation of the sequence.

For a more complete demonstration, see `usage_example.py` which
shows encoding and decoding sequences from the command line.

You can also encode sequences longer than 512 characters using `encode_long`,
which returns a stack of latent vectors for overlapping windows. When dealing
with multiple long sequences, call `encode_long_batch` to obtain a list of
latent tensor stacks:

```python
long_sequences = ["MKTFFVLLL" * 100, "ACDEFGHIKLMNPQRSTVWY" * 50]
embeddings = encode_long_batch(model, long_sequences, tokenizer, cfg.max_len,
                               overlap=256)

## Example Scripts

Several convenience scripts are included in the repository:

- `usage_example.py` – quick demo that loads the pretrained model and encodes a
  short sequence.
- `amino_acid_pca.py` – performs PCA on latent vectors from CSV files inside the
  `amino acids` directory and visualizes the result.
- `amino_acid_knn.py` – trains a KNN classifier on the same data and reports the
  test accuracy.
- `train_baseline.py` – command-line tool for training a plain VAE on a FASTA
  file. Use this script if you prefer not to run the Jupyter notebooks.
- `tm_gp_prediction.py` – predicts protein melting temperatures using VAE
  embeddings with a Gaussian Process regressor. Sequences exceeding the maximum
  length or containing invalid characters are skipped.
- `encode_long_batch_example.py` – demonstrates encoding several long sequences at once.

- `encode_batch_training_example.py` – trains a small MLP on embeddings obtained
  with `encode_batch`. The helper function `encode_sequences` now truncates
  sequences longer than ``cfg.max_len`` by default.
- `encode_long_batch_training_example.py` – trains the same MLP on long
  sequences by first encoding them with `encode_long_batch`.



Run any of these with Python to try them out, for example:

```bash
python usage_example.py
```
