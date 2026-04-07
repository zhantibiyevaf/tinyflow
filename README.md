# tinyflow

The goal of this repository is to build a small deep learning library from scratch to better understand how neural networks work behind the scenes.

## Files

- `tensor.py` defines what a tensor is in this project, so all the other files use the same type of input.
- `layers.py` has the main parts of the network, like layers and activation functions, so the model can do calculations and learn.
- `loss.py` tells the model how wrong its predictions are.
- `nn.py` connects the layers together to make one full neural network.
- `optim.py` updates the model prameters using the gradients so the model can get better.
- `data.py` splits the data into batches so the model can train a little at a time.
- `train.py` uns the training process by putting the model, loss, optimizer, and data together.
- `fizzbuzz.py` is an example that trains the network on the FizzBuzz problem to show that the library works.