📩 SMS Spam Detection | Machine Learning & NLP

An end-to-end Machine Learning project that identifies whether an SMS message is Spam or Ham (Not Spam) using Natural Language Processing (NLP), TF-IDF feature extraction, and the Multinomial Naive Bayes classification algorithm.

The project is developed using Python and Streamlit, providing an interactive web application where users can enter a message and receive an instant prediction.

🚀 Project Overview

SMS Spam Detection is a text classification application designed to distinguish between legitimate messages and unwanted or fraudulent SMS messages.

The application uses NLP techniques to preprocess text data, TF-IDF to transform messages into numerical features, and a trained Multinomial Naive Bayes model to classify messages.

✨ Key Features

- Spam Classification: Identifies messages as Spam or Not Spam (Ham).
- Real-Time Prediction: Generates instant predictions for user-entered messages.
- Text Preprocessing: Performs text cleaning, tokenization, stopword removal, and stemming.
- TF-IDF Vectorization: Converts text messages into numerical feature representations.
- Machine Learning Model: Uses Multinomial Naive Bayes for text classification.
- Interactive Web Interface: Provides a simple and user-friendly Streamlit application.
- Model Persistence: Uses saved ".pkl" files to load the trained model and vectorizer.

🛠️ Technology Stack
```
Technology| Purpose
Python| Core programming language
Pandas| Data manipulation and analysis
NumPy| Numerical computations
Scikit-learn| Machine Learning algorithms
NLTK| Natural Language Processing
TF-IDF| Text feature extraction
Multinomial Naive Bayes| Classification algorithm
Streamlit| Web application development
Pickle| Model serialization
```
📂 Project Structure
```
Sms-Spam-Detection/
│
├── app.py
├── spam.ipynb
├── spam.csv
├── MultinomialNBModel.pkl
├── tfidfvectorizer.pkl
├── requirements.txt
├── .gitignore
├── .python-version
└── README.md
```
File Descriptions
```
File| Description
"app.py"| Main Streamlit application
"spam.ipynb"| Data analysis, preprocessing, and model training
"spam.csv"| SMS spam classification dataset
"MultinomialNBModel.pkl"| Trained Naive Bayes model
"tfidfvectorizer.pkl"| Saved TF-IDF vectorizer
"requirements.txt"| Project dependencies
".python-version"| Python version configuration
"README.md"| Project documentation
```
🧠 Machine Learning Workflow

The project follows a complete Machine Learning pipeline:

1. Data Collection: Load the SMS spam dataset.
2. Data Exploration: Analyze the dataset and understand the distribution of spam and legitimate messages.
3. Data Cleaning: Remove unnecessary characters, punctuation, and unwanted text.
4. Text Preprocessing: Convert text to lowercase, tokenize words, remove stopwords, and apply stemming.
5. Feature Extraction: Apply TF-IDF vectorization to convert text into numerical features.
6. Model Training: Train the Multinomial Naive Bayes classifier.
7. Model Serialization: Save the trained model and vectorizer using Pickle.
8. Prediction: Classify new SMS messages as Spam or Ham.
9. Deployment Interface: Integrate the trained model into a Streamlit application.

⚙️ Installation & Setup

Follow these steps to run the project on your local machine.

1. Clone the Repository
```
git clone https://github.com/aasifkhancse/Sms-Spam-Detection.git
```
2. Navigate to the Project Directory
```
cd Sms-Spam-Detection
```
3. Create a Virtual Environment (Recommended)
```
python -m venv venv
```
Activate the environment:

Windows:
```
venv\Scripts\activate
```
Linux / macOS:
```
source venv/bin/activate
```
4. Install Dependencies
```
pip install -r requirements.txt
```
5. Run the Application
```
streamlit run app.py
```
6. Access the Application

Open your browser and visit:
```
http://localhost:8501
```
💻 How to Use

1. Start the Streamlit application.
2. Enter or paste an SMS message into the input field.
3. Click the Check Message button.
4. The application processes the message using the trained NLP pipeline.
5. View the classification result: Spam or Not Spam (Ham).

📊 Model Information
```
Component| Description
Problem Type| Binary Text Classification
Learning Type| Supervised Machine Learning
Algorithm| Multinomial Naive Bayes
Feature Extraction| TF-IDF Vectorization
Preprocessing| Tokenization, Stopword Removal, Stemming
Input| SMS Text Message
Output| Spam / Ham
```
🔮 Future Enhancements

- Improve model performance using additional datasets.
- Compare multiple classification algorithms.
- Add model evaluation metrics such as Precision, Recall, F1-Score, and Confusion Matrix.
- Display prediction confidence scores.
- Develop an email spam detection module.
- Improve the user interface and user experience.
- Deploy the application using Streamlit Community Cloud.

👨‍💻 Author

Aasif Khan

Python Developer | Machine Learning Enthusiast | NLP

- GitHub:
  ```
  https://github.com/aasifkhancse
  ```
- Project Repository:
```
  https://github.com/aasifkhancse/Sms-Spam-Detection
```
📄 License

This project is licensed under the MIT License. You are free to use, modify, and distribute this project in accordance with the license terms.

---

⭐ If you find this project useful, consider giving it a star on GitHub!

Built with Python, Machine Learning, and Natural Language Processing.
