# FashionRecomenderSystem
Machine Learning Model

Pre-requisite
Deep Learning----CNN
Transfer learning------ResNet-----imageNET

Plan of Action
1-Import Model
2-Extract features
3-Export features
4- Generate Recommendations

Summary: Logic Behind CNN / ResNet in Fashion Recommender System

Fashion is visual, so we use deep learning (CNN / ResNet) to understand clothing images.

A CNN extracts important visual features like:

color

texture

pattern

shape

sleeve type, collar type, etc.

ResNet (Residual Network) is an advanced CNN that:

Uses skip connections

Allows very deep networks

Extracts more powerful and accurate image features

The model converts each clothing image into a feature vector (numerical embedding).

Step 1: Feature Extraction

Use ResNet (pretrained on ImageNet)
Remove last classification layer
Take output from second-last layer → Feature vector (2048-dimension)

Step 2: Store Features

For all products in catalog:

Step 3: When User Selects a Product

Extract its feature vector

Compare with all stored vectors

Step 4: Similarity Calculation

Use:

Cosine Similarity

Euclidean Distance

If similarity score is high → Recommend item
Recommendation logic:

Extract feature vector of all products.

When a user selects an item, extract its vector.

Compare it with others using cosine similarity / distance.

Recommend items with highest similarity.

🔑 Core Idea in One Line:

CNN/ResNet converts fashion images into numerical feature vectors, and the system recommends items by finding visually similar vectors.
