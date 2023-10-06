# Welcome to the Explor1 Wiki!
***
This is my first exploration project.<br>
Quick summary: this project is a neural network with simple classificator with additional simple file interface to bring your own data!<br>
Quick terminology:<br>
* inference mode - running the model on meaningful data
* training data - the data that model will be trained on, and it from what the model is going to learn patterns.
* test data - the data that model will be tested on. IT DOES NOT LEARN FROM IT.
## **Contents**:
1. [File Structure](https://github.com/c8c36/Explor1/wiki/Home/_edit#file-structure)
2. ["Hello World"](https://github.com/c8c36/Explor1/wiki/Home/_edit#hello-world)
3. [Bringing your own data](https://github.com/c8c36/Explor1/wiki/Home/_edit#bringing-your-own-data)
4. [Digging Deeper](https://github.com/c8c36/Explor1/wiki/Home/_edit#digging-deeper)
## File structure
***
MAIN FILES:
* config.ini - config file. Self explanatory.
* main.py - runs the model in inference mode on inference data provided from path specified in config.ini.
* create_csv.py - runs the script to create special csv files, which ARE REQUIRED for train_model.py.
* train_model.py - runs the script to train a fresh model using parameters specified in config.ini. *Dont forget to save the model in the end*.
* utils.py - utilities file.
* model.py - blueprint of the model. 
Temp files:
* train_data.csv - contains ordered pathing to the training images as well as their labels.
* test_data.csv - contains ordered pathing to the test images as well as their labels.

Folders structure:
* training data folder must contain sub-folders for each class, and each sub-folder must contain pictures specific for that class.<br>
Don't forget to specify the pathing to it in config.ini, copy over the path to the folder to the training_data_path field.
* test data folder must contain sub-folders for each class, and each sub-folder must contain pictures specific for that class.<br>
Don't forget to specify the pathing to it in config.ini, copy over the path to the folder to the test_data_path field.
* inference folder should contain pictures to actually use outside of training and testing.<br>
Don't forget to specify the pathing to it in config.ini, copy over the path to the folder to the inference_data_path field.
## "Hello World"
***
Run `python main.py`<br>
This will run the model on provided example_inference data using the pretrained weights.<br>
Output will show up in the inference_output folder, where each picture will be labelled with the class that neural network picked.
## Bringing your own data
***
To bring your own data you must follow the strict rules outlined in the folders structure section above.<br>
After making sure that everything is structured properly, you need to look into the config.ini file. <br>
You have to verify:
1. **custom_dataset = 1** is present.
2. the training_data_path indeed leads to the training data folder.
3. the test_data_path indeed leafs to the test data folder.
4. the model_save_path is set. You dont want to lose the model in the end.
5. Batch_size is set to appropriate number, which means you have enough data.
6. img_height and img_width are set to desired values.
7. n_classes has been set to match the number of classes in your data.
## Digging Deeper
***
Did you know that this exploration project is actually about Pytorch?<br>
Pytorch is a powerful deep learning library that provides one with necessary mathematical operations, a lot of simple neural network layers, automatic differentiation engine, and all of this with Pythonic syntax.<br>
The Pytorch library itself is actually just C++ under the trunk... I am afraid I can not say much more without going into ton of details.
- See model.py, and train_model.py for more details.<br>
