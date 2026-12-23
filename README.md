# GDFNet

Official project page for **GDFNet: Low-light image enhancement via Gaussian-guided intensity routing and independent detail compensation**.

(The code will be released upon acceptance of the article.)

## Project setup

We implemented GDFNet in PyTorch and trained it on a single NVIDIA GeForce RTX 3090 GPU.

To install the core dependencies, run the following commands from the repository root:

```bash
conda create -n gdfnet python=3.9 -y
conda activate gdfnet
python -m pip install -r requirements.txt
```

## Experimental results

[![Visual comparisons on LOL-v1 and LOL-v2-Real with enlarged crops of the highlighted regions](assets/qualitative-results.png)](assets/qualitative-results.png)

The top two examples are from LOL-v1 and the bottom two are from LOL-v2-Real. The red and yellow boxes mark the enlarged regions. The last two columns show the GDFNet output and the ground truth, respectively.

## Acknowledgments

We thank the authors of [Retinexformer](https://github.com/caiyuanhao1998/Retinexformer) and [HVI-CIDNet](https://github.com/Fediory/HVI-CIDNet) for their work.

## Contact

If you have any questions, comments, or bug reports, feel free to email Haojie Jia ([hjjia2001@163.com](mailto:hjjia2001@163.com)).
