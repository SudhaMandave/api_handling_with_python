Here’s a **crisp, clear, and professional `README.md`** for your project, based strictly on the provided code.

---

Random User Fetcher (FreeAPI)

A simple Python script that fetches a random user from **FreeAPI** and displays the username and country.

Features

* Fetches a random user using FreeAPI
* Extracts and displays:

  * Username
  * Country
* Includes basic error handling

Requirements

* Python 3.7+
* `requests` library

Install dependencies using:

```bash
pip install requests
```

## 🚀 How It Works

1. Sends a GET request to the FreeAPI random user endpoint
2. Parses the JSON response
3. Extracts the username and country
4. Prints the result to the console

## 📂 Project Structure

```
.
├── main.py
└── README.md
```

## ▶️ Usage

Run the script using:

```bash
python main.py
```
Example Output

```
Username: cooluser123
Country: Canada
```

Error Handling

If the API request fails or returns invalid data, the program raises an exception and prints an error message.

API Used

* **FreeAPI Random User Endpoint**
  `https://api.freeapi.app/api/v1/public/randomusers/user/random`

License

This project is for educational purposes and open for learning and experimentation.