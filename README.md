Quote Generator with History

Project Overview

Quote Generator with History is a web application developed using Python Flask, SQLite, HTML, CSS, and JavaScript.

The application fetches random quotes from an external API, displays them on the webpage, and stores every unique quote in an SQLite database.

Users can view the latest quote and the last 10 saved quotes without reloading the webpage.

Features

- Fetch random quotes from an external API.
- Display quotes and their authors.
- Save quote history in SQLite.
- Prevent duplicate quote entries.
- Display the latest 10 quotes.
- Store quote text, author, and fetched date.
- Handle API failures with friendly error messages.
- Use request timeouts to prevent long waiting.
- Preserve quote history after server restart.

Technologies Used

- Python
- Flask
- SQLite
- HTML5
- CSS3
- JavaScript
- Requests Library
- Fetch API
- DummyJSON Quotes API

Project Structure

Quote-Generator-with-History/
│
├── app.py
├── mock_quotes_api.py
├── requirements.txt
├── README.md
├── api_notes.md
├── no_duplicates.md
├── timeouts_and_errors.md
├── test_plan.md
│
├── templates/
│   └── index.html
│
└── static/
    ├── app.js
    └── style.css

Installation and Setup

Step 1: Clone the Repository

git clone https://github.com/YOUR-USERNAME/Quote-Generator-with-History.git

Step 2: Open the Project Folder

cd Quote-Generator-with-History

Step 3: Install Dependencies

pip install -r requirements.txt

Step 4: Run the Application

python app.py

Step 5: Open in Browser

http://127.0.0.1:5000

API Endpoints

Method| Endpoint| Description
GET| "/"| Displays the application
GET| "/api/quote"| Fetches and saves a new quote
GET| "/api/history"| Returns the latest 10 quotes

Database

SQLite is used to store quote history.

The database contains:

- ID
- Quote Text
- Author
- Fetched At

A UNIQUE constraint prevents duplicate quotes from being stored.

Error Handling

The application handles:

- API connection failures.
- API timeouts.
- Invalid JSON responses.
- Missing quote information.

Friendly error messages are displayed without crashing the application.

Testing

The project includes a practice API for testing different situations.

python mock_quotes_api.py

Additional testing modes:

python mock_quotes_api.py --fail
python mock_quotes_api.py --slow
python mock_quotes_api.py --repeat
python mock_quotes_api.py --bad-json

Refer to "test_plan.md" for detailed testing instructions.

Screenshot

Add your actual application screenshot here:

![Quote Generator](screenshots/quote-generator.png)

Author

Santhosh C.

Biomedical Engineering Student

Project Purpose

This project was developed as part of an internship task to gain practical knowledge of Python backend development, external API integration, database management, and error handling.
