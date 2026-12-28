# Pulmonary Abnormality Detection — AI & REST API Backend

Django REST Framework backend serving a TensorFlow/Keras deep-learning model for detecting pulmonary abnormalities from chest X-ray images (**Graduation Project — Grade: A+**, October 6 University).

## Overview
Provides JWT-authenticated REST endpoints for user management, X-ray image upload and OpenCV preprocessing, automated lung disease classification (`lung_disease_model_final.h5`), and diagnostic statistics.

- **Front-End Repository:** [gradproject_frontend_Project](https://github.com/Mohammedgamal174/gradproject_frontend_Project)

## Architecture & Modules
- **`user`:** Custom email-based authentication and profile management using SimpleJWT.
- **`images`:** Image upload, OpenCV/Pillow preprocessing, model loading, and Keras/TensorFlow inference.
- **`stats`:** Aggregated diagnostic metrics and reporting endpoints.
- **API Documentation:** OpenAPI schema (`drf-spectacular` / `schema.yml`) and included Postman collection (`LungDxAPI.postman_collection.json`).

## Tech Stack
- Python, Django 5.2, Django REST Framework, SimpleJWT
- TensorFlow / Keras, OpenCV, NumPy, Pillow

## Getting Started

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```
