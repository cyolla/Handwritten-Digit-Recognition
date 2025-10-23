Handwritten Digit Recognition using Convolutional Neural Network (CNN)

🧠 Project Aim:

To develop a machine learning model that can automatically recognize and classify handwritten digits (0–9) from images — just like how a human reads numbers.

💡 Use / Purpose of the Project:
Area	Description
🏦 Banking and Finance	Used in cheque digit recognition — automatically reading handwritten amounts or account numbers.
🧾 Postal and Courier Systems	To read handwritten postal codes (PIN/ZIP codes) on mail envelopes.
🧮 Education / Exams	Automatically grading answer sheets with handwritten numeric answers.
🧠 AI Research and Learning	Serves as a benchmark project for understanding CNNs, image preprocessing, and computer vision.
🧑‍💻 AI/ML Career Portfolio	A great beginner-to-intermediate project to show in resumes and interviews as proof of practical deep learning skills.
⚙️ What It Demonstrates (Concepts & Skills):

This project demonstrates key Artificial Intelligence and Machine Learning concepts:

Concept	Description
🧩 Deep Learning (CNN)	You build and train a Convolutional Neural Network to identify image patterns.
🧮 Image Preprocessing	Scaling, reshaping, and converting images to tensors for model training.
📊 Model Evaluation	Shows accuracy per epoch, loss curves, and confusion matrix to measure performance.
🧠 Supervised Learning	Uses labeled data (images with known digits) to learn mapping from pixels → digit labels.
🌐 Flask Web Integration	Deploys your trained model into a real-time web app that can make live predictions.
🧰 Model Saving/Loading	Demonstrates how to persist trained models (.h5 format) for future use.
🧾 Input and Output Summary
Stage	Input	Output
🧠 Model Training	60,000 handwritten digit images (MNIST dataset)	Trained CNN model (mnist_cnn.h5)
💻 Flask Web App	Uploaded image (digit.png / JPG)	Predicted digit (0–9) with confidence score
📈 Evaluation	Test dataset	Accuracy, loss graphs, confusion matrix
📊 Sample Output

Example console output during training:

Epoch 10/10
loss: 0.0325 - accuracy: 0.9915 - val_loss: 0.0412 - val_accuracy: 0.9879


✅ Final Accuracy: ~98–99%
✅ Confusion Matrix: Visualizes correct vs misclassified digits
