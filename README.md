# CMBAN: Cartoon-Driven Meme Contextual Classification Dataset for Bangla

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Dataset-blue)](https://huggingface.co/datasets/NewazBen/CMBAN)
[![Kaggle](https://img.shields.io/badge/Kaggle-Dataset-blue)]https://www.kaggle.com/datasets/newazbenalam/cmban-bangla-cartoon-meme-dataset)

This repository contains the official dataset from the paper **"CMBAN: Cartoon-Driven Meme Contextual Classification Dataset for Bangla"**. CMBAN is a novel, culturally relevant dataset of 2,641 annotated cartoon memes for multimodal classification.

The dataset is designed to address the challenges of detecting complex sentiments and harmful content in memes that involve Bengali, English, and code-mixed (Banglish) text.

## 📜 Dataset Highlights

*   **Multimodal:** Each entry includes an image and its associated text.
*   **Multilingual:** Features memes with pure Bengali, English, and code-mixed (Banglish) captions.
*   **Fine-Grained Annotations:** Each meme is classified across five key dimensions:
    1.  **Humor:** Not Funny, Funny, Very Funny
    2.  **Sarcasm:** Not Sarcastic, Little Sarcastic, Very Sarcastic
    3.  **Offensiveness:** Not Offensive, Slight Offensive, Very Offensive, Hateful Offensive
    4.  **Motivation:** Motivational, Not Motivational
    5.  **Overall Sentiment:** Very Negative, Negative, Neutral, Positive, Very Positive
*   **Culturally Relevant:** Sourced from online communities popular in Bangladesh and West Bengal, capturing local nuances.

## 🖼️ Dataset Examples

The core challenge of this dataset is understanding how identical visual templates can convey vastly different meanings based on their textual content.

| Meme Image | Bangla Text | English Translation | Labels |
| :---: | :--- | :--- | :--- |
| <img src="https://i.imgur.com/vHq0v1M.png" width="250"> | কামাই থাকলে জামাই লাগেনা - টাকা থাকলে পকেটে মেয়ে আসবে রকেটে -যদি থাকে নসিবে আপনি আপনি আসিবে | If there's income, no need for a husband. With cash in the pocket, girls come like rockets. If it's in your fate, it'll find its way. | **Humor:** Funny<br>**Sarcasm:** Not Sarcastic<br>**Offensiveness:** Not Offensive<br>**Motivation:** Motivational<br>**Sentiment:** Positive |
| <img src="https://i.imgur.com/vHq0v1M.png" width="250"> | আমার বোন: আমি বিড়াল পালবো - আমি: না! আমি কুকুর পালবো - আম্মু: এমনিতেই বাসায় দুইটা বান্দর পালতেসি ২০ বছর ধইরা তোরা আবার আইছোস কুত্তা বিলাই মারাইতে | My sister: I'll get a cat. Me: No! I'll get a dog. Mother: As if I haven't already been raising two monkeys for 20 years, now you want to add cats and dogs. | **Humor:** Very Funny<br>**Sarcasm:** Little Sarcastic<br>**Offensiveness:** Slight Offensive<br>**Motivation:** Not Motivational<br>**Sentiment:** Negative |

## 📁 Dataset Structure

The dataset is provided in CSV format (`train.csv` and `test.csv`) with an 80/20 split.

The `data/` directory contains:
*   `train.csv`: Training data (2,113 samples).
*   `test.csv`: Testing data (528 samples).
*   `images/`: A folder containing all 2,641 meme images, named according to their `image_id`.

### CSV Columns
*   `image_id`: A unique identifier for each image file (e.g., `image_0001.jpg`).
*   `bangla_text`: The text content of the meme transcribed in Bengali script.
*   `english_text`: The English translation of the meme's text.
*   `humor`: The humor classification label.
*   `sarcasm`: The sarcasm classification label.
*   `offensiveness`: The offensiveness classification label.
*   `motivation`: The motivation classification label.
*   `overall_sentiment`: The overall sentiment classification label.

## 📊 Data Statistics

*   **Language Distribution:**
    *   Pure Bangla: 72%
    *   Code-Mixed (Bangla-English): 28%
*   **Humor:** A majority of the memes are rated as `Funny` (42%) or `Very Funny` (45.7%).
*   **Sarcasm:** Sarcasm is prevalent, with `Little Sarcastic` (40.2%) and `Very Sarcastic` (30.8%) being common.
*   **Offensiveness:** Most memes are `Not Offensive` (46.3%) or `Slightly Offensive` (25.4%), reflecting the dataset's focus on nuanced rather than overtly hateful content.

## 🚀 How to Use

You can easily load and explore the dataset using Python's `pandas` library.

```python
import pandas as pd
from PIL import Image
import os

# Load the dataset
data_path = 'data/'
df_train = pd.read_csv(os.path.join(data_path, 'train.csv'))
df_test = pd.read_csv(os.path.join(data_path, 'test.csv'))

print("Training data sample:")
print(df_train.head())

# Display a sample image
sample = df_train.iloc[0]
image_path = os.path.join(data_path, 'images', sample['image_id'])

try:
    image = Image.open(image_path)
    # image.show() # Uncomment to display the image
    print(f"\nDisplaying image: {sample['image_id']}")
    print(f"Bangla Text: {sample['bangla_text']}")
    print(f"Sentiment: {sample['overall_sentiment']}")
except FileNotFoundError:
    print(f"Image file not found at: {image_path}")

```

## ⚖️ License

This dataset is released under the [MIT License](LICENSE).

## 🎓 Citation

If you use the CMBAN dataset in your research, please cite our paper:

```bibtex
@inproceedings{anonymous2024cmban,
    title={{CMBAN: Cartoon-Driven Meme Contextual Classification Dataset for Bangla}},
    author={Anonymous},
    booktitle={ACL Submission},
    year={2024},
    url={https://openreview.net/forum?id=...} % Replace with actual URL when available
}
```