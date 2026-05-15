# Flight Booking Simulator with Dynamic Pricing

A comprehensive full-stack application simulating a flight booking system with dynamic pricing. Built using **FastAPI**, **PostgreSQL**, and **React**, this project offers real-time flight booking capabilities with dynamic pricing influenced by demand, seasonality, and other factors. Key features include user authentication, flight search, booking management, and a responsive frontend.

---

## Project Overview
This project provides a realistic simulation of a flight booking system. Users can:
- Search for available flights
- Book seats for passengers
- View dynamic pricing based on availability and time
- Manage passenger and booking information

---

## Backend Features
The backend, developed with **FastAPI**, offers the following functionalities:

### Flights
- Add, view, and manage flight details
- Track seat availability and total capacity
- Store airline information, departure/arrival details, and base fares

### Passengers
- Register passengers with full details (name, contact, email, city)
- Retrieve passenger information

### Bookings
- Book flights for passengers
- Automatically apply dynamic pricing
- Track booking status and dates

### Dynamic Pricing
- Prices increase as seat availability decreases
- Adjust pricing based on proximity to departure
- Incorporate simulated demand factors to influence pricing

---

## Technology Stack
- **Python 3.13**: Core programming language
- **FastAPI**: High-performance backend framework
- **PostgreSQL**: Robust relational database
- **psycopg2**: PostgreSQL adapter for Python
- **uvicorn**: ASGI server for FastAPI
- **anyio**: Concurrency library for FastAPI
- **Pydantic**: Data validation and parsing

---

## Frontend Features
The frontend, built with **React**, provides a seamless and responsive user experience. Key features include:
- Intuitive flight search and booking interface
- Real-time updates on pricing and availability
- Mobile-friendly design for accessibility

---

## Installation and Setup

### Prerequisites
Ensure the following are installed on your system:
- **Python 3.13**
- **Node.js** (for the frontend)
- **PostgreSQL**

### Backend Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/your-repo/Flight-Booking-Simulator-With-Dynamic-Pricing.git
   ```
2. Navigate to the backend directory:
   ```bash
   cd backend
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Set up the database:
   - Create a PostgreSQL database using the schema provided in `db/db_schema.sql`.
   - Update `db_config.py` with your database credentials.
5. Run the backend server:
   ```bash
   uvicorn backend:app --reload
   ```

### Frontend Setup
1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```

---

## Contributing
Contributions are welcome! Please fork the repository and submit a pull request with your changes. Ensure your code adheres to the project's coding standards.

---

## License
This project is licensed under the MIT License. See the [LICENSE.txt](LICENSE.txt) file for details.

---

## Acknowledgments
Special thanks to the open-source community for providing the tools and frameworks that made this project possible.



