# Clinical Decision Support System (CDSS)

The **Clinical Decision Support System (CDSS)** is an intelligent, symptom-based healthcare assistant designed to assist users in identifying possible diseases, recommended diagnostic tests, treatments, safety precautions, and nearby specialist information.

This project demonstrates how machine learning, rule-based reasoning, and an interactive UI can be combined to assist early-stage clinical decision making.

---

## Overview

This CDSS analyzes symptoms provided by the user and predicts the most probable disease using a trained **Recurrent Neural Network (RNN)** model.  
Alongside predictions, the system provides:

- Symptom descriptions  
- Recommended diagnostic tests  
- Available treatments or medications  
- Safety precautions  
- Suggested specialists  

The system is built using a clean and modular **Streamlit UI** for smooth user interaction.

---

## Features

### 1. Symptom-Based Disease Prediction
The system accepts multiple symptoms and processes them through the trained RNN model to output the predicted disease.

### 2. Interactive Streamlit Dashboard
A modern, easy-to-use interface built with:
- streamlit  
- streamlit-option-menu  

### 3. Dynamic Information Tabs
After prediction, the following information is displayed:
- Key symptoms of the predicted disease  
- Tests & diagnosis recommendations  
- Available treatment options  
- Precautionary measures  
- Specialist contact suggestions  

### 4. Analytics & Visualizations
The project includes:
- Disease distribution plots  
- Symptom-frequency charts  
- Model performance plots  

### 5. Real-Time Feedback Storage
User feedback is stored to continuously improve model performance.

---

## Tech Stack

**Languages & Frameworks**
- Python
- Streamlit

**Machine Learning**
- TensorFlow/Keras
- RNN (H5 Model)
- scikit-learn
- Pandas, NumPy

**Visualization**
- Seaborn
- Matplotlib

**Data**
- `features.csv`  
- `classes.csv`  
- `symbipredict_2022.csv`  
- `feedback.csv`  

---

## Project Structure

```
Clinical-Decision-Support-System/
│── README.md
│── CDSS/
│   │── app.py                # Main Streamlit application
│   │── about_cdss.py         # About page
│   │── home_page.py          # Home UI
│   │── cdss_training_code.py # ML Model training code
│   │── data/
│   │   ├── features.csv
│   │   ├── classes.csv
│   │   ├── feedback.csv
│   │   └── symbipredict_2022.csv
│   │── images/
│   │   ├── architecture.png
│   │   ├── disease_prediction.png
│   │   ├── analytics_dashboard.png
│   │   └── workflow.png
│   │── model/
│   │       └── CDSS_RNN.h5   # Trained model
```

---

## How It Works

### 1. Data Preparation
- Symptom data, disease classes, and additional metadata are loaded.
- Features are encoded using one-hot encoding.
- Data is normalized for RNN processing.

### 2. Model Architecture
The RNN model uses:
- Embedding Layer  
- SimpleRNN layers  
- Dense layers  

It is trained to map symptom vectors → disease labels.

### 3. Streamlit App Workflow
User selects symptoms → system preprocesses input → model predicts disease → UI displays detailed information.

---

## Running the Application

### 1. Install Dependencies
```
pip install -r requirements.txt
```

### 2. Navigate to the App Directory
```
cd CDSS
```

### 3. Run the Streamlit Application
```
streamlit run app.py
```

The application will open in your browser at:
```
http://localhost:8501
```

---

## Training the Model

To retrain the RNN model, run:
```
python cdss_training_code.py
```

This generates a new:
```
model/CDSS_RNN.h5
```

---

## Screenshots

### System Workflow
![Workflow](CDSS/images/workflow.png)

### Disease Prediction Output
![Prediction](CDSS/images/disease_prediction.png)

### Analytics Dashboard
![Analytics](CDSS/images/analytics_dashboard.png)

---

## Future Enhancements

- Add multi-disease probability ranking  
- Integrate real hospital datasets (FHIR/HL7)  
- Implement hybrid rule-based + ML decision model  
- Add patient history and risk-factor module  
- Deploy using Docker / Cloud  
- Add explainable AI (LIME/SHAP)  
- Incorporate real-time symptom updates  

---

## Disclaimer

This CDSS is intended **only for educational and research purposes**.  
It is **not a replacement for professional medical diagnosis**.

---



