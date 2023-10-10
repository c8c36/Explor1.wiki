# Exploring Pytorch
The modules used in the project are Pytorch main (torch), and torchvision. Pytorch main provides all the necessary instruments to construct and operate an artificial neural network, while the torchvision module provides all necessary instruments to operate an artificial neural network on vision related tasks.<br>
<br>
The exploration project main focus is on the Pytorch main module specifically. 
***
The architecture of the model implemented in this project was taken from the paper by the name [[2201.03545] A ConvNet for the 2020s](https://arxiv.org/abs/2201.03545). While the architecture is outdated, it is fairly simple implementation-wise. See `model.py` for more details on how it is done<br>
<br>
Making artificial neural network is a 3 step process:
1. Set up data pipe line (training and testing).
2. Construct, and initialize neural network of choice.
3. Train artificial neural network on provided data.
## Data pipe line
* Dataset. <br><br>
Data is hidden behind [torch.utils.data.Dataset](https://pytorch.org/docs/stable/data.html#torch.utils.data.Dataset) abstract class, which behaves like a list `__len__` and `__getitem__` protocols are implemented. Actually, as long as you have something that behaves like a list and gives data, you should be fine to use it in DataLoader (though the Dataset class is the preferred way).<br><br>
* DataLoader.<br><br>
Pytorch library provides a very convenient way to sample the data into batches. [torch.utils.data.DataLoader](https://pytorch.org/docs/stable/data.html#torch.utils.data.DataLoader) class it is. It has all kinds of parameters, and ways to extend the sampling process. See the Pytorch docs <br>
See `utils.py` the FolderDataset class for an example of a custom dataset.
***
## Constructing a neural network
Constructing a neural network is an intricate process, where the smallest error/bug breaks the whole neural network. Unlike ordinary computer programs, an artificial neural network is actually a sequence of mathematical operations, so error/bug can be very well hidden. <br>
The Pytorch library provides all the necessary tools to construct a neural network with the [torch.nn](https://pytorch.org/docs/stable/nn.html) module, and debug the artificial neural network. 
<br><br>See [docs](https://pytorch.org/tutorials/beginner/basics/buildmodel_tutorial.html) for more elaborate exploration, and `model.py` for specific examples. <br>
***
## Training a neural network
* Training. <br>
Training an artificial neural network is in it is base an optimization task, where the parameters (weights) of the neural network are optimized based on the loss function that measures just by how much the neural network is far from the truth. The value from loss function is "backpropagated" using mathematical differentiation, which measures how much each weight contributed to the wrongness of the output, afterwards the gradient descent is applied to move all weights closer to the truth.<br>
Pytorch provides very powerful dynamic [differentiation engine](https://pytorch.org/docs/stable/autograd.html) ([guide](https://pytorch.org/tutorials/beginner/basics/autogradqs_tutorial.html)), [optimization algorithms](https://pytorch.org/docs/stable/optim.html#algorithms), and [loss functions](https://pytorch.org/docs/stable/nn.html#loss-functions).
* Testing. <br>
Testing an artificial neural network only requires a separate patch of data that the model has not seen yet, so it can be tested for robustness. Testing only needs the loss function.<br><br>
***
There is so much more to say, but I want to keep this from turning into an essay.