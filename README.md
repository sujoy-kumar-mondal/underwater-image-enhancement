# Underwater Image Enhancement and Restoration System

A Python-based image processing project that improves the visual quality of underwater images using classical image enhancement techniques.

## 📌 Project Overview

Underwater images often suffer from poor visibility, low contrast, colour distortion and noise due to light absorption and scattering in water.

This project implements an image enhancement pipeline using OpenCV and Python to improve the appearance of underwater photographs.

The system applies four main image processing techniques:

1. **Gray-World Colour Correction** – Reduces unwanted colour casts by balancing RGB channels.
2. **CLAHE** – Improves local contrast using Contrast Limited Adaptive Histogram Equalization.
3. **Bilateral Filtering** – Reduces noise while preserving important edges.
4. **Unsharp Masking** – Improves image sharpness and highlights fine details.

## ✨ Features

- Upload underwater images.
- Correct colour distortion.
- Improve image contrast.
- Reduce image noise.
- Enhance image sharpness.
- Display intermediate processing stages.
- Compare original and enhanced images.
- Calculate image quality measurements.
- Generate metric comparison graphs.
- Save enhanced images in PNG format.
- Export experimental results as a CSV file.

## 🗂️ Dataset

**Dataset:** Underwater Image Enhancement Benchmark (UIEB)

The UIEB dataset contains 950 real underwater images:

- **890 images** have corresponding reference images.
- **60 images** belong to a challenging subset without satisfactory reference images.

**Dataset Website:** https://li-chongyi.github.io/proj_benchmark.html

The project notebook supports uploading underwater images for testing. In the recorded experiment, five underwater JPG images were uploaded and processed.

Note: The recorded experiment does not represent processing of the complete 950-image UIEB dataset.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| OpenCV | Image processing and enhancement |
| NumPy | Numerical operations |
| Matplotlib | Image visualization and graphs |
| Pandas | Experimental results and CSV export |
| scikit-image | Image quality metric functions |
| Google Colab | Development and execution environment |
| Jupyter Notebook | Project implementation |

## ⚙️ Project Workflow

The image enhancement process follows these steps:

1. Upload an underwater image.
2. Read the image using OpenCV.
3. Convert BGR colour format into RGB.
4. Apply Gray-World Colour Correction.
5. Improve local contrast using CLAHE.
6. Apply bilateral filtering to reduce noise.
7. Apply unsharp masking to improve sharpness.
8. Display the final enhanced image.
9. Calculate image quality measurements.
10. Save enhanced images and experimental results.

## 📊 Image Quality Assessment

The project evaluates image quality using the following measurements:

| Metric | Description |
|---|---|
| UCIQE-style Score | Measures colour and luminance characteristics |
| Mean Brightness | Measures average grayscale intensity |
| Contrast | Measures grayscale intensity variation |
| Sharpness | Measures Laplacian variance |

PSNR and SSIM are optional full-reference metrics. They require corresponding, properly aligned reference images and were not calculated in the recorded experiment.

## 📈 Experimental Results

The experiment was performed using five uploaded underwater images.

The following table shows the average measurements before and after enhancement.

| Measurement | Original | Enhanced |
|---|---:|---:|
| Mean Brightness | 76.7842 | 93.0521 |
| Contrast | 39.0254 | 53.3693 |
| Sharpness | 307.3278 | 1670.0201 |
| UCIQE-style Score | 0.4275 | 0.3886 |

### Observations

- Average brightness increased after enhancement.
- Contrast increased across the five tested images.
- Sharpness measurements increased significantly.
- The average UCIQE-style score decreased.

These results indicate that the proposed method improved brightness, contrast and measured sharpness, but did not improve every image quality measurement.

## 🚀 How to Run the Project

### Option 1: Google Colab (Recommended)

1. Download or clone this repository.
2. Open the `.ipynb` file in Google Colab.
3. Run the notebook cells in sequence.
4. Upload your underwater images when prompted.
5. Execute the enhancement pipeline.
6. View the original and enhanced images.
7. Check the experimental results and comparison graphs.

### Option 2: Run Locally

**1. Clone the repository**

```bash
git clone https://github.com/sujoy-kumar-mondal/underwater-image-enhancement.git
```

**2. Navigate to the project directory**

```bash
cd underwater-image-enhancement
```

**3. Install the required libraries**

```bash
pip install opencv-python numpy matplotlib pandas scikit-image
```

**4. Start Jupyter Notebook**

```bash
jupyter notebook
```

**5. Open the project notebook and execute the cells.**

## 📁 Project Structure

```text
Underwater-Image-Enhancement/
│
├── Underwater_Image_Enhancement_and_Restoration.ipynb
│
├── input_images/
│   └── underwater_images.jpg
│
├── enhanced_results/
│   ├── enhanced_image.png
│   └── experimental_results.csv
│
└── README.md
```

*Note: The input and output folders are created during execution. The filenames above illustrate the intended project organisation.*

## 🔮 Future Improvements

- Implement adaptive colour correction.
- Improve underwater haze removal.
- Test the system on the complete UIEB dataset.
- Compare results with other underwater enhancement algorithms.
- Introduce deep learning-based enhancement techniques.
- Improve colour restoration and natural image appearance.

## 👨‍💻 Project Information

**Project Title:** Underwater Image Enhancement and Restoration System

**Developed By:** Sujoy Kumar Mondal

**Roll Number:** 23010346195

**Project Guide:** Biswarup Yogi

**Academic Year:** 2026–2027

## 📚 References

1. Li et al., *An Underwater Image Enhancement Benchmark Dataset and Beyond*, IEEE Transactions on Image Processing, 2020.
2. Ancuti et al., *Enhancing Underwater Images and Videos by Fusion*, CVPR, 2012.
3. Yang and Sowmya, *An Underwater Color Image Quality Evaluation Metric*, IEEE Transactions on Image Processing, 2015.
4. Zuiderveld, *Contrast Limited Adaptive Histogram Equalization*, Graphics Gems IV, 1994.
5. Gonzalez and Woods, *Digital Image Processing*, 4th Edition, 2018.

---

⭐ If you find this project useful, consider giving the repository a star!