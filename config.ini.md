[INFERENCE_MODE]<br>
model_weights_path = - should be set to the same value as model_save_path<br>
inference_data_path = - path to the folder with just images<br>
batch_size = - the size of one batch of inference images<br>
output_folder = - this is the place where picture will be sent to after running main.py<br>
<br>
[PATHS]<br>
custom_dataset = 0 - set this value to 1, and the program will expect that you provide it with training and test data<br>
training_data_path = - fill this path only when you want bring your own data<br>
test_data_path = - fill this path only when you want bring your own data<br>
model_save_path = - the file where the model will be saved to. However, it can be a path-like as well<br>
<br>
[NETWORK_SETTINGS]<br>
network_size = config_t - Available configurations (they get very large). config_t, config_s, config_b, config_l, config_xl<br>
img_channels = 1 - This value depends whether the image is RGB (3), RGBA (4), or grayscale (1)<br>
n_classes = 3 - This value will change automatically when you run the create_csv.py file<br>
learning_rate = 5e-5<br>
batch_size = 128<br>
epochs = 5<br>
print_frequency = 10<br>
img_height = 64<br>
img_width = 64<br>

