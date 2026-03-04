Job Search Automation using SerpAPI (Python)

This project is a Python-based job search tool that fetches real-time job listings using the SerpAPI Google Jobs engine.

It allows users to enter a job role and location, then automatically retrieves multiple job postings with company name, title, location, description, and apply link.

🚀 Features

Search jobs by role and location

Fetch up to 50 job results

Handles pagination automatically

Displays company name, job title, description, and apply link

Error handling for missing API key or no results

🛠️ Technologies Used

Python

SerpAPI

Google Jobs Engine

JSON handling

📦 Installation & Setup
1️⃣ Install Required Libraries
pip install google-search-results
2️⃣ Get Your SerpAPI Key

Create an account at https://serpapi.com

Copy your API key

3️⃣ Add API Key

Replace this line:

SERPAPI_API_KEY = userdata.get('SERPAPI_API_KEY')

With:

SERPAPI_API_KEY = "YOUR_API_KEY_HERE"

Or set it as an environment variable for better security.

▶️ How to Run

Run the script:

python job_search.py

Then enter:

Enter job role: Frontend Developer
Enter location: Pakistan

The script will display available job listings in the terminal.
