# EXP-1-Image-Handling-and-Pixel-Transformations-Using-OpenCV
# 🖼️ Image Handling and Pixel Transformations Using OpenCV

> **Experiment No:** 1  
> **Course:** Computer Vision / OpenCV Lab  
> **Student:** TIMMAPURAM YOGEESWAR  
> **Register No:** 212223230233

---

# 📌 Overview

This experiment demonstrates the fundamental image processing operations using **OpenCV** and **Python**. The experiment covers image loading, drawing graphical shapes, color space conversions, pixel manipulation, resizing, cropping, flipping, and saving images.

---

# 🎯 Objectives

- Load and display an image using OpenCV.
- Draw a line, circle, rectangle, and text on an image.
- Convert images into different color spaces.
- Access and modify pixel values.
- Resize and crop images.
- Flip images horizontally and vertically.
- Save the processed image.

---

# 🛠️ Technologies Used

- Python 3.x
- OpenCV (cv2)
- Matplotlib
- NumPy
- Jupyter Notebook

---

# 📂 Repository Structure

```
Image-Handling-and-Pixel-Transformations/
│
├── Ex-1.ipynb
├── bmw.jpg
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
│   └── saved_image.png
└── README.md
```

---

# 📖 Experiment

## 1️⃣ Load Image

Load an image from the local directory using OpenCV.

### Code

```python
import cv2
import matplotlib.pyplot as plt

img = cv2.imread("bmw.jpg", cv2.IMREAD_COLOR)
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

plt.imshow(img_rgb)
plt.title("Original Image")
plt.axis("off")
```

### Output

<p align="center">
<img src="images/original.png" width="700">
</p>

---

## 2️⃣ Draw a Line

Draw a line from the top-left corner to the bottom-right corner.

### Code

```python
line_img = cv2.line(img_rgb.copy(),
                    (0,0),
                    (img_rgb.shape[1], img_rgb.shape[0]),
                    (255,0,0),
                    5)
```

### Output

<p align="center">
<img src="images/line.png" width="700">
</p>

---

## 3️⃣ Draw a Circle

Draw a green circle at the center of the image.

### Code

```python
center = (img_rgb.shape[1]//2,
          img_rgb.shape[0]//2)

circle_img = cv2.circle(img_rgb.copy(),
                        center,
                        80,
                        (0,255,0),
                        5)
```

### Output

<p align="center">
<img src="images/circle.png" width="700">
</p>

---

## 4️⃣ Draw a Rectangle

Draw a rectangle around the image.

### Code

```python
rectangle_img = cv2.rectangle(
    img_rgb.copy(),
    (20,20),
    (img_rgb.shape[1]-20, img_rgb.shape[0]-20),
    (0,255,0),
    4
)
```

### Output

<p align="center">
<img src="images/rectangle.png" width="700">
</p>

---

## 5️⃣ Add Text

Add the text **OpenCV Drawing** to the image.

### Code

```python
cv2.putText(
    img_rgb,
    "OpenCV Drawing",
    (30,40),
    cv2.FONT_HERSHEY_SIMPLEX,
    1,
    (255,0,0),
    2
)
```

### Output

<p align="center">
<img src="images/text.png" width="700">
</p>

---

# 🌈 Color Space Conversion

## HSV

### Code

```python
hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
```

### Output

<p align="center">
<img src="images/hsv.png" width="700">
</p>

---

## Grayscale

### Code

```python
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
```

### Output

<p align="center">
<img src="images/grayscale.png" width="700">
</p>

---

## YCrCb

### Code

```python
ycrcb = cv2.cvtColor(img, cv2.COLOR_BGR2YCrCb)
```

### Output

<p align="center">
<img src="images/ycrcb.png" width="700">
</p>

---

# 🎨 Pixel Manipulation

Access and modify pixel values.

### Code

```python
pixel = img[100,100]

img[200,200] = [255,255,255]
```

---

# 📏 Resize Image

Resize the original image to half its size.

### Code

```python
resized = cv2.resize(
    img,
    (img.shape[1]//2,
     img.shape[0]//2)
)
```

### Output

<p align="center">
<img src="images/resized.png" width="500">
</p>

---

# ✂️ Crop Image

Crop a Region of Interest (ROI).

### Code

```python
crop = img[50:150,50:150]
```

### Output

<p align="center">
<img src="images/cropped.png" width="350">
</p>

---

# 🔄 Flip Image

## Horizontal Flip

### Code

```python
horizontal = cv2.flip(img,1)
```

### Output

<p align="center">
<img src="images/horizontal_flip.png" width="700">
</p>

---

## Vertical Flip

### Code

```python
vertical = cv2.flip(img,0)
```

### Output

<p align="center">
<img src="images/vertical_flip.png" width="700">
</p>

---

# 💾 Save Image

### Code

```python
cv2.imwrite("saved_image.png", img)
```

---

# 📊 Results

✅ Successfully loaded an image.

✅ Drew graphical objects including a line, circle, rectangle, and text.

✅ Converted the image into HSV, Grayscale, and YCrCb color spaces.

✅ Accessed and modified pixel values.

✅ Resized and cropped the image.

✅ Flipped the image horizontally and vertically.

✅ Saved the processed image successfully.

---

# 📚 Learning Outcomes

After completing this experiment, I learned how to:

- Read and display images using OpenCV.
- Draw basic graphical objects.
- Convert images between multiple color spaces.
- Manipulate individual pixel values.
- Resize, crop, and flip images.
- Save processed images to the local directory.

---

# 🚀 How to Run

Clone the repository

```bash
git clone https://github.com/your-username/Image-Handling-and-Pixel-Transformations.git
```

Install dependencies

```bash
pip install opencv-python matplotlib numpy
```

Run the notebook

```bash
jupyter notebook Ex-1.ipynb
```

---

# 👨‍💻 Author

**TIMMAPURAM YOGEESWAR**

**B.Tech – Artificial Intelligence and Data Science**

**Saveetha Engineering College**

---

## ⭐ If you found this project useful, please consider giving it a Star!
