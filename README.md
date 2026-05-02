# MA Project

A Django-based web application featuring a Train Delay Query system and a 2048 game.

## Features

- **Train Delay Query**: Search for train schedules and delay information (simulated with random data for demonstration).
- **2048 Game**: A fully functional web-based version of the popular 2048 puzzle game.
- **Admin Interface**: Manage train data, stations, and memberships through the Django admin panel.

## Project Structure

- `ma/`: Project configuration, settings, and root URL routing.
- `trains/`: Application for train delay queries, including models for trains, stations, and schedules.
- `t2048/`: Application hosting the 2048 game.
- `static/`: Global static assets including CSS, JavaScript, and images.
- `templates/`: Global HTML templates.

## Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd ma-project
   ```

2. **Set up a virtual environment** (optional but recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   The project has been updated to be compatible with **Django 4.2+** and **Python 3.12+**.
   ```bash
   pip install django==4.2.19
   ```

4. **Apply migrations**:
   ```bash
   python manage.py migrate
   ```

## Usage

1. **Run the development server**:
   ```bash
   python manage.py runserver
   ```

2. **Access the applications**:
   - **2048 Game**: `http://localhost:8000/`
   - **Train Delay Query**: `http://localhost:8000/trains/`
   - **Admin Panel**: `http://localhost:8000/admin/`

## Technologies Used

- **Backend**: Django 4.2 (Python)
- **Database**: SQLite3
- **Frontend**: Bootstrap, jQuery, Chart.js
- **Game Logic**: HTML5, CSS3, JavaScript
