# Welcome to the Explor1 Wiki!
This is my first exploration project.<br>
Quick summary: this project is a neural network with simple classificator with additional simple file interface to bring your own data!<br>
Quick terminology:<br>
* inference mode - running the model on meaningful data
* training data - the data that model will be trained on, and it from what the model is going to learn patterns.
* test data - the data that model will be tested on. IT DOES NOT LEARN FROM IT.
***
## **Contents**:
1. File Structure
2. "Hello World"
3. Bringing your own data
4. Digging Deeper
## File structure
MAIN FILES:
* config.ini - config file. Self explanatory.
* main.py - runs the model in inference mode on inference data provided from path specified in config.ini.
* create_csv.py - runs the script to create special csv files, which ARE REQUIRED for train_model.py.
* train_model.py - runs the script to train a fresh model using parameters specified in config.ini. *Dont forget to save the model in the end*.
* utils.py - utilities file.
* model.py - blueprint of the model. <br>
Temp files:
* train_data.csv - contains ordered pathing to the training images as well as their labels.
* test_data.csv - contains ordered pathing to the test images as well as their labels.

Folders structure:
* training data folder must contain sub-folders for each class, and each sub-folder must contain pictures specific for that class.<br>
Don't forget to specify the pathing to it in config.ini, copy over the path to the folder to the training_data_path field.
* test data folder must contain sub-folders for each class, and each sub-folder must contain pictures specific for that class.<br>
Don't forget to specify the pathing to it in config.ini, copy over the path to the folder to the test_data_path field.
* inference folder should contain pictures to actually use outside of training and testing. No division into multiple folders required<br>
Don't forget to specify the pathing to it in config.ini, copy over the path to the folder to the inference_data_path field.
***
## "Hello World"
Run `python main.py` after downloading and dropping in the weights file from readme.md<br>
This will run the model on provided demo_inference data using the pretrained weights.<br>
Output will show up in the output folder, where there will be pictured labelled and numbered.<br>
***
## Bringing your own data
To bring your own data you must follow the strict rules outlined in the folders structure section above.<br>
After making sure that everything is structured properly, you need to look into the config.ini file. <br>
You have to verify:
1. **custom_dataset = 1** is present.
2. the training_data_path indeed leads to the training data folder.
3. the test_data_path indeed leafs to the test data folder.
4. the model_save_path is set. You do not want to lose the model in the end.
5. batch_size is set to appropriate number, implies that you have enough data.
6. img_height and img_width are set to desired values.
7. n_classes has been set to match the number of classes in your data.
***
## Digging Deeper
Did you know that this exploration project is actually about Pytorch?<br>
Pytorch is a powerful deep learning library that provides one with necessary mathematical operations to create and manipulate the artificial neural networks, a lot of basic artificial neural network layers, automatic differentiation engine, and all of this with Pythonic syntax.<br>
The Pytorch library itself is actually just C++ under the trunk... I am afraid I can not say much more without going into a ton of details.
- See Exploring Pytorch for more details.<br>
***