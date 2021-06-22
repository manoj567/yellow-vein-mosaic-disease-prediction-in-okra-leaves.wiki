Welcome to the yellow-vein-mosaic-disease-prediction-in-okra-leaves wiki!
# Objective 

The goal of this project is to help farmers to identify 'Yellow Vein Mosaic Disease' at an early stage and suggest pesticides to control and stop the further spread of disease and this particular disease is a major disease in okra plants and it also spread through whiteflies from one plant to another plant and affects the growth of the every okra plant. so I and my friend Teja collected data of 2000(healthy & diseased leaves of okra) from our nearest field to create a model.
# Sample Images

![Yellow Vein Mosaic Diseased Leaf](https://drive.google.com/file/d/1J1FDhBCyd9gEe9rxXLI2m-UZcAEO8pE1/view?usp=sharing)

![Healthy Okra Leaf](https://drive.google.com/file/d/1Aa1pNsVSnKlOdLciSrIjMYSvsO5uKq7x/view?usp=sharing)



after data collection, we organized data into train, validation, and test folders and our training data consist of 1,587 images(healthy & diseased leaves) and for validation and testing, we used 274 images,88 images. after preprocessing of images we started training a simple CNN model with 4 conv2d layers and each layer followed by a max-pooling layer and we have used a dense layer at the end. This simple CNN model started showing very good results, after training the model for 25 epochs we got train accuracy of 98 and validation accuracy of 94.


![Simple CNN - Val_Loss and Train_Loss](https://drive.google.com/file/d/1d71jwZ8XJuaq3rC6eeipZtf41W2LfJlX/view?usp=sharing)


![Simple CNN - Training and Validation Accuracy](https://drive.google.com/file/d/1VL7hS0GYFp-HRWDmi2-5Cq99CsSRYSXK/view?usp=sharing)



but this model failed miserably for test images and the auc_roc score for test images is just 0.52.

![Classification Report of Simple CNN](https://drive.google.com/file/d/157W4ErCgmCIpIsTnpTCoqnSIN7nq9Mp4/view?usp=sharing)

![Confusion Matrix of Simple CNN](https://drive.google.com/file/d/19de6KiLthvKQbrufmF6mn2fFsF5Wylw5/view?usp=sharing)


so we have used data augmentation technique, after augmentation, we again trained same CNN model and after 25 epochs we got training accuracy of 92 and validation accuracy of 93 and for the test images results are very poor, roc_auc score is just 0.5 this time. 

![Validation and Training Loss](https://drive.google.com/file/d/1R14_fdGkJBBMyFRV6gn5NQv4yB_a1ii8/view?usp=sharing)

![Validation and Training Accuracy](https://drive.google.com/file/d/1MmHzs7Zf15l4mLC66kyQRorCcQt8VElo/view?usp=sharing)

![Classification Report of Test Set](https://drive.google.com/file/d/1pFeXzcNBhuIOnAJQpJFIUVJ9lXGIaBWk/view?usp=sharing)







so we moved to transfer learning and trained vgg19 with our custom dense layers at the end, after 25 epochs training accuracy is 99 and validation accuracy is 98 and for testing the roc_auc score is good i.e 0.89. so overall we have achieved good results with vgg19 and we used it as our final model to make predictions.

![VGG19 Test Set Results](https://drive.google.com/file/d/16qLE5Ohezl3uM5126EembOb5082y7eqJ/view?usp=sharing)





I would like to thank my friend Teja for helping me to collect the data and to study the disease more deeply, without him this project is not possible.
