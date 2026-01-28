# Learning Probability Density Functions using Data only

## Overview

This project studies how a real-world variable behaves after applying a non-linear transformation and how its probability density function (PDF) can be learned directly from data.

The dataset used is the India Air Quality dataset, and the selected feature is NO2 concentration. A roll-number-based non-linear transformation is applied to the data, and a Generative Adversarial Network (GAN) is used to learn the distribution of the transformed values without assuming any fixed mathematical form.

---

## Dataset

Source: India Air Quality Dataset (Kaggle)  
Link: https://www.kaggle.com/datasets/shrutibhargava94/india-air-quality-data  

Feature used: NO2 concentration  

The dataset contains air quality measurements collected from different cities in India. Only the NO2 column is used for this analysis. Missing values are removed before processing.

The dataset file is not included in this repository due to file size limitations on GitHub.

To run the notebook:

1. Download the dataset from the Kaggle link above  
2. Extract the CSV file  
3. Upload the CSV file into the notebook environment  
4. Make sure the file name is `india_air_quality.csv`  

---

## Methodology

### Step 1: Non-Linear Transformation

Each NO2 value \( x \) is transformed into \( z \) using the equation:

z = x + a_r sin(b_r x)

where:

a_r = 0.5 (r mod 7)  
b_r = 0.3 (r mod 5 + 1)  

and r is the roll number.

This transformation changes the shape of the data distribution and makes it more complex.

---

### Step 2: Learning the Distribution using GAN

Instead of assuming any specific probability distribution, a GAN is used to learn the distribution of the transformed data directly from samples.

The GAN consists of two networks:

- Generator: produces fake samples from random noise  
- Discriminator: classifies samples as real or fake  

Both networks are trained together so that the generator learns to produce realistic samples.

---

### Step 3: Training the GAN

The transformed data is first normalized to ensure stable training. During training, the discriminator learns to separate real and fake samples, while the generator learns to fool the discriminator. Binary Cross Entropy loss and the Adam optimizer are used for training.

---

### Step 4: Estimating the PDF

After training, the generator is used to create a large number of synthetic samples. These samples are converted back to the original scale and used to estimate the probability density function using histograms. The learned PDF is then compared with the real data distribution.

---

## Results

The GAN is able to learn the main structure of the transformed data distribution. The learned PDF closely matches the real distribution in regions where most of the data lies. Small differences are seen in the tail region, which is expected.

---

## Graphical Results

The notebook includes the following plots:

1. Histogram of the real transformed data  
2. Comparison of real and GAN-learned PDFs  

---

## Observations

The GAN captures the dominant shape of the distribution well. Some mismatch appears in extreme values, which is common in basic GAN models. Overall, the results show that GANs can learn probability distributions directly from data without assuming a fixed form.

---

## How to Run

1. Download the dataset from the Kaggle link  
2. Upload the CSV file into the notebook  
3. Run all cells in order  
4. View the plots and results  

---

## Dependencies

- pandas  
- numpy  
- matplotlib  
- torch  
- scikit-learn  

---

## Author

Gurmandeep Kaur
