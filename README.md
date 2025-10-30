# LeafNet-Deep-Learning-for-Plant-Disease-Recognition
LeafNet is a deep learning framework developed for detecting and classifying plant diseases from leaf images

Implementation Instructions
________________


Step 1: Project Setup and Dependencies
You first need to prepare your environment by installing the necessary tools and libraries 
* Install/Update Tools: Ensure you have Git and a working Python environment. You should also upgrade your package installer
   * pip install --upgrade pip
* Install Libraries: The project uses key libraries including Streamlit (for the web interface) and TensorFlow (for the machine learning model). You would typically install all dependencies using a requirements.txt file
Step 2: Obtain Project Files
You must have the project's source code and the necessary trained model 
* Source Code: Obtain the Python files, which include the main application file (app.py) and any utility files (e.g., for image processing).
* Trained Model: The core of the detection system is a pre-trained expert model (referred to as a DS-Net model and an ensemble model) . Crucially, the video notes that the model file may be large and was not immediately available with the code repository at the time of the recording, so you must ensure you have the required model file(s) before proceeding.
Step 3: Application Structure (Conceptual)
The project uses two main conceptual parts to function:
* app.py (Main Application): This file imports libraries (Streamlit, TensorFlow, and utility functions) and is responsible for
   * Loading the model and its weights
   * Creating the simple Streamlit user interface (UI) to upload pictures
   * Calling the prediction logic and displaying the final result (e.g., "Plant is healthy" or "Plant has been scrubbed") 
* Utility Files: These contain functions to handle the input data, including:
   * Image Pre-processing: Cleaning and resizing the uploaded image to the dimensions required by the model 
   * Prediction Class: The logic to feed the pre-processed image into the loaded model and generate the final prediction
Step 4: Run the Application
Once you have the code and the model, you can launch the web application from your terminal 
1. Navigate: Use the cd command to move into the directory where you have saved the project files 
2. Execute: Run the Streamlit application by specifying the main file:
3. Access: The command will generate a local URL and automatically open the simple Streamlit interface in your web browser
Step 5: Using the Disease Detector
1. Upload: In the web interface, use the upload function to select a picture of a plant leaf . The application supports PNG and JPG file formats.
2. Predict: The application loads the model and calculates the prediction, displaying the disease type and the prediction confidence percentage (e.g., "Plant has been scrubbed with 100% protection")