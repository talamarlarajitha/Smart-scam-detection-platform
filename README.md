# Smart Scam Detection Platform

A web application that detects spam and scam content in **text messages, images, PDF documents and videos**. It combines a Machine Learning model, OCR and a rule-based scam engine, and gives a clear **SPAM / NOT SPAM** result.

## Features
- Text scam detection using a trained ML model
- Image detection: extracts text from screenshots with OCR
- PDF detection: converts pages to images and reads them with OCR
- Video detection: samples frames and reads on-screen text
- Rule-based engine for urgent messages, guaranteed income, money claims and work-from-home offers
- Final result combines the ML prediction with the rule score
- Login, signup, logout and detection history for each user

## Tech Stack
| Layer | Technology |
|---|---|
| Backend | Python, Flask |
| ML | Scikit-learn (Logistic Regression), TF-IDF Vectorizer, Pickle |
| OCR | Tesseract OCR (pytesseract) |
| PDF | pdf2image |
| Video | OpenCV |
| Database | SQLite with SQLAlchemy |
| Frontend | HTML, CSS, Jinja2 templates |

## How It Works
1. The user uploads text, an image, a PDF or a video.
2. Text is pulled out directly, or with OCR for images, PDFs and video frames.
3. The text is converted with TF-IDF and passed to the Logistic Regression model.
4. The rule engine scores suspicious patterns and keywords.
5. Both results are combined into a final SPAM / NOT SPAM verdict, which is saved to the user's history.

## How to Run
```bash
git clone https://github.com/talamarlarajitha/Smart-scam-detection-platform.git
cd Smart-scam-detection-platform
pip install flask flask-sqlalchemy scikit-learn pytesseract pdf2image opencv-python pillow
python app.py
```
Then open http://127.0.0.1:5000 in your browser.

> Tesseract OCR and Poppler (for pdf2image) must be installed on your system.

## Future Improvements
- Deep learning models for better accuracy
- URL and phishing link checking
- Support for more languages

“My project is a Smart Scam Detection System developed using Python and Flask. The main purpose of this project is to detect spam and scam content from different formats such as text messages, images, PDF documents, and videos.
For text detection, I trained a Logistic Regression machine learning model using a spam dataset. I used TF-IDF Vectorization to convert text into numerical features. The dataset is divided into training and testing data, and after training, I save the model and vectorizer using Pickle.
For image detection, I use Tesseract OCR to extract text from screenshots or images, and then the extracted text is sent to the same ML model. For PDFs, I convert the pages into images using pdf2image and extract the text using OCR. For videos, I use OpenCV to extract selected frames and then use OCR to detect text from those frames.
Apart from machine learning, I also created a rule-based scam detection engine. It checks patterns such as urgent messages, guaranteed income, money-related claims, work-from-home offers, and other suspicious keywords. I combine the ML prediction and rule score to generate the final spam or not-spam result.
The application also has login, signup, logout, and detection history features. I use SQLite with SQLAlchemy to store user information and detection history. The frontend is developed using HTML, CSS, and Jinja2 templates. Overall, the project combines machine learning, OCR, web development, and database technologies to create one platform for detecting suspicious content.
## Languages Used
- **Python**: backend (Flask), machine learning, OCR and the rule engine
- **HTML**: page structure with Jinja2 templates
- **CSS**: styling and layout
- **SQL**: user data and detection history (SQLite via SQLAlchemy)
Author
**Talamarla Rajitha**, B.E. Computer Science.
