# INFTT-demo


A small re-implementation of the synthetic experiment from:

L. Chen, J. Liu, A. L. F. de Almeida, C. Zhu, Y. Liu, "Implicit neural functional tensor train for multivariate function approximation", *Signal Processing* 249 (2026) 110759.

## What I did
- Implemented INFTT for two input variables: two small SIREN networks (cores), one per input, whose outputs are multiplied in a tensor-train chain.
- Reproduced the paper's synthetic experiment (Section 4.1, Fig. 2): recovering a smooth function from 1,000 noisy, scattered points.


## What I observed
With the standard SIREN setting (w0 = 30), the model fitted the noise: the training loss went far below the noise variance, and the error was larger than the noise itself. Lowering w0 to 2 gave a smooth reconstruction with about 10× lower error (RMSE 0.066 vs 0.663), consistent with the paper's analysis that w0 controls smoothness.

## How to run
Open `INFTT_demo.ipynb` in Google Colab and select **Runtime → Run all**. It runs on CPU in a few minutes.

## Note
This is a minimal re-implementation based on the paper's description, not the authors' official code. The exact function used in the paper is not given, so I chose my own parameters.
