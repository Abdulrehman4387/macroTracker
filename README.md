# 🥗 MacroTracker — Django Food & Nutrition Tracker

A clean, modern web app built with **Django** that lets users log the food they eat and track their daily macronutrients — calories, protein, carbs, and fats — all in one place.

---

## 🖥️ What Does It Do?

MacroTracker is a personal nutrition logging tool. After logging in, users can:

- **Pick a food** from the available food list and mark it as consumed
- **See a live summary** of all macros (calories, protein, carbs, fats) eaten so far
- **Visualize** their macro breakdown in a chart
- **Delete** any logged entry if they made a mistake

Think of it like a lightweight version of MyFitnessPal — but one you built yourself from scratch.

---

## ✨ Features

- 🔐 **User Authentication** — each user only sees their own food log (powered by Django's built-in auth system)
- 🍎 **Food Database** — foods with full macro info (name, calories, carbs, protein, fats) managed via Django Admin
- ➕ **Log Food** — select a food and save it as "consumed" with one click
- 🗑️ **Delete Entry** — remove any logged food item with a confirmation step
- 📊 **Macro Chart** — visual breakdown of daily intake using Chart.js
- 🎨 **Luxe Dark UI** — sleek, modern interface built with Tailwind CSS (via CDN)
- ⚡ **No extra packages** — pure Django + SQLite, no setup headaches

---

## 🛠️ Tech Stack

| Layer      | Technology                         |
|------------|------------------------------------|
| Backend    | Python 3.12, Django 5.x            |
| Database   | SQLite (built-in, zero config)     |
| Frontend   | HTML5, Tailwind CSS (CDN), Chart.js|
| Auth       | Django built-in authentication     |
| Admin      | Django Admin Panel                 |

---

## 📁 Project Structure

```
mysite/
├── manage.py                    # Django's command-line tool
├── db.sqlite3                   # SQLite database
│
├── mysite/                      # Project configuration
│   ├── settings.py              # Project settings
│   ├── urls.py                  # Root URL routing
│   ├── wsgi.py
│   └── asgi.py
│
└── myapp/                       # Main application
    ├── models.py                # Food & Consume models
    ├── views.py                 # Index & delete views
    ├── urls.py                  # App-level URLs
    ├── admin.py                 # Admin registrations
    ├── migrations/              # Database migrations
    └── templates/
        └── myapp/
            ├── modern-index.html   # Main tracker UI
            └── delete.html         # Delete confirmation page
```

---

## 🗄️ Data Models

### `Food`
Stores the nutritional info for each food item.

| Field      | Type     | Description               |
|------------|----------|---------------------------|
| `name`     | CharField | Name of the food (e.g. "Banana") |
| `carbs`    | FloatField | Carbohydrates in grams   |
| `protein`  | FloatField | Protein in grams         |
| `fats`     | FloatField | Fat in grams             |
| `calories` | IntegerField | Total calories          |

### `Consume`
Records which user ate which food.

| Field           | Type        | Description                        |
|-----------------|-------------|------------------------------------|
| `user`          | ForeignKey  | Links to Django's built-in User    |
| `food_consumed` | ForeignKey  | Links to a Food item               |

---

## 🚀 Getting Started (Run Locally)

Follow these steps to run the project on your own machine.

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/macrotracker.git
cd macrotracker/mysite
```

### 2. Create and activate a virtual environment

```bash
# Create virtual environment
python3 -m venv venv

# Activate it (Mac/Linux)
source venv/bin/activate

# Activate it (Windows)
venv\Scripts\activate
```

### 3. Install Django

```bash
pip install django
```

### 4. Apply database migrations

```bash
python manage.py migrate
```

### 5. Create an admin superuser

```bash
python manage.py createsuperuser
```

Follow the prompts to set a username, email, and password.

### 6. Add some food data via Admin

```bash
python manage.py runserver
```

Then go to: [http://127.0.0.1:8000/admin](http://127.0.0.1:8000/admin)

Log in with your superuser and add some `Food` items (e.g. Chicken Breast, Rice, Banana, etc.) with their macro values.

### 7. Open the app

Visit: [http://127.0.0.1:8000](http://127.0.0.1:8000)

Log in and start tracking your macros! ✅

---

## 🔑 Admin Panel

The Django Admin panel is used to manage the food database. As an admin, you can:

- Add new food items with their macro info
- View all users' consumption records
- Edit or delete any entry

Access it at `/admin/` after running the server.

---

## 🔮 Future Improvements

Here are some features that could be added to make this app even better:

- [ ] User registration page (currently only admin can create users)
- [ ] Daily calorie goal setting per user
- [ ] Meal categories (Breakfast, Lunch, Dinner, Snacks)
- [ ] Date-based filtering (see macros for a specific day)
- [ ] Serving size / quantity input (currently just logs one serving)
- [ ] Custom food entry by users (not just admin)
- [ ] Weekly progress summary
- [ ] REST API with Django REST Framework
- [ ] Mobile-friendly PWA

---

## 📸 Screenshots

> *(Add screenshots here after taking them)*

| Main Tracker | Delete Confirmation |
|---|---|
| ![Main UI](screenshots/main.png) | ![Delete UI](screenshots/delete.png) |

---

## 🧑‍💻 Author

Built by **[Abdulrehmanimdad]** as a Django learning project.

- GitHub: [@Abdulrehman4387](https://github.com/Abdulrehman4387)

---

## 📄 License

This project is open source.

---

> 💡 **Note for developers:** The `SECRET_KEY` in `settings.py` is currently hardcoded. Before deploying to production, move it to an environment variable using `python-decouple` or `django-environ`.
