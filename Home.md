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
2. "Hello World"
3. Bringing your own data
4. Digging deeper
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
## Bringing your own data
***
## Digging deeper
***
