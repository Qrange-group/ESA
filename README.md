# ESA: Excitation-Switchable Attention for convolutional neural networks

![GitHub](https://img.shields.io/github/license/gbup-group/DIANet.svg)
![GitHub](https://img.shields.io/badge/Qrange%20-group-orange)

This repository is the implementation of "ESA: Excitation-Switchable Attention for convolutional neural networks" [[paper]](https://doi.org/10.1016/j.neucom.2023.126706) on CIFAR-100 and CIFAR-10 datasets.


## Introduction

ESA automatically selects and combines excitation modules to compute attention maps.

<p align="center">
  <img src="https://github.com/Qrange-group/ESA/blob/main/images/arch.png" width="600">
</p>

## Requirement
Python and [PyTorch](http://pytorch.org/).
```
pip install -r requirements.txt
```
## Usage
```
python run.py --dataset cifar100 --block-name bottleneck --depth 164 --epochs 164 --schedule 81 122 --gamma 0.1 --wd 1e-4
```

## Citing ESA

```
@article{zhong2023esa,
  title={ESA: Excitation-Switchable Attention for convolutional neural networks},
  author={Zhong, Shanshan and Huang, Zhongzhan and Wen, Wushao and Yang, Zhijing and Qin, Jinghui},
  journal={Neurocomputing},
  volume={557},
  pages={126706},
  year={2023},
  publisher={Elsevier}
}
```

## Acknowledgments
Many thanks to [bearpaw](https://github.com/bearpaw) for his simple and clean [Pytorch framework](https://github.com/bearpaw/pytorch-classification) for image classification task. We followed the training and testing protocols used in this framework.
