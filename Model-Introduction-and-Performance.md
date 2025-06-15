<div style="font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji'; line-height: 1.6; color: #24292e; background-color: #ffffff;">

    <h2 style="margin-top: 24px; margin-bottom: 16px; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid #eaecef; font-size: 1.75em;">Model Introduction &amp; Performance</h2>
    <p style="margin-top: 0; margin-bottom: 16px;">This page provides a detailed look at the architecture, methodology, and performance of ESMS VAE.</p>

    <hr style="height: 0.25em; padding: 0; margin: 24px 0; background-color: #e1e4e8; border: 0;">

    <h3 style="margin-top: 24px; margin-bottom: 16px; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid #eaecef; font-size: 1.5em;">The Challenge with Protein VAEs</h3>
    <p style="margin-top: 0; margin-bottom: 16px;">
    Traditional Variational Autoencoders (VAEs) applied to protein engineering often face significant challenges. Sequence-based models, in particular, show definitive limits on their ability to generalize to unseen proteins, accurately reconstruct sequences, and capture meaningful biological information within their latent space. While early models used Multiple Sequence Alignments (MSAs) to provide richer input , single-sequence VAEs that followed often had only moderate reconstruction rates.
    </p>

    <hr style="height: 0.25em; padding: 0; margin: 24px 0; background-color: #e1e4e8; border: 0;">

    <h3 style="margin-top: 24px; margin-bottom: 16px; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid #eaecef; font-size: 1.5em;">The ESMS VAE Solution: A Structure-Informed Approach</h3>
    <p style="margin-top: 0; margin-bottom: 16px;">
    To overcome these limitations, we developed <strong style="font-weight: 600;">ESMS VAE</strong>, a novel VAE that is explicitly trained to understand protein structure through a custom loss function. Unlike other models that may learn structure implicitly from powerful embeddings , ESMS VAE is directly optimized to capture structural similarity between the original and reconstructed proteins. It achieves this using only a single protein sequence as input, without the need for MSA alignment.
    </p>

    <hr style="height: 0.25em; padding: 0; margin: 24px 0; background-color: #e1e4e8; border: 0;">

    <h3 style="margin-top: 24px; margin-bottom: 16px; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid #eaecef; font-size: 1.5em;">Model Architecture</h3>
    <p style="margin-top: 0; margin-bottom: 16px;">
    ESMS VAE is a comparably lightweight transformer model with 5.5 million parameters, composed of 4-layer transformer encoders and decoders.
    </p>
    <p style="margin-top: 0; margin-bottom: 16px;"><strong style="font-weight: 600;">Key Hyperparameters</strong>:</p>
    <ul style="margin-top: 0; margin-bottom: 16px; padding-left: 2em;">
        <li style="margin-bottom: 8px;"><strong style="font-weight: 600;">Vocab Size</strong>: 33</li>
        <li style="margin-bottom: 8px;"><strong style="font-weight: 600;">Model Dimension (d_model)</strong>: 256</li>
        <li style="margin-bottom: 8px;"><strong style="font-weight: 600;">Latent Dimension</strong>: 256</li>
        <li style="margin-bottom: 8px;"><strong style="font-weight: 600;">Attention Heads (n_heads)</strong>: 4</li>
        <li style="margin-bottom: 8px;"><strong style="font-weight: 600;">Feed Forward Dimension</strong>: 512</li>
        <li style="margin-bottom: 8px;"><strong style="font-weight: 600;">Dropout</strong>: 0.3</li>
    </ul>

    <hr style="height: 0.25em; padding: 0; margin: 24px 0; background-color: #e1e4e8; border: 0;">

    <h3 style="margin-top: 24px; margin-bottom: 16px; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid #eaecef; font-size: 1.5em;">The Custom Loss Function: Learning Structure</h3>
    <p style="margin-top: 0; margin-bottom: 16px;">
    The core innovation of ESMS VAE is its composite loss function, which forces the model to learn a structurally meaningful latent space.
    </p>
    <p style="margin-top: 0; margin-bottom: 16px;">The function is defined as:</p>
    <p style="text-align: center;">
        <img src="https://latex.codecogs.com/svg.image?\Large&space;L=\lambda(L_{MSE}+L_{COS})+\alpha\cdot L_{CE}+\beta\cdot L_{KL}" alt="Loss Function Formula">
    </p>
    <ul style="margin-top: 0; margin-bottom: 16px; padding-left: 2em;">
        <li style="margin-bottom: 8px;">$L_{CE}$ (Cross-Entropy) and $L_{KL}$ (KL Divergence) are standard VAE loss terms for reconstruction and regularization.</li>
        <li style="margin-bottom: 8px;">The <strong style="font-weight: 600;">Structural Loss</strong> ($L_{MSE} + L_{COS}$) is what makes this model unique. It is calculated from the ESMS embeddings of the original and reconstructed sequences.
            <ul style="padding-left: 2em; margin-top: 8px;">
                <li style="margin-bottom: 8px;"><strong style="font-weight: 600;">Why ESMS?</strong> ESMS is a small transformer model trained to mimic the embeddings of the much larger ESM-2 model. Its embeddings capture structural information, making it suitable for evaluating the structural impact of amino acid changes.</li>
                <li style="margin-bottom: 8px;">This structural loss penalizes substitutions that are biochemically or structurally unlikely but is more forgiving of substitutions between similar amino acids. This not only helps the model learn structure but also contributes to preventing posterior collapse.</li>
            </ul>
        </li>
    </ul>

    <hr style="height: 0.25em; padding: 0; margin: 24px 0; background-color: #e1e4e8; border: 0;">

    <h3 style="margin-top: 24px; margin-bottom: 16px; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid #eaecef; font-size: 1.5em;">Performance and Results</h3>
    <p style="margin-top: 0; margin-bottom: 16px;">
    The model was trained on a subsample of the UniRef50 dataset. The final model was selected from epoch 380, as it showed a healthy, active KL divergence value of 0.048, avoiding the KL vanishing problem. The distributions of the latent space variables, mu ($\mu$) and sigma ($\sigma$), are shown below, indicating a well-formed latent space.
    </p>

    <h4 style="margin-top: 24px; margin-bottom: 16px; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid #eaecef; font-size: 1.25em;">Latent Space Distributions</h4>
    <div style="display: flex; flex-wrap: wrap; justify-content: space-between; margin-top: 16px;">
        <img src="https://github.com/Ahnd6474/ESMS-VAE/blob/main/img/__results___31_0.png?raw=true" alt="mu distribution plot" style="width: 49%; min-width: 300px; height: auto; margin-bottom: 15px; border-radius: 6px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
        <img src="https://github.com/Ahnd6474/ESMS-VAE/blob/main/img/__results___31_1.png?raw=true" alt="sigma distribution plot" style="width: 49%; min-width: 300px; height: auto; margin-bottom: 15px; border-radius: 6px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
        <img src="https://github.com/Ahnd6474/ESMS-VAE/blob/main/img/__results___8_0.png?raw=true" alt="second mu distribution plot" style="width: 49%; min-width: 300px; height: auto; margin-bottom: 15px; border-radius: 6px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
        <img src="https://github.com/Ahnd6474/ESMS-VAE/blob/main/img/__results___8_1.png?raw=true" alt="second sigma distribution plot" style="width: 49%; min-width: 300px; height: auto; margin-bottom: 15px; border-radius: 6px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);">
    </div>

    <h4 style="margin-top: 24px; margin-bottom: 16px; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid #eaecef; font-size: 1.25em;">Reconstruction and Generalization</h4>
    <ul style="margin-top: 0; margin-bottom: 16px; padding-left: 2em;">
        <li style="margin-bottom: 8px;">ESMS VAE achieved a <strong style="font-weight: 600;">97.17% reconstruction rate</strong> on a held-out test set, demonstrating that it generalizes well to different types of proteins.</li>
        <li style="margin-bottom: 8px;">The model exhibits strong denoising capabilities. When noise was added to the latent space vectors, the reconstruction accuracy increased, reaching <strong style="font-weight: 600;">98.34%</strong> at a noise level of 1.0.</li>
        <li style="margin-bottom: 8px;">When tested by masking parts of sequences with 'X', the model correctly inferred the missing residues, achieving an ESMS cosine similarity of <strong style="font-weight: 600;">0.9592</strong> between the original and reconstructed sequences, signifying that the structure was well-preserved.</li>
    </ul>

    <h4 style="margin-top: 24px; margin-bottom: 16px; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid #eaecef; font-size: 1.25em;">Downstream Task Performance: Fluorescent Proteins (FPs)</h4>
    <p style="margin-top: 0; margin-bottom: 16px;">
    The true power of the learned latent space was evaluated on a series of tasks involving fluorescent proteins (FPs). The VAE's latent space was used as a fixed embedding for classic Gaussian Process (GP) models.
    </p>
    <ul style="margin-top: 0; margin-bottom: 16px; padding-left: 2em;">
        <li style="margin-bottom: 8px;"><strong style="font-weight: 600;">Classification</strong>: A Gaussian Process Classifier achieved a <strong style="font-weight: 600;">0.987 5-fold cross-validation accuracy</strong> in distinguishing FPs from non-FPs. Visualizations of the latent space show a clear separation between the two classes.</li>
        <li style="margin-bottom: 8px;"><strong style="font-weight: 600;">Regression</strong>: A Gaussian Process Regressor predicted excitation and emission wavelengths with remarkable accuracy:
            <ul style="padding-left: 2em; margin-top: 8px;">
                <li style="margin-bottom: 8px;"><strong style="font-weight: 600;">Excitation Wavelength RMSE</strong>: 2.7 nm </li>
                <li style="margin-bottom: 8px;"><strong style="font-weight: 600;">Emission Wavelength RMSE</strong>: 3.8 nm </li>
            </ul>
        </li>
        <li style="margin-bottom: 8px;"><strong style="font-weight: 600;">Generation of Novel Functional Proteins</strong>:
            <ul style="padding-left: 2em; margin-top: 8px;">
                <li style="margin-bottom: 8px;">FP sequences were projected into the latent space and grouped into three clusters using K-means.</li>
                <li style="margin-bottom: 8px;">Consensus vectors for each cluster were calculated and then decoded to generate new sequences.</li>
                <li style="margin-bottom: 8px;">Sequences generated from Cluster 1 had a <strong style="font-weight: 600;">100% success rate</strong> of being classified as functional FPs.</li>
                <li style="margin-bottom: 8px;">Crucially, 3D structure predictions of these generated sequences revealed that Cluster 1 proteins formed the iconic <strong style="font-weight: 600;">beta-barrel structure</strong> characteristic of GFP, confirming that the latent space successfully captured complex structural features.</li>
            </ul>
        </li>
    </ul>

</div>