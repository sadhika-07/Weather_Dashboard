# 🌦️ WeatherHub – Weather Dashboard

A modern and responsive **Weather Dashboard Web Application** developed using Python Flask, MySQL, and OpenWeather API.

WeatherHub allows users to search for cities, view real-time weather information, and manage their favourite cities through an interactive dashboard with a clean dark-themed user interface.

---

## 📌 Project Overview

WeatherHub is a web-based weather application designed to provide users with useful weather information for different cities.

The application integrates the OpenWeather API to retrieve live weather information and uses Flask as the backend framework to process requests and display weather data.

MySQL is used to store users' favourite cities, allowing them to manage and access their saved locations.

The project combines backend development, API integration, database management, and frontend design into one application.

---

## ✨ Features

- 🌍 **City Search:** Search for weather information by entering a city name.
- 🌡️ **Real-Time Weather:** Retrieve current weather information using OpenWeather API.
- ☁️ **Weather Conditions:** Display weather conditions and related information.
- ❤️ **Favourite Cities:** Save favourite cities for convenient access.
- 🗄️ **MySQL Integration:** Store and manage favourite city records.
- 🔐 **Duplicate Prevention:** Prevent duplicate favourite city and country entries.
- 🌙 **Dark-Themed Interface:** Modern dashboard with an attractive dark UI.
- 📱 **Responsive Design:** Bootstrap 5-based responsive layout.
- 🔄 **API Integration:** Retrieve external weather data dynamically.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| MySQL | Database management |
| OpenWeather API | Real-time weather data |
| HTML5 | Webpage structure |
| CSS3 | Custom styling |
| Bootstrap 5 | Responsive UI design |
| JavaScript | Frontend interactivity |
| Postman | API testing |
| python-dotenv | Environment variable management |

---

## 🏗️ Project Architecture

The application follows a Flask-based web architecture.

```text
Weather_Dashboard/
│
├── app.py
├── config.py
├── requirements.txt
├── .env
├── .gitignore
│
├── templates/
│   └── index.html
│
├── static/
│   ├── css/
│   ├── js/
│   └── img/
│       └── hero-night.jpg
│
└── README.md
```

*Note: This is a representative project structure. Update it if your actual folder organization differs.*

---

## ⚙️ Application Workflow

1. The user opens the WeatherHub application.
2. The user enters a city name in the search field.
3. Flask receives the city search request.
4. The backend communicates with the OpenWeather API.
5. Weather information is retrieved and processed.
6. The dashboard displays the corresponding weather details.
7. Users can save their favourite cities.
8. Favourite city information is stored in the MySQL database.
9. Users can access their saved favourite cities.

---

## 💻 Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/sadhika-07/Weather_Dashboard.git
```

### 2. Navigate to the Project Directory

```bash
cd Weather_Dashboard
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

For Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure Environment Variables

Create a `.env` file in the project root directory.

Add your configuration:

```env
OPENWEATHER_API_KEY=your_openweather_api_key
MYSQL_HOST=localhost
MYSQL_USER=your_mysql_username
MYSQL_PASSWORD=your_mysql_password
MYSQL_DB=weatherhub_db
```

Replace the placeholder values with your actual local configuration.

### 7. Configure MySQL Database

Start your MySQL server and create the database:

```sql
CREATE DATABASE weatherhub_db;
```

Ensure the required favourites table is created according to the application's database schema.

### 8. Run the Application

```bash
python app.py
```

### 9. Open in Browser

```text
http://127.0.0.1:5000
```

---

## 🗄️ Database

**Database Name:** `weatherhub_db`

The MySQL database stores favourite city information.

The favourites functionality supports:

- Saving favourite cities.
- Storing city and country information.
- Preventing duplicate city-country entries.
- Retrieving saved favourite cities.

---

## 🔑 API Integration

This project uses the **OpenWeather API** to retrieve weather information.

API Provider: [OpenWeather](https://openweathermap.org/api)

The application uses API responses to retrieve and display weather information for searched cities.

An API key is required to access the weather service.

---

## 🧪 Testing

Postman can be used to test backend API endpoints and verify application responses.

Testing areas include:

- Weather information retrieval.
- City search functionality.
- Favourite city operations.
- MySQL database connectivity.
- Duplicate favourite prevention.
- API error handling.

---

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Building web applications using Python Flask.
- Integrating third-party APIs.
- Working with real-time JSON API responses.
- Connecting Flask with MySQL databases.
- Managing environment variables securely.
- Designing responsive interfaces using Bootstrap 5.
- Testing application functionality using Postman.
- Understanding backend and frontend integration.

---

## 🚀 Future Enhancements

- Add
