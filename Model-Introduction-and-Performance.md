## Model Introduction & Performance

<p>This page provides a detailed look at the architecture, methodology, and performance of ESMS VAE.</p>

***
## Structure of model
<p align="center">
<img src= "https://raw.githubusercontent.com/Ahnd6474/ESMS-VAE/refs/heads/main/img/struct.png">
</p>
### The Challenge with Protein VAEs
<p>
Traditional Variational Autoencoders (VAEs) applied to protein engineering often face significant challenges. Sequence-based models, in particular, show definitive limits on their ability to generalize to unseen proteins, accurately reconstruct sequences, and capture meaningful biological information within their latent space. While early models used Multiple Sequence Alignments (MSAs) to provide richer input , single-sequence VAEs that followed often had only moderate reconstruction rates.
</p>

***

### The ESMS VAE Solution: A Structure-Informed Approach
<p>
To overcome these limitations, we developed <strong>ESMS VAE</strong>, a novel VAE that is explicitly trained to understand protein structure through a custom loss function. Unlike other models that may learn structure implicitly from powerful embeddings , ESMS VAE is directly optimized to capture structural similarity between the original and reconstructed proteins. It achieves this using only a single protein sequence as input, without the need for MSA alignment.
</p>

***

### Model Architecture
<p>
ESMS VAE is a comparably lightweight transformer model with 5.5 million parameters, composed of 4-layer transformer encoders and decoders.
</p>
<p><strong>Key Hyperparameters</strong>:</p>
<ul>
    <li><strong>Vocab Size</strong>: 33</li>
    <li><strong>Model Dimension (d_model)</strong>: 256</li>
    <li><strong>Latent Dimension</strong>: 256</li>
    <li><strong>Attention Heads (n_heads)</strong>: 4</li>
    <li><strong>Feed Forward Dimension</strong>: 512</li>
    <li><strong>Dropout</strong>: 0.3</li>
</ul>

***

### The Custom Loss Function: Learning Structure
<p>
The core innovation of ESMS VAE is its composite loss function, which forces the model to learn a structurally meaningful latent space.
</p>
<p>The function is defined as:</p>

$$L=\lambda(L_{MSE}+L_{COS})+\alpha\cdot L_{CE}+\beta\cdot L_{KL}$$

<ul>
    <li>$L_{CE}$ (Cross-Entropy) and $L_{KL}$ (KL Divergence) are standard VAE loss terms for reconstruction and regularization.</li>
    <li>The <strong>Structural Loss</strong> ($L_{MSE} + L_{COS}$) is what makes this model unique. It is calculated from the ESMS embeddings of the original and reconstructed sequences.
        <ul>
            <li><strong>Why ESMS?</strong> ESMS is a small transformer model trained to mimic the embeddings of the much larger ESM-2 model. Its embeddings capture structural information, making it suitable for evaluating the structural impact of amino acid changes.</li>
            <li>This structural loss penalizes substitutions that are biochemically or structurally unlikely but is more forgiving of substitutions between similar amino acids. This not only helps the model learn structure but also contributes to preventing posterior collapse.</li>
        </ul>
    </li>
</ul>

***

### Performance and Results
<p>
The model was trained on a subsample of the UniRef50 dataset. The final model was selected from epoch 380, as it showed a healthy, active KL divergence value of 0.048, avoiding the KL vanishing problem.
</p>

#### Training History
<p align="center">
  <img src="https://github.com/Ahnd6474/ESMS-VAE/blob/main/img/image%20(2).png?raw=true" alt="Training and Validation Loss Curves" width="90%">
</p>

#### Latent Space Distributions
<p align="center">
  <img src="https://github.com/Ahnd6474/ESMS-VAE/blob/main/img/__results___31_0.png?raw=true" alt="mu distribution" width="48%">
  <img src="https://github.com/Ahnd6474/ESMS-VAE/blob/main/img/__results___31_1.png?raw=true" alt="sigma distribution" width="48%">
  <br>
</p>

#### Reconstruction and Generalization
<ul>
    <li>ESMS VAE achieved a <strong>97.17% reconstruction rate</strong> on a held-out test set, demonstrating that it generalizes well to different types of proteins.</li>
    <li>The model exhibits strong denoising capabilities. When noise was added to the latent space vectors, the reconstruction accuracy increased, reaching <strong>98.34%</strong> at a noise level of 1.0.</li>
    <li>When tested by masking parts of sequences with 'X', the model correctly inferred the missing residues, achieving an ESMS cosine similarity of <strong>0.9592</strong> between the original and reconstructed sequences, signifying that the structure was well-preserved.</li>
</ul>

#### Downstream Task Performance: Fluorescent Proteins (FPs)
<p>
The true power of the learned latent space was evaluated on a series of tasks involving fluorescent proteins (FPs). The VAE's latent space was used as a fixed embedding for classic Gaussian Process (GP) models.
</p>
<ul>
    <li><strong>Classification</strong>: A Gaussian Process Classifier achieved a <strong>0.987 5-fold cross-validation accuracy</strong> in distinguishing FPs from non-FPs. Visualizations of the latent space show a clear separation between the two classes.</li>
    <li><strong>Regression</strong>: A Gaussian Process Regressor predicted excitation and emission wavelengths with remarkable accuracy:
        <ul>
            <li><strong>Excitation Wavelength RMSE</strong>: 2.7 nm </li>
            <li><strong>Emission Wavelength RMSE</strong>: 3.8 nm </li>
        </ul>
        <p align="center">
          <img src="https://github.com/Ahnd6474/ESMS-VAE/blob/main/img/__results___9_0%20(1).png?raw=true" alt="fluorescence classification" width="32%">
          <img src="https://github.com/Ahnd6474/ESMS-VAE/blob/main/img/__results___9_1%20(1).png?raw=true" alt="emission length prediction" width="32%">
          <img src="https://github.com/Ahnd6474/ESMS-VAE/blob/main/img/__results___9_2%20(1).png?raw=true" alt="absorption length prediction" width="32%">
        </p>
    </li>
    <li><strong>Generation of Novel Functional Proteins</strong>:
        <ul>
            <li>FP sequences were projected into the latent space and grouped into three clusters using K-means.</li>
            <li>Consensus vectors for each cluster were calculated and then decoded to generate new sequences.</li>
            <li>Sequences generated from Cluster 1 had a <strong>100% success rate</strong> of being classified as functional FPs.</li>
            <li>Crucially, 3D structure predictions of these generated sequences revealed that Cluster 1 proteins formed the iconic <strong>beta-barrel structure</strong> characteristic of GFP, confirming that the latent space successfully captured complex structural features.</li>
        </ul>
        <p align="center">
          <strong>Cluster 0</strong><br>
          <img src="https://github.com/Ahnd6474/ESMS-VAE/blob/main/img/download%20(1).png?raw=true" alt="Cluster 0 3D structure" width="40%">
        </p>
        <p align="center">
          <strong>Cluster 1 (Beta-barrel)</strong><br>
          <img src="https://github.com/Ahnd6474/ESMS-VAE/blob/main/img/download%20(2).png?raw=true" alt="Cluster 1 3D structure" width="40%">
        </p>
        <p align="center">
          <strong>Cluster 2</strong><br>
          <img src="https://github.com/Ahnd6474/ESMS-VAE/blob/main/img/download%20(3).png?raw=true" alt="Cluster 2 3D structure" width="40%">
        </p>
        <hr>
        <p><strong>Examples of Generated Protein Structures</strong></p>
        <p align="center">
            <img src="https://github.com/Ahnd6474/ESMS-VAE/blob/main/img/image1.png?raw=true" alt="Selected Protein 1" width="32%">
            <img src="https://github.com/Ahnd6474/ESMS-VAE/blob/main/img/image2%20(1).png?raw=true" alt="Selected Protein 2" width="32%">
            <img src="https://github.com/Ahnd6474/ESMS-VAE/blob/main/img/image9%20(1).png?raw=true" alt="Selected Protein 3" width="32%">
        </p>
    </li>
</ul>

#### DMS test
ESMS VAE achieved state-of-the-art performance on the DMS benchmark for predicting protein mutational effects. Under supervised conditions on 162 datasets with sequence lengths ≤512, it attained a Spearman ρ of 0.7779, surpassing the previous SOTA of 0.6982 by 11.4%.
<br>
<img src="https://github.com/Ahnd6474/ESMS-VAE/blob/main/img/DMS_rho.png?raw=true" alt="dms" width="50%">
<img src="https://github.com/Ahnd6474/ESMS-VAE/blob/main/img/DMS.png?raw=true" alt="dms" width="100%">

