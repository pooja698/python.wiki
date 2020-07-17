## 1. Follow the instruction below and then report how the performance changed.(apply all at once)
### Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
### Dropout layer at 20%.
### Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
### Max Pool layer with size 2×2.
### Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
### Dropout layer at 20%.
### Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
### Max Pool layer with size 2×2.
### Convolutional layer, 128 feature maps with a size of 3×3 and a rectifier activation function.
### Dropout layer at 20%.
### Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.
### Max Pool layer with size 2×2.
### Flatten layer.
### Dropout layer at 20%.
### Fully connected layer with 1024 units and a rectifier activation function.
### Dropout layer at 20%.
### Fully connected layer with 512 units and a rectifier activation function.
### Dropout layer at 20%.
### Fully connected output layer with 10 units and a Softmax activation function.
### Did the performance change?
![](https://user-images.githubusercontent.com/66696754/87824410-cfe87d80-c83a-11ea-8ae5-2213fc096eff.png)
## 2. predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not.
![](https://user-images.githubusercontent.com/66696754/87824411-d0811400-c83a-11ea-8b1e-674e11dfc3a2.png)
## 3.Visualize Loss and Accuracy using the history object.
![](https://user-images.githubusercontent.com/66696754/87824408-cfe87d80-c83a-11ea-9d43-2996bdfc11aa.png)
## Bonus Question
### Program the question 2 using the saved model (.h5 model)
![](https://user-images.githubusercontent.com/66696754/87824407-cf4fe700-c83a-11ea-9332-5c8bf4708cc2.png)