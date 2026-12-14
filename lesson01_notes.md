---
course: Practical Deep Learning for Coders
lesson: 1
title: Getting started
date: 2026-12-13
tags:
  - fastai
  - deep-learning
  - shedlens
---

# Lesson.1

Sources: lesson 1 video (2022), fastbook chapter 1, "Is it a bird?" Kaggle notebook

## 1. The big idea

- In 2015, "is there a bird in this photo?" was a joke-level hard problem (XKCD 1425). Today it takes minutes on free hardware.
- fast.ai teaches top-down: run a full working model first, learn the details later.
- ShedLens uses the exact same steps, just with bloodstain images (gunshot vs impact) instead of birds.

## 2. Images are numbers

- A computer sees an image as a grid of numbers. Each pixel = 3 values (R, G, B), each 0 to 255.
- A 192x192 image = 192 x 192 x 3 ≈ 110,000 numbers.
- A model is a function: numbers in, probability of each class out.

## 3. The notebook in 3 steps

**Step 1: get the data**
- Search images for each category, download ~200 per category.
- Each category goes in its own folder. The folder name is the label.
- Resize images (faster training) and delete broken ones (`verify_images`).

**Step 2: build DataLoaders and train**

```python
dls = DataBlock(
    blocks=(ImageBlock, CategoryBlock),
    get_items=get_image_files,
    splitter=RandomSplitter(valid_pct=0.2, seed=42),
    get_y=parent_label,
    item_tfms=[Resize(192, method='squish')]
).dataloaders(path)
```

| Argument | Meaning |
|---|---|
| `blocks` | input is an image, output is a category |
| `get_items` | how to find all the inputs (all image files in the path) |
| `splitter` | random 20% held out for validation; `seed` makes the split the same every run |
| `get_y` | the label = name of the parent folder |
| `item_tfms` | resize every image to 192x192 by squishing (not cropping) |

- `dls` feeds the model images in batches. `dls.show_batch()` shows a sample.
- Rule: always look at your data between steps.

```python
learn = vision_learner(dls, resnet18, metrics=error_rate)
learn.fine_tune(3)
```

- `vision_learner` combines data + architecture + metric.
- `resnet18` = the architecture; 18 = number of layers.
- 1 epoch = the model has seen every training image once.

**Step 3: use the model**
- `learn.predict(img)` returns the class and the probabilities.

## 4. Pretrained models and fine-tuning (most important idea)

- resnet18 was already trained on ImageNet (1.3M images, 1000 classes). It already knows edges, colours, textures, shapes.
- `fine_tune`:
  1. removes the last layer (the 1000-class one) and adds a new **head** sized for my classes
  2. trains the head first, then the whole network a little on my data
- Result: an accurate model with little data, little time, free hardware. This is transfer learning, what ShedLens is built on.
- Layers learn in levels (Zeiler & Fergus 2013):
  - layer 1: edges and colour gradients
  - layer 2: corners, circles, repeated patterns
  - deeper layers: real parts (eyes, wheels, text, faces)

## 5. What else deep learning can do

- Image classifiers solve non-image problems if you turn the data into an image:
  - sound → spectrogram (a picture of frequencies over time)
  - mouse movements → drawn path → fraud detection
  - time series → images
- Other tasks in the lesson, same pattern (DataLoaders → learner → fine_tune/fit → predict):
  - **Segmentation**: colour every pixel by what it is (car, road, tree)
  - **Tabular**: predict from a table (e.g. income from age and education)
  - **Collaborative filtering**: recommendations (predict a user's rating of a movie they haven't seen)
- fastai is built on top of PyTorch and applies best practices automatically.

## 6. Theory: what machine learning is (chapter 1)

- Normal program: inputs → program → results. You write every step. You can't write the steps for "is this a bird?".
- Arthur Samuel (IBM, 1949): don't write the steps; show examples and let the computer learn. Four parts:
  1. **weights** — variables that control the model's behaviour (today: parameters)
  2. each weight assignment has an **actual performance**
  3. an **automatic way to measure** that performance
  4. an **automatic mechanism to change the weights** to improve performance
- After training, the weights are fixed, so a trained model = a normal program.
- A neural network is a very flexible function: by changing only its weights it can, in theory, solve any problem (universal approximation theorem). The mechanism that updates the weights is **SGD** (stochastic gradient descent).

| Term | Meaning |
|---|---|
| architecture | the shape of the model (e.g. resnet18) |
| parameters | the weights |
| independent variable | the data without labels (the images) |
| predictions | the model's outputs |
| labels / targets | the correct answers |
| loss | performance measure used by training to update weights (for the machine) |
| metric | performance measure I read, e.g. error_rate (for humans) |

### Limits of ML
- No data, no model. It only learns patterns it has seen.
- It gives predictions, not decisions or actions.
- It needs labelled data. Most organisations have data but not labels.
- **Feedback loops**: a model's predictions change the data it is retrained on, which can amplify bias.

### Validation set and overfitting
- The validation set (20%) is never used in training. fastai reports metrics on it only.
- **Overfitting**: train too long and the model memorises the training images. Training accuracy goes up, validation accuracy goes down. The most important problem in ML.
- Only fight overfitting once you actually see it (validation loss going up after going down).
- **Test set**: a third set, used only at the very end, because I bias the validation set myself while tuning.
- Choose the validation set with judgement: time data → use the latest period; photos of people → different people in validation. ShedLens: images of the same stain or the same experiment must not appear in both training and validation, or accuracy will look higher than it really is.

## My questions (Q&A)

**Q: Forest and bird photos both have colours. Are there colours unique to birds, or does the model look at each pixel?**
Colour alone doesn't separate them, and the model doesn't judge each pixel on its own. It looks at groups of neighbouring pixels: first edges and lines (where colour changes suddenly), then textures and shapes (feathers, beak, eye), then the whole bird. Warning: sometimes the model cheats and learns the background (sky vs green) instead of the bird. Watch for this in ShedLens.

**Q: Isn't the category the class? How is it the label?**
Both, from different angles. Class = all possible categories (bird, forest). Label = the correct answer for one image ("this image is bird"). A label's value is always one of the classes. The details the model picks up (edges, feathers) are called features, not classes. I don't define them; the model learns them.

**Q: Is squish like zip — it doesn't cut, just compresses?**
Close, with two differences. Zip gives the file back exactly; squish loses detail for good. Squish also changes the shape: a wide image is pressed into a square, so the bird looks thinner or wider. The alternative, crop, keeps the shape but may cut part of the bird. Each one gives something up.

**Q: Bloodstain images aren't uniform, so is it good to give them to the model in batches to check?**
Two separate things. Batches aren't for checking: the model always takes images in batches because memory can't hold them all at once. `show_batch` is the check, and it's for me: make sure labels are right and resize didn't damage the stain. For ShedLens, check whether squish changes the droplet shapes, since shape is what separates gunshot from impact.

**Q: Is fastai the platform's name, or something that exists in AI?**
Both. fast.ai (with a dot) = the organisation that made the course (Jeremy Howard and team). fastai (no dot) = the free, open-source Python library they made (`from fastai.vision.all import *`), built on top of PyTorch.

**Q: What's in the library?**
Split by data type: `fastai.vision` (images, used in ShedLens), `fastai.text` (text), `fastai.tabular` (tables), `fastai.collab` (recommendations). Shared tools for all: DataBlock (prepare data), Learner (train), ready pretrained models, and tools that show where the model is wrong.

**Q: How does the predictive policing feedback loop work?**
Two neighbourhoods, A and B, with exactly the same crime. Police have always patrolled A more.
1. Police see more crime in A, so more arrests are recorded there.
2. The model learns "A is dangerous".
3. It sends more patrols to A, so arrests in A go up even more.
4. Retrain on the new data: the model is even more sure A is dangerous.

B's crimes exist, but nobody saw them, so they never entered the data. The model doesn't learn where crime is; it learns where the police were.

**Side idea (later list):** a ShedLens v2 that classifies gunshot sounds as spectrogram images, to learn a new data type.
