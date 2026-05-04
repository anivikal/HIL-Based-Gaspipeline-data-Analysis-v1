
# HIL-Based Gas Pipeline Data Analysis (v1)

## 📌 Overview
This repository contains the foundational machine learning research and data analysis pipeline for **HIL (Hardware-in-the-Loop) Based Gas Pipeline Systems**. The primary objective of this project is to process complex, multi-variate pipeline datasets and deploy advanced deep learning architectures—including Convolutional Neural Networks (CNNs), Attention mechanisms, and Long Short-Term Memory (LSTM) networks—to model system behavior, detect anomalies, and perform predictive analysis in critical infrastructure environments.

## 📂 Repository Structure
The project is organized into Jupyter Notebooks categorized by their role in the data processing and modeling pipeline:

### 1. Data Aggregation & Preprocessing
*   **`gas_data_merging.ipynb`**: Handles the ingestion, cleaning, and merging of raw, disparate gas pipeline data streams into a unified, high-fidelity dataset suitable for time-series modeling.

### 2. Exploratory Data Analysis (EDA)
*   **`gas_pipeline_eda.ipynb`** / **`gaspipeline_eda.ipynb`**: Comprehensive exploratory notebooks dedicated to feature analysis, statistical distribution, correlation mapping, and identifying underlying patterns or anomalies within the HIL pipeline data prior to model training.

### 3. Model Architecture & Training
*   **`all_cnn_trials3.ipynb`**: Iterative training logs and architecture configurations for baseline Convolutional Neural Networks applied to the pipeline data.
*   **`Attention+cnn.ipynb`**: An advanced hybrid model integrating Attention mechanisms with CNNs to isolate and heavily weight critical temporal features within the pipeline sensor data.
*   **`ltsm_all.ipynb`**: Implementation of Long Short-Term Memory (LSTM) recurrent neural networks, specifically designed for robust time-series forecasting and sequential anomaly detection.

## 📊 Dataset Access
Due to the sensitive and specialized nature of the Industrial Control System (ICS) and HIL data utilized in this research, the dataset is not publicly hosted in this repository. 

**To request access to the data for academic or collaborative purposes, please contact the repository owner directly via email.** *(Insert your email address here)*

## 🚀 Getting Started

### Prerequisites
To run these notebooks locally, ensure you have a standard Python data science environment configured. Recommended dependencies include:
*   Python 3.8+
*   TensorFlow / Keras (or PyTorch, depending on your backend)
*   Pandas & NumPy
*   Matplotlib & Seaborn
*   Jupyter Notebook / JupyterLab

### Installation
1. Clone the repository:
   ```bash
   git clone [https://github.com/your-username/HIL-Based-Gaspipeline-data-Analysis-v1.git](https://github.com/your-username/HIL-Based-Gaspipeline-data-Analysis-v1.git)
   cd HIL-Based-Gaspipeline-data-Analysis-v1
   ```
2. Install required dependencies:
   ```bash
   pip install -r requirements.txt 
   ```
  

### Execution Pipeline
For optimal understanding, it is recommended to review the notebooks in the following sequence:
1. Data Merging (`gas_data_merging.ipynb`)
2. EDA (`gas_pipeline_eda.ipynb`)
3. Model Training (`ltsm_all.ipynb` or `Attention+cnn.ipynb`)

## 🤝 Contributing
Contributions, issues, and feature requests are welcome. Feel free to check the [issues page](../../issues) if you want to contribute.

## 📝 License
MIT

