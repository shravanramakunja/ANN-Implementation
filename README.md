# Customer Churn Prediction

This project is a web application that predicts the probability of a customer churning from a bank. It is built using Streamlit and a deep learning model created with TensorFlow/Keras.

##  Overview

The application provides an interactive user interface where you can input various customer attributes. Based on these inputs, the model predicts whether the customer is likely to churn and provides a churn probability score.

##  Features

-   **Interactive UI**: A simple and user-friendly web interface built with Streamlit.
-   **Real-time Predictions**: Get instant churn predictions as you adjust the input features.
-   **Deep Learning Model**: Utilizes a pre-trained TensorFlow/Keras model for accurate predictions.
-   **Data Preprocessing**: Includes pre-fitted encoders and scalers to process user input for the model.

## 📂 Project Structure

The project is organized as follows:

```
.
├── app.py                    # Main Streamlit application file
├── model.h5                  # Trained Keras model
├── label_encoder_gender.pkl  # Saved LabelEncoder for Gender
├── onehot_encoder_geo.pkl    # Saved OneHotEncoder for Geography
├── scaler.pkl                # Saved StandardScaler
├── requirements.txt          # Python dependencies
└── README.md                 # This file
```

##  Requirements

The project requires the Python libraries listed in the `requirements.txt` file.

-   streamlit
-   tensorflow
-   pandas
-   numpy
-   scikit-learn

##  Setup and Usage

Follow these steps to get the application running on your local machine.

### 1. Clone the repository

```bash
git clone <repository-url>
cd Deeprproject
```

### 2. Create and activate a virtual environment (recommended)

**On Windows:**
```bash
python -m venv tfenv
tfenv\Scripts\activate
```

**On macOS/Linux:**
```bash
python3 -m venv tfenv
source tfenv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit application

```bash
streamlit run app.py
```

After running the command, Streamlit will provide a local URL (usually `http://localhost:8501`) that you can open in your web browser to use the application.