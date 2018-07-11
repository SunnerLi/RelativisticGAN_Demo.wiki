# RelativisticGAN Demo

Abstraction
---
This repository simply demonstrates to generate the MNIST digit data with relativistic idea. Most important, we provides the compatible version of loss script. You can just substitute with the relativistic version. However, the relativistic loss will work until you revise the optimization part in your own code.     

Requirement
---
1. OpenCV
2. Torchvision
3. [Torchvision_sunner](https://github.com/SunnerLi/Torchvision_sunner)

Usage
---
We provides traditional GAN `SGAN`, GAN with relativistic idea `RGAN`, average version of RGAN `RaGAN` and relativistic version of LSGAN `RaLSGAN`. You can just type the command:
```
$ python3 train.py
```