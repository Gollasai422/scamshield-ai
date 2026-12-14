🛡️ ScamShield AI 

AI-Powered Scam and Phishing Message Detector :-

ScamShield AI helps users identify potentially suspicious messages, phishing attempts, and fraudulent job or internship offers using rule-based detection and AI-powered analysis.

🚀 Features :-

1.Rule-Based Detection: Checks messages for suspicious patterns and common scam indicators.

2.AI-Powered Analysis: Uses Groq AI to provide contextual analysis of potentially fraudulent messages.

3.Risk Score: Displays a risk score to help users assess suspicious messages.

4.Risk Indicators: Highlights urgency, requests for sensitive information, and potential phishing language.

5.Interactive Web Interface: Built with Streamlit for a simple, user-friendly experience.

Example Messages: Includes sample messages for testing different scenarios.

🧰 Technologies Used :-

1.Python

2.Streamlit

3.Groq API

4.Python-dotenv

5.Regular Expressions (Regex)

⚙️ Installation and Setup :-

1. Clone the repository

git clone https://github.com/YOUR-USERNAME/scamshield-ai.git
cd scamshield-ai

Replace YOUR-USERNAME with your GitHub username.

2. Create a virtual environment

python -m venv venv

Activate it on Windows PowerShell:

.\venv\Scripts\Activate.ps1

3. Install dependencies

pip install -r requirements.txt

4. Configure your Groq API key

Create a .env file in the project folder and add:

GROQ_API_KEY=your_actual_groq_api_key

Replace the placeholder with your own API key from Groq Console.

Security: Never commit your .env file or expose your API key publicly.

5. Run the application

streamlit run app.py

The application will open in your browser.

🧪 Example Use Cases :-

Detecting suspicious internship offers requesting registration fees.

Identifying messages asking users to share OTPs or banking details.

Highlighting urgent messages containing potentially malicious links.

Checking ordinary messages that may not contain suspicious indicators.

🔍 How It Works :-

1.The user enters a message.

2.The rule-based detector checks for suspicious patterns.

3.The application calculates an initial risk score.

4.Groq AI analyzes the message for additional context.

5.The application displays the findings to help the user make a more informed decision.

🌐 Deployment :-

This application can be deployed using Streamlit Community Cloud.

Configure GROQ_API_KEY in the app's Streamlit Secrets settings before using the deployed application.

⚠️ Disclaimer :-

ScamShield AI is an educational and awareness tool. Its results are indicative, not a guarantee that a message is safe or fraudulent. Always independently verify suspicious requests through official channels. Never share passwords, OTPs, PINs, or banking credentials with untrusted contacts.

👨‍💻 Author :-

Developed as an AI project for learning and cybersecurity awareness.

📄 License:-

No license has been specified yet. Contact the repository owner for permission before reusing or distributing this project.
