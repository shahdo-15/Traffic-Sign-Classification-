# Traffic-Sign-Classification-
Importing Libraries


Imported standard utilities and data libraries (os, numpy, pandas), image processing (PIL), plotting (matplotlib), data splitting and evaluation metrics (sklearn), and deep learning modules (tensorflow, keras).

Mounting Google Drive and Loading Image DataMounted Google Drive to access the training directory (/content/drive/MyDrive/Colab Notebooks/Train).Iterated through all 43 class folders (0 to 42), resized every image to $30 \times 30$ pixels, converted images into NumPy arrays, and collected their corresponding labels.Loaded 30,072 RGB images with shape (30, 30, 3).

Train/Validation Split and Label Encoding

Split the dataset using train_test_split into 80% training (24,057 samples) and 20% validation (6,015 samples).

Converted integer class labels into 43-dimensional one-hot encoded vectors via to_categorical.


CNN Architecture ConstructionBuilt a Sequential model with 242,251 trainable parameters:Two Conv2D layers with 32 filters, $(5 \times 5)$ kernels, and ReLU activation, followed by MaxPool2D ($(2 \times 2)$) and Dropout (0.25).Two Conv2D layers with 64 filters, $(3 \times 3)$ kernels, and ReLU activation, followed by MaxPool2D ($(2 \times 2)$) and Dropout (0.25).A Flatten layer (producing 576 features), a Dense layer with 256 units (ReLU), a Dropout layer (0.5), and a final Dense output layer with 43 units and Softmax activation.


Model Compilation, Training, and Saving

Compiled the model with categorical_crossentropy loss, the adam optimizer, and accuracy as the evaluation metric.

Trained for 15 epochs with a batch_size of 64.

Training accuracy increased from 13.28% in epoch 1 to 94.92% in epoch 15, while validation accuracy reached 98.62% with validation loss dropping to 0.0544.

Saved the trained model to traffic_sign_model.h5.






Training Performance Visualization

Plotted accuracy (Training accuracy vs. val accuracy) and loss (training loss vs. val loss) across the 15 epochs to monitor convergence and check for overfitting or underfitting, saving the resulting figures as image files.




Evaluation on Unseen Test DataLoaded Test.csv, read the test images from the gtsrb directory, and resized them to $30 \times 30$ pixels.Reloaded traffic_sign_model.h5, generated predictions on the test set, and achieved an overall test accuracy of 94.58% (0.94576).



Visual Prediction Inspection (Unexecuted Cell)Included a ready-to-run cell that selects a test image (indexed at 7) and displays it alongside the corresponding reference image from /content/drive/MyDrive/gtsrb/Meta/ for visual comparison.



