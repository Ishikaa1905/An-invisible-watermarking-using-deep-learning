# 🧠 An Invisible Watermarking Using Deep Learning Method

## 📘 Overview
This project implements a **deep learning–based digital watermarking system** using the **ResNet (Residual Network)** architecture.  
The model embeds and extracts watermarks invisibly in digital images while maintaining image quality and robustness against distortions such as compression, noise, and cropping.  

Two neural networks are used:
- **Embedder** – hides the watermark within the cover image.  
- **Extractor** – retrieves the watermark from the embedded image.  

The system provides a **Flask web interface** that enables users to upload images, embed/extract watermarks, and view the results interactively.

---

## 🎯 Objectives
- Develop a **ResNet-based** digital watermarking framework for embedding and extraction.  
- Apply **Optuna** for hyperparameter optimization to improve performance.  
- Use combined **BCE**, **MSE**, and **SSIM** losses to balance robustness and imperceptibility.  
- Evaluate performance using **PSNR**, **SSIM**, and **BER** metrics.  
- Provide an intuitive **Flask-based UI** for real-time interaction.

---

## 🧩 System Architecture
### Components
1. **Frontend (Flask UI)** – allows image upload, embedding, and extraction.  
2. **Backend (ResNet + PyTorch)** – performs watermark embedding and extraction.  
3. **Storage** – maintains mapping and output images in local folders.  

---

## 🧠 Technologies Used
| Category | Tools / Frameworks |
|-----------|--------------------|
| **Programming Language** | Python 3.8+ |
| **Deep Learning** | PyTorch, ResNet |
| **Optimization** | Optuna |
| **Web Framework** | Flask |
| **Image Processing** | OpenCV, NumPy |
| **Visualization** | Matplotlib |
| **Frontend** | HTML, CSS |

---

## 🧰 Requirements
### Software
- Python 3.8 or newer  
- Flask, PyTorch, OpenCV, NumPy, Optuna, Matplotlib  
- Visual Studio Code (recommended)

### Hardware
- Minimum – Intel i5 CPU, 8 GB RAM  
- Recommended – NVIDIA GPU (CUDA enabled), 16 GB RAM+

---

## ⚙️ Setup & Execution

Follow these steps carefully to run the project locally 👇

### 🧩 Step 1 — Open in VS Code
- Launch **Visual Studio Code**  
- Click **File → Open Folder**  
- Select your project folder

### 🧩 Step 2 — Open Terminal

### 🧩 Step 3 — Clone the Repository

- git clone https://github.com/<your-username>/An-Invisible-Watermarking.git

🧩 Step 4 — Switch to Command Prompt (if needed)

If you get execution-policy errors in PowerShell, switch to Command Prompt.

🧩 Step 5 — Navigate to the Project Folder

- cd "An-Invisible-Watermarking"

🧩 Step 6 — Create a Virtual Environment

- python -m venv venv

🧩 Step 7 — Activate the Environment

- PowerShell:
.\venv\Scripts\Activate.ps1
- Command Prompt:
venv\Scripts\activate

(Optional) Upgrade pip:
python -m pip install --upgrade pip

🧩 Step 8 — Install Dependencies
- pip install -r requirements.txt

🧩 Step 9 — Run the Flask App
- python app.py

```Now open your browser and visit```
---

## 🌐 Web Interface Preview

Upload your **cover image** and **watermark image**, click **Embed**, then **Extract** to visualize results.

<img width="550" height="751" alt="image" src="https://github.com/user-attachments/assets/9700ad8c-3df2-4561-838a-dc5b5c5c18dc" />

---

## 🧪 Evaluation Metrics

| Metric | Description | Ideal Value |
|---------|--------------|-------------|
| **PSNR** | Visual similarity between original & watermarked image | High |
| **SSIM** | Structural similarity index | ≈ 1 |
| **BER** | Bit Error Rate for extracted watermark | Low |

---

## 🖼️ Example Outputs

| Cover Image | Watermark | Embedded Image | Extracted Watermark |
|--------------|------------|----------------|---------------------|

---

## 🚀 Future Enhancements

- Add **video watermarking** capability  
- Improve **robustness** to rotation & compression  
- Enable **real-time** dynamic watermarking  
- Integrate **blockchain** for copyright tracking  

---

## 🪪 License

This project is distributed under the **MIT License** — free for educational and research use.

---

⭐ **If you found this project useful, give it a star on GitHub!**
