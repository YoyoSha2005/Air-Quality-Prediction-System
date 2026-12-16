Implementation
The application is implemented in a single Python file, main.py (see Appendix A). When the application starts, it loads the saved model, scaler and label encoder with joblib and reports whether loading succeeded. Streamlit's session state is used to remember the latest prediction across user interactions, which is needed because Streamlit re-runs the script every time the user clicks a button.
Six number-input fields accept the pollutant values. The pollutant fields accept only non-negative numbers, and temperature is limited to between -100 and 100 °C. When the Predict button is pressed, the application first checks that all fields have values. It then arranges the inputs into a NumPy array, transforms them with the saved scaler, obtains the model's prediction, converts it back into a category name with the label encoder and displays it in a success message.
The email module uses Python's smtplib and email.mime libraries to connect securely to Gmail's SMTP server using STARTTLS, log in with an app-specific password, and send a plain-text message containing the user's name, the predicted category and health tips. The Send Report button checks that a name and email address have been entered and that a prediction exists before sending, and it displays either a success or a failure message.


Deployment
The application can be run locally or deployed to the cloud. For local use, the following steps are required:
•	Step 1: Install Python 3 and create a project folder containing main.py and the three saved files: air_quality_model.pkl, scaler.pkl and label_encoder.pkl.
•	Step 2: Install the required libraries using the command: pip install streamlit scikit-learn numpy joblib.
•	Step 3: Configure the sender email address and app password as environment variables or in Streamlit's secrets file.
•	Step 4: Start the application with the command: streamlit run main.py.
•	Step 5: Open the local address shown in the terminal (usually http://localhost:8501) in a web browser.

For cloud deployment, the project folder is pushed to a GitHub repository together with a requirements.txt file listing the libraries. The repository is then connected to Streamlit Community Cloud, which installs the dependencies and publishes the application at a public web address. The email credentials are entered in the platform's secrets settings so that they never appear in the public code.
