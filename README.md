# Healthcare System - Django Application

A Django web application for user registration and login with different user types (Patient and Doctor). Users can sign up, login, and access their respective dashboards.

## Features

- **User Types**: Support for Patient and Doctor accounts
- **Registration Form**: Complete signup form with all required fields
- **Password Validation**: Password confirmation matching
- **Profile Pictures**: Upload and display profile pictures
- **Address Management**: Complete address information storage
- **Dashboard**: Personalized dashboards for each user type
- **Responsive Design**: Modern, mobile-friendly interface

## Required Fields

### Signup Form Fields:
- First Name
- Last Name
- Profile Picture (optional)
- Username
- Email ID
- Password
- Confirm Password
- Address (Line 1, City, State, Pincode)
- User Type (Patient/Doctor)

## Setup Instructions

1. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Run Migrations**:
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

3. **Create Superuser** (optional):
   ```bash
   python manage.py createsuperuser
   ```

4. **Run Development Server**:
   ```bash
   python manage.py runserver
   ```

5. **Access the Application**:
   - Open your browser and go to `http://127.0.0.1:8000/`
   - Sign up as a Patient or Doctor
   - Login to access your dashboard

## Project Structure

```
healthcare_system/
├── accounts/                 # Main app for user management
│   ├── models.py            # Custom User model
│   ├── forms.py             # Registration and login forms
│   ├── views.py             # View functions
│   ├── urls.py              # URL patterns
│   └── admin.py             # Admin configuration
├── templates/               # HTML templates
│   ├── base.html           # Base template
│   └── accounts/           # App-specific templates
├── static/                 # Static files (CSS, JS, Images)
├── media/                  # User uploaded files
└── manage.py              # Django management script
```

## User Types

### Patient Dashboard
- Personal information display
- Address information
- Patient-specific features (appointments, medical records, find doctors)

### Doctor Dashboard
- Personal information display
- Address information
- Doctor-specific features (patient management, schedule, analytics)

## Security Features

- Password validation and confirmation
- Email uniqueness validation
- Secure file uploads for profile pictures
- CSRF protection
- User authentication and authorization

## Technologies Used

- Django 4.2.7
- Python 3.x
- Bootstrap 5.1.3
- Font Awesome 6.0.0
- Pillow (for image handling)
- SQLite (default database)

## Admin Panel

Access the Django admin panel at `/admin/` to manage users, view registrations, and perform administrative tasks.
