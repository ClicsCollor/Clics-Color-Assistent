# Clics Color Assistant

An AI-powered color recognition tool that helps children who are color-blind identify the colors of Clics building blocks.

## Live Demo

### Full project demonstration

This video demonstrates the complete Clics Color Assistant in use, including the physical scanning setup, the camera and the website working together.
<video width="500" controls muted>
  <source src="./images%20readme/full-demo.mp4" type="video/mp4">
</video>


### Website – Mobile Demonstration

The Clics Color Assistant website can also be used on a smartphone. The following screen recording demonstrates the website on a mobile device, showing its layout and how users can interact with the colour recognition interface.

https://github.com/user-attachments/assets/4fd0e3ba-9a9d-43de-b85a-f12a93cf5b87

---

## 1. The Challenge

The Clics Color Assistant is designed to help children who are color-blind recognize the colors of their Clics building blocks.

Clics is a construction toy consisting of colorful plastic building blocks. When children build something, they often need to select specific colors. However, children with color vision deficiencies may find it difficult to distinguish between certain colors. This can make building activities less accessible and enjoyable.

The goal of this project is to develop a machine learning model that can recognize four different Clics block colors:

- Blue
- Green
- Yellow
- Red

The model uses a camera to scan a block and predicts its color. The result is displayed on a simple website, allowing children to identify the color without having to rely on their own color perception.

### Why is this an interesting challenge?

The main challenge is not simply recognizing four colors. The model also needs to recognize individual blocks that may look slightly different despite belonging to the same color category.

For example, plastic blocks can vary slightly in appearance due to differences in age or exposure to sunlight.

To address this, I decided to create a controlled scanning environment. By keeping the camera position, background and lighting consistent, I could focus the training process on differences between individual blocks rather than on changing environmental conditions.

This makes the project especially interesting because it combines machine learning with a physical design solution.

---

## 2. Project Approach

The project consists of two main parts:

1. **Building a physical scanning setup**
2. **Training a machine learning model**

Both parts work together to create a reliable color recognition system.

---

## 3. Building the Physical Setup

To make the image recognition as consistent as possible, I designed and built a custom scanning box.

The purpose of this setup is to keep the camera position, lighting and background constant every time a block is scanned or photographed.

### 3.1 Bill of Materials (BOM)

The following materials were used to build the scanning setup:

| Material | Quantity |
|---|---:|
| Clics building blocks | 58 (53 + 5) |
| InnoMaker 1080p USB 2.0 UVC wide-angle camera (130°) | 1 |
| USB cable | 1 |
| KODAK Ring Light Smartphone RM001 | 1 |
| Airplac model cardboard, white, 2 mm, 102 × 102 mm | 6 |
| Airplac model cardboard, white, 4 mm, 27 × 27 mm | 1 |

### 3.2 Assembly Instructions

The scanning box is constructed using Clics building blocks. It is designed to hold a camera and provide a controlled environment for consistent colour recognition.

**Step 1 – Build the Clics box**

Use 53 Clics building blocks to construct the main box. Click the pieces together to create the unfolded structure, as shown in the photograph.

<img src="./images%20readme/setup-unfolded.jpeg" alt="Unfolded Clics box" width="350">
<div style="margin-bottom: 20px;"></div>


**Step 2 – Cover the inside of the box**

Cover the inside of the six panels with white Airplac cardboard (102 × 102 mm, 2 mm thick). This creates a clean, neutral background and helps reduce the influence of the original Clics colours on the camera image.

One of the cardboard panels must contain a hole for the camera lens. This panel should be positioned on the side where one Clics block is missing, as this is where the camera holder will be attached later.

**Step 3 – Fold the box into shape**

Fold the Clics structure into its final shape. Leave one side open or unfolded so that it forms a flat panel. This panel will serve as the platform for the small raised scanning position, where the Clics block will be placed.

<img src="./images%20readme/setup-folded.jpeg" alt="Folded Clics box" width="350">
<div style="margin-bottom: 20px;"></div>


**Step 4 – Prepare the camera holder**

Use 5 additional Clics building blocks to construct a small cube. This cube will serve as the camera holder and will be positioned on top of the main box, at the opening where one Clics block is missing.

**Step 5 – Install the camera**

Place the camera inside the small cube and secure it with glue. Make sure that the camera lens points towards the scanning area inside the box.

Guide the USB cable through one of the openings in the Clics structure. Make sure that the camera remains firmly in place and does not move during scanning.

<img src="./images%20readme/setup-assembled.jpeg" alt="Assembled box with camera holder" width="350">
<div style="margin-bottom: 20px;"></div>


**Step 6 – Create the fixed scanning position**

Glue the small square piece of Airplac cardboard (27 × 27 mm) onto the inside of the flat panel that was left open in Step 3.

This small raised platform marks the exact position where the Clics block should be placed. It ensures that the blocks are scanned from a consistent position during each use.

<img src="./images%20readme/setup-final.jpeg" alt="Completed scanning setup" width="350">
<div style="margin-bottom: 20px;"></div>


**Step 7 – Install the lighting**

Position the KODAK ring light inside the box, at the top, so that it illuminates the scanning area. The light helps provide consistent lighting conditions and reduces differences caused by shadows or changes in ambient light.

Switch on the LED light whenever the scanner is used.

**Step 8 – Place the Clics block**
The scanner is now ready to use. Place one Clics block on the small raised platform inside the box.

The block can be placed either horizontally or vertically. The fixed position and controlled lighting help the camera capture the block under consistent conditions.

<img src="./images%20readme/setup-final-withclic.jpeg" alt="Final scanning setup with a Clics block" width="350">
<div style="margin-bottom: 20px;"></div>

---

## 4. Training the Machine Learning Model

The second part of the project was training the image recognition model using **Google Teachable Machine**.

Instead of training the model to recognize only one specific block per color, I decided to include several different blocks belonging to the same color category.

This decision was made because individual Clics blocks can differ slightly in appearance. Some blocks may have faded or changed color over time, even though they originally belonged to the same color category.

### 4.1 Training Categories

The model was trained to recognize four classes:

- Blue
- Green
- Yellow
- Red

### 4.2 Dataset Collection

For each color, I selected five different Clics blocks.

Each individual block was photographed in two different positions:

- Horizontal
- Vertical

I then took two photographs of each position.

This resulted in the following dataset:

| Dataset detail | Amount |
|---|---:|
| Colors / classes | 4 |
| Different blocks per color | 5 |
| Positions per block | 2 |
| Photos per position | 2 |
| Photos per color | 20 |
| **Total training images** | **80** |

All photographs were taken using the custom-built scanning setup.

Because the background, camera position and lighting remained constant, the main variation in the dataset came from the individual blocks themselves rather than from changes in the environment.

This allowed the model to learn to recognize different examples of the same color.

### 4.3 Model Training

The images were uploaded to Google Teachable Machine and organized into the four color classes.

The model was trained using these images and exported as a TensorFlow.js model.

The exported model files are stored locally in the `model/` folder:

- `model.json`
- `metadata.json`
- `weights.bin`

The website loads these files directly from the project, so it does not depend on a hosted Teachable Machine model.

### 4.4 Results

The trained model achieved approximately **99–100% accuracy** during my model testing.

This result shows that the model can recognize the four colors very reliably within the controlled scanning environment.

It is important to note that this performance is expected under the same conditions used during training. Results may differ if the camera, lighting, background or scanning position changes.

---

## 5. How to Use the Clics Color Assistant

The system consists of two parts: the physical scanner and the website.

### 5.1 Using the Physical Scanner

1. Place the Clics scanning box on a stable surface.
2. Turn on the LED ring light inside the box.
3. Place one Clics block on the designated scanning position.
4. The block can be placed horizontally or vertically.
5. Close the box before scanning.

### 5.2 Using the Website

1. Open the Clics Color Assistant website.
2. Click **Start camera** to activate the camera.
3. Allow the browser to access the camera if prompted.
4. Place the block inside the scanner and close the box.
5. Click **Identify my block** to confirm the predicted color.
6. The recognized color will appear on the website.

The website displays the color name and a visual symbol, making the result easier to understand.

To scan another block, simply replace the previous block and identify the new one.

---

## 6. Limitations

Although the model performs very well in the controlled scanning environment, there are still some limitations to consider.

### Controlled environment

The model was specifically trained for the custom-built scanning setup. Its accuracy may decrease if the camera position, lighting or background changes significantly.

This is an intentional design choice: rather than making the model work in every possible environment, I created a fixed environment in which it can perform reliably.

### Changes in block color over time

Plastic blocks could potentially fade or change color after many years of use or exposure to sunlight.

This might affect recognition if a block's appearance changes significantly.

However, the Clics blocks used for this project are already several decades old and still retain their original color quality. Therefore, I do not expect this to be a major limitation under normal conditions.

### Stickers on the blocks

A more relevant limitation is the use of stickers.

Some Clics building block sets include stickers that can be attached to the top of the blocks. These stickers can cover part of the original plastic surface and introduce new colors, patterns or reflections.

As the model was trained using the original, unmodified blocks, stickers may interfere with color recognition and could lead to incorrect predictions.

For the most reliable results, blocks should therefore be scanned without stickers.

---

## 7. Feedback and Testing

The project can be evaluated through two main aspects: the physical setup and the website's color recognition.

### Who I tested with

I tested the prototype with classmates and my color-blind father.

### What I was checking

I focused on the following questions:

- Can users understand how to place a block in the scanner?
- Is it clear how to switch on the LED light and start the camera?
- Does the model correctly recognize the four different colors?
- Does the scanner work with different blocks belonging to the same color category?
- Is the website simple and accessible enough?

### What I learned

The controlled scanning environment helps reduce unwanted variation in the images and makes the recognition process more consistent.

I also considered the importance of using different physical blocks during training, rather than relying on multiple photographs of only one block per color.

### What I changed as a result

Based on the testing criteria, I focused on making the instructions on the website short and easy to understand.

I also included a fixed position for the block, consistent lighting and a clear camera start/stop button to make the scanning process easier to follow.

---

## 8. Technologies Used

- **Google Teachable Machine** – Training the image classification model.
- **TensorFlow.js** – Loading and running the trained model in the browser.
- **HTML** – Structuring the website.
- **CSS** – Styling the interface.
- **JavaScript** – Controlling the camera and handling predictions.
- **Webcam** – Capturing images of the Clics blocks.
- **Custom physical scanner** – Providing a consistent environment for image recognition.

---

## 9. Project Structure

The project is organized as follows:

```text
clics-color-assistant/
│
├── index.html
├── style.css
├── script.js
│
├── model/
│   ├── model.json
│   ├── metadata.json
│   └── weights.bin
│
├── index style images/
│   ├── blue.png
│   ├── green.png
│   ├── yellow.png
│   └── red.png
│
├── images/
│   ├── setup-unfolded.jpg
│   ├── setup-camera.jpg
│   └── setup-complete.jpg
│
└── demo.gif
```

---

## 10. Running the Project Locally

To run the project on your computer:

1. Download or clone this GitHub repository.
2. Open the project folder in Visual Studio Code.
3. Make sure the `model/` folder contains all exported Teachable Machine model files.
4. Open `index.html` using the Live Server extension in Visual Studio Code.
5. Allow camera access when prompted.
6. Click **Start camera** to begin scanning.

The website requires camera access and should be opened through a local development server or a secure HTTPS connection.

---

## 11. Conclusion

The Clics Color Assistant combines a physical design solution with machine learning to make building with Clics blocks more accessible to children who are color-blind.

By creating a controlled scanning environment and training the model with several different examples of each color, I was able to develop a reliable color recognition system.

The project demonstrates how machine learning can be combined with thoughtful product design to address a practical accessibility challenge.
