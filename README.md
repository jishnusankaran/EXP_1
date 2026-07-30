# DIPT_EX-01 - Image Handling and Pixel Transformations Using OpenCV Completion requirements

### DEVELOPED BY : JISHNUPRIYAN S
### REG NO : 212223240061

## AIM :
Write a Python program using OpenCV that performs the following tasks:

1. Read and Display an Image.
2. Adjust the brightness of an image.
3. Modify the image contrast.
4. Generate a third image using bitwise operations.

## SOFTWARE REQUIRED :
```
--> Anaconda - Python 3.7
--> Jupyter Notebook (for interactive development and execution)
```
## ALGORITHM :

### Step 1:
Load an image from your local directory and display it.

### Step 2:
Create a matrix of ones (with data type float64) to adjust brightness.

### Step 3:
Create brighter and darker images by adding and subtracting the matrix from the original image.
Display the original, brighter, and darker images.

### Step 4:
Modify the image contrast by creating two higher contrast images using scaling factors of 1.1 and 1.2 (without overflow fix).
Display the original, lower contrast, and higher contrast images.

### Step 5:
Split the image (boy.jpg) into B, G, R components and display the channels


## PROGRAM :


1. Load an image from your local directory and display it.
```py 
import cv2
import matplotlib.pyplot as plt

# Read the image using OpenCV
img = cv2.imread('Luffy.jpg', cv2.IMREAD_COLOR)

# Convert BGR (OpenCV's default) to RGB (Matplotlib's expected color order)
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

# Display the image using Matplotlib
plt.imshow(img_rgb, cmap='viridis')  
plt.title("Original Image")
plt.axis('off')  
plt.show()
```
2 . Draw a line from the top-left to the bottom-right of the image.
```py
# Load the image
image = cv2.imread('Luffy.jpg')

# Convert BGR (OpenCV's default) to RGB (Matplotlib's expected color order)
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
img_rgb.shape

# Draw a line from top-left to bottom-right
height, width = img_rgb.shape[:2]
line_img = cv2.line(img_rgb,(0, 0),(width - 1, height - 1),(0, 255, 0), 8)
plt.imshow(line_img, cmap='viridis')  
plt.title("Image with Line")
plt.axis('off')  
plt.show()
```
3. Draw a circle at the center of the image.

```py
# Load the image
image = cv2.imread('Luffy.jpg') 

# Convert BGR (OpenCV's default) to RGB (Matplotlib's expected color order)
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
img_rgb.shape

circle_img = cv2.circle(img_rgb,(900,450),350,(0,255,0),20)

plt.imshow(circle_img, cmap='viridis')  
plt.title("Image with Circle")
plt.axis('off')  
plt.show()

```
4. Draw a rectangle around  the whole image.
```py
# Load the image
image = cv2.imread('Luffy.jpg') 

# Convert BGR (OpenCV's default) to RGB (Matplotlib's expected color order)
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
img.shape

# Draw a rectangle around the Whole image
height, width = img_rgb.shape[:2]
rectangle_img = cv2.rectangle(img_rgb,(0, 0),(width - 1, height - 1),(0, 0, 255), 25)  # cv2.rectangle(image, start_point, end_point, color, thickness)

plt.imshow(rectangle_img, cmap='viridis')  
plt.title("Image with Rectangle")
plt.axis('off')  
plt.show()

```

5. Add the text "OpenCV Drawing" at the top-left corner of the image.
```py
# Load the image
image = cv2.imread('Luffy.jpg') 

# Convert BGR (OpenCV's default) to RGB (Matplotlib's expected color order)
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

# Add text to the image
text_img = cv2.putText(img_rgb, "OpenCV Drawing", (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 1, (0, 0, 255), 10)  ## cv2.putText(image, text, position, font, font_scale, color, thickness)

plt.imshow(text_img, cmap='viridis')  
plt.title("Image with Text")
plt.axis('on')  
plt.show()
```
6. Original RGB image and display it.
```py
# Load the image
image = cv2.imread('Luffy.jpg') 
image_rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)

# Original RGB Image
plt.imshow(image_rgb)
plt.title("Original RGB Image")
plt.axis("on")
```
7. Convert the image from RGB to HSV and display it.
```py
# Convert RGB to HSV
image_hsv = cv2.cvtColor(image_rgb, cv2.COLOR_RGB2HSV)

# HSV Image
plt.imshow(image_hsv)
plt.title("HSV Image")
plt.axis("on")
```
8. Convert the image from RGB to GRAY and display it.
```py
# Convert RGB to GRAY
image_gray = cv2.cvtColor(image_rgb, cv2.COLOR_RGB2GRAY)

# Grayscale Image
plt.imshow(image_gray, cmap='gray')
plt.title("Grayscale Image")
plt.axis("on")
```
9. Convert the image from RGB to YCrCb and display it.
```py
# Convert RGB to YCrCb
image_ycrcb = cv2.cvtColor(image_rgb, cv2.COLOR_RGB2YCrCb)

# YCrCb Image
plt.imshow(image_ycrcb)
plt.title("YCrCb Image")
plt.axis("on")
```   
10. Convert the HSV image back to RGB and display it.
```py
# Convert HSV back to RGB
image_hsv_to_rgb = cv2.cvtColor(image_hsv, cv2.COLOR_HSV2RGB)

plt.imshow(image_hsv_to_rgb)
plt.title("HSV to RGB Image")
plt.axis("on")
```

11. Modify a block of pixels (300x300) to white, starting from (200, 200).
```py
# Modify a block of pixels (300x300) to white, starting from (200, 200)
image[200:500, 200:500] = [255, 255, 255]  # Rows: 200-499, Columns: 200-499

# Convert BGR to RGB for displaying with Matplotlib
image_rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)

# Display the modified image
plt.imshow(image_rgb)
plt.title("Image with 300x300 White Block")
plt.axis("on")
plt.show()

```

12. Resize the original image to half its size and display it.
```py
# Load the image
image = cv2.imread('Luffy.jpg') 
image.shape

# Resize the image to half its size
resized_image = cv2.resize(image, (1280 // 2, 1065 // 2))  # (new_width, new_height)

# Convert BGR to RGB for displaying with Matplotlib
resized_image_rgb = cv2.cvtColor(resized_image, cv2.COLOR_BGR2RGB)
resized_image_rgb.shape

# Display the resized image
plt.imshow(resized_image_rgb)
plt.title("Resized Image (Half Size)")
plt.axis("on")
plt.show()
```
13. Crop a region of interest (ROI) from the image (e.g., a 100x100 pixel area starting at (50, 50)) and display it.

```py
# Load the image
image = cv2.imread('Luffy.jpg') 
image.shape

# Crop a 300x300 region starting from (50, 50)
roi = image[50:350, 50:350]  # Rows: 50-349, Columns: 50-349

# Convert BGR to RGB for displaying with Matplotlib
roi_rgb = cv2.cvtColor(roi, cv2.COLOR_BGR2RGB)

# Display the cropped region (ROI)
plt.imshow(roi_rgb)
plt.title("Cropped Region of Interest (ROI)")
plt.axis("on")
plt.show()
```

14.  Flip the original image horizontally and display it.
```py

# Flip the image horizontally (left-right)
flipped_horizontally = cv2.flip(image, 1)

# Convert BGR to RGB for displaying with Matplotlib
flipped_horizontally_rgb = cv2.cvtColor(flipped_horizontally, cv2.COLOR_BGR2RGB)

# Horizontal flip
plt.imshow(flipped_horizontally_rgb)
plt.title("Flipped Horizontally")
plt.axis("on")

```
15. Flip the original image vertically and display it.
```py
# Flip the image vertically (up-down)
flipped_vertically = cv2.flip(image, 0)

# Convert BGR to RGB for displaying with Matplotlib
flipped_vertically_rgb = cv2.cvtColor(flipped_vertically, cv2.COLOR_BGR2RGB)

# Vertical flip
plt.imshow(flipped_vertically_rgb)
plt.title("Flipped Vertically")
plt.axis("on")

```

### OUTPUT :

1. Original Image.
<img width="662" height="408" alt="Screenshot 2026-07-30 141604" src="https://github.com/user-attachments/assets/ec83e49f-e0a2-4b6d-9ffd-0887c7b88779" />

2. Image with Line.
<img width="695" height="415" alt="Screenshot 2026-07-30 141612" src="https://github.com/user-attachments/assets/2da6d78e-f404-45c9-a820-8a1c28091b45" />

3. Image with Circle.
<img width="757" height="405" alt="Screenshot 2026-07-30 141619" src="https://github.com/user-attachments/assets/60efca52-037c-471f-bcf2-b4aec067695b" />

4. Image with Rectangle.
<img width="702" height="407" alt="Screenshot 2026-07-30 141632" src="https://github.com/user-attachments/assets/e2c1b13c-b5c4-450f-a148-0cf435429ddf" />

5. Image with Text.
<img width="738" height="408" alt="Screenshot 2026-07-30 141640" src="https://github.com/user-attachments/assets/657fbe26-9552-41f6-ac6c-77bbf6239479" />

6. Original RBG Image.
<img width="727" height="390" alt="Screenshot 2026-07-30 141647" src="https://github.com/user-attachments/assets/4daf3bec-6b8b-4865-886f-7a741b7072b7" />

7. HSV Image .
<img width="687" height="390" alt="Screenshot 2026-07-30 141700" src="https://github.com/user-attachments/assets/1e251e93-827a-447b-b19c-af8ca7ef8024" />

8. GrayScale Image.
<img width="653" height="402" alt="Screenshot 2026-07-30 141707" src="https://github.com/user-attachments/assets/68694383-f8ae-4d2f-b497-dd329549d766" />

9. YCrCb Image.
<img width="670" height="402" alt="Screenshot 2026-07-30 141714" src="https://github.com/user-attachments/assets/207a8a9b-0795-4f4c-9091-4946a8c312e4" />

10. HSV to Original RGB Image.
<img width="663" height="400" alt="Screenshot 2026-07-30 141721" src="https://github.com/user-attachments/assets/f47d451f-897c-421f-8067-39cfb61405c6" />

11. Image with White Block
<img width="727" height="402" alt="Screenshot 2026-07-30 141730" src="https://github.com/user-attachments/assets/9ba26be1-5125-4e68-91b9-556327b7efbd" />

12. Resized Image(Half Image).
<img width="668" height="515" alt="Screenshot 2026-07-30 141737" src="https://github.com/user-attachments/assets/b52d82b3-0697-4621-9448-9459378d6643" />

13. Cropped Region Image .
<img width="585" height="390" alt="Screenshot 2026-07-30 141744" src="https://github.com/user-attachments/assets/d80719c5-4d9e-4550-ad6c-91ebaf7e049e" />

14. Flipped Vertical Image.
<img width="698" height="392" alt="Screenshot 2026-07-30 141750" src="https://github.com/user-attachments/assets/278ae397-45fe-4107-b941-a6a2e3600b8b" />

15. Flipped Horizontal Image.
<img width="667" height="397" alt="Screenshot 2026-07-30 141757" src="https://github.com/user-attachments/assets/82e810a3-99e0-4f9c-b282-4d9c1b013abb" />

## RESULT :

Thus, the images were read, displayed, brightness and contrast adjustments were made, and bitwise operations were performed successfully using the Python program.
