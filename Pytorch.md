# Exploring Pytorch
The modules used in the project are Pytorch main, and torchvision. Pytorch main provides all the necessary instruments to construct and operate a neural network, while the torchvision module provides all necessary instruments to operate a neural network on vision related tasks.<br>
<br>
The exploration project main focus is on the Pytorch main module specifically. 
***
The architecture of the model implemented in this project was taken from the paper by the name [[2201.03545] A ConvNet for the 2020s](https://arxiv.org/abs/2201.03545). While the architecture is outdated, it is fairly simple implementation-wise. See `model.py` for more details<br>
<br>
Making artificial neural network is a 3 step process:
1. Set up data pipe line (training and testing).
2. Construct, and initialize neural network of choice.
3. Train the neural on provided network.
## Data pipe line
* Dataset. <br><br>
Data is hidden behind [torch.utils.data.Dataset](https://pytorch.org/docs/stable/data.html#torch.utils.data.Dataset) abstract class, which behaves like a list `__len__` and `__getitem__` are implemented. Therefore, as long as you have something that behaves like a list and gives data, you should be fine to use it in DataLoader (though the Dataset class is the preferred way).<br><br>
* DataLoader.<br><br>
Pytorch library provides a very convenient way to sample the data into batches. [torch.utils.data.DataLoader](https://pytorch.org/docs/stable/data.html#torch.utils.data.DataLoader) class it is. It has all kinds of parameters, and ways to extend the sampling process. See the Pytorch docs <br>
***