# CVDrisk-fundus--prediction
Cardiovascular risk prediction by using the input variable of Bilateral fundus images with clinical meta data of age, gender, Risk value, and label in Deep learning, Large language model.

# CVD Risk Prediction from Retinal Fundus Images

This project predicts cardiovascular disease (CVD) risk by analyzing 
bilateral retinal fundus images along with patient age and gender, 
using a Siamese EyeCLIP deep learning model.

## 🔗 Live Demo
**Hugging face link** : https://huggingface.co/spaces/keerthue27/eyeclip-fundus-classifier

## How it works
Upload the both fundus images
Predict the CVD risk with probability score
Explain/ suggest the prediction with clinical context.

## Standard Model performance
- Architecture: Siamese EyeCLIP (ViT-B/32)
- Accuracy: 83.33%
- AUC: 0.8972

## Additional model architecture 
Siamese SE CNN
RETFOUND
RETFOUND GREEN MODEL
Conversion of color fundus images to grey scale images

## Dataset availability
Secondary data- Chinese fundus dataset

## Tools used:
Python
Pytorch
UNet
ImageNet for image segmentation
Streamlit
Gradio for interface

## Working domain
Health knowledge
Deep learning technique
Large language model- Vision transformer
Domain specific LLM - with pre trained weights
Build the model from scratch as replicated with the existing of pre trained weights


## Input variables 
Bilateral fundus images(Left and right)
Clincal text prompt
Meta data: Age
Gender
CVD risk score with label

## Image cleaning and Pre processing
FOV Mask
Applied Median filer
Gaussian blur
Coarse dropout
CLAHE
Green boost channel
Horizontal and vertical flip

## Hyperparameter handling
Epoch
Batch
Learning rate of encoder
Cosine learning rate
Loss scheduler and optimizer
Soft attention heat map generation.

## Expected outcome
The standard model predict the CVD  risk by using the bilateral fundus images as input, with the explainability for early detection of disease and prevent the complications.






