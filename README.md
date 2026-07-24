# EXP-1-Image-Handling-and-Pixel-Transformations-Using-OpenCV
# 🖼️ Image Handling and Pixel Transformations Using OpenCV

> **Experiment No:** 1  
> **Course:** Computer Vision / OpenCV Lab  
> **Student:** TIMMAPURAM YOGEESWAR  
> **Register No:** 212223230233

---

## 📌 Overview

This experiment introduces the fundamentals of image processing using **OpenCV**. It demonstrates how to load images, draw geometric shapes, manipulate pixels, convert between color spaces, resize and crop images, flip images, and save the processed results.

---

## 🎯 Objectives

- Load and display an image using OpenCV.
- Draw lines, rectangles, circles, and text.
- Convert images into different color spaces.
- Access and modify pixel values.
- Resize and crop images.
- Flip images horizontally and vertically.
- Save processed images.

---

## 🛠️ Technologies Used

- Python 3.x
- OpenCV (cv2)
- NumPy
- Matplotlib
- Jupyter Notebook

---

## 📂 Repository Structure

```
Image-Handling-OpenCV/
│
├── Ex-1.ipynb
├── data/
│   └── marie.png
├── images/
│   ├── original.png
│   ├── line.png
│   ├── circle.png
│   ├── rectangle.png
│   ├── text.png
│   ├── hsv.png
│   ├── grayscale.png
│   ├── ycrcb.png
│   ├── resized.png
│   ├── cropped.png
│   ├── horizontal_flip.png
│   ├── vertical_flip.png
│   └── saved_output.png
└── README.md
```

---

# 📖 Experiment

## 1️⃣ Load Image

Reads the input image using OpenCV and displays it.

```python
img = cv2.imread('data/marie.png')
```

### Output

<p align="center">
<img src="images/original.png" width="550">
</p>

---

## 2️⃣ Draw a Line

A red diagonal line is drawn across the image.

```python
cv2.line(img, (0,0), (500,500), (255,0,0), 5)
```

### Output

<p align="center">
<img src="images/line.png" width="550">
</p>

---

## 3️⃣ Draw a Circle

Draws a green circle at the center of the image.

```python
cv2.circle(img, (250,250), 80, (0,255,0), 3)
```

### Output

<p align="center">
<img src="images/circle.png" width="550">
</p>

---

## 4️⃣ Draw a Rectangle

Creates a rectangle around the object.

```python
cv2.rectangle(img, (100,100), (400,400), (0,255,0), 3)
```

### Output

<p align="center">
<img src="images/rectangle.png" width="550">
</p>

---

## 5️⃣ Add Text

Adds custom text on the image.

```python
cv2.putText(...)
```

### Output

<p align="center">
<img src="images/text.png" width="550">
</p>

---

## 6️⃣ Color Space Conversion

### HSV

```python
cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
```

<p align="center">
<img src="images/hsv.png" width="550">
</p>

---

### Grayscale

```python
cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
```

<p align="center">
<img src="images/grayscale.png" width="550">
</p>

---

### YCrCb

```python
cv2.cvtColor(img, cv2.COLOR_BGR2YCrCb)
```

<p align="center">
<img src="images/ycrcb.png" width="550">
</p>

---

## 7️⃣ Pixel Manipulation

Read pixel values and modify selected pixels.

```python
pixel = img[100,100]
img[200,200] = [255,255,255]
```

---

## 8️⃣ Resize Image

```python
cv2.resize(img, (width//2, height//2))
```

### Output

<p align="center">
<img src="images/resized.png" width="450">
</p>

---

## 9️⃣ Crop Image

```python
crop = img[100:300,100:300]
```

### Output

<p align="center">
<img src="images/cropped.png" width="300">
</p>

---

## 🔟 Flip Image

### Horizontal Flip

```python
cv2.flip(img,1)
```

<p align="center">
<img src="images/horizontal_flip.png" width="550">
</p>

---

### Vertical Flip

```python
cv2.flip(img,0)
```

<p align="center">
<img src="images/vertical_flip.png" width="550">
</p>

---

## 💾 Save Image

```python
cv2.imwrite("saved_output.png", img)
```

---

# 📊 Results

✔ Successfully loaded and displayed an image.

✔ Drew geometric shapes and text.

✔ Converted the image into multiple color spaces.

✔ Modified pixel values.

✔ Resized and cropped the image.

✔ Flipped the image in different directions.

✔ Saved the processed image successfully.

---

# 📚 Learning Outcomes

After completing this experiment, I learned how to:

- Use OpenCV for image processing.
- Manipulate pixels efficiently.
- Draw graphical objects.
- Convert images between color spaces.
- Perform image transformations.
- Save processed images.

---

## 🚀 How to Run

Clone the repository

```bash
git clone https://github.com/your-username/Image-Handling-OpenCV.git
```

Install dependencies

```bash
pip install opencv-python matplotlib numpy
```

Run

```bash
jupyter notebook Ex-1.ipynb
```

---

## ⭐ Author

**TIMMAPURAM YOGEESWAR**

**B.Tech Artificial Intelligence and Data Science**

**Saveetha Engineering College**

---

## ⭐ If you like this project, don't forget to Star the repository!
