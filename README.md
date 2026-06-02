# BookIt

BookIt is a Python Flask web application for booking appointments with separate signup, login, user, admin, and booking routes.

## Structure

- `backend/` - Flask application with MongoDB storage
  - `templates/` - HTML views for pages
  - `static/` - Tailwind CSS + GSAP static assets

## Development

1. Copy `backend/.env.example` to `backend/.env`.
2. Install dependencies:
   - `python -m pip install -r backend/requirements.txt`
3. Run the application:
   - `python backend/app.py`
4. Open `http://127.0.0.1:5000` in your browser.

## Deployment

- Deploy `backend/` as a Python service on Render, Heroku, or a similar provider.
- MongoDB can be hosted on MongoDB Atlas or a self-managed server.
- The Flask app serves server-rendered HTML and static assets.

## Notes

- Tailwind is loaded via CDN for styling.
- GSAP is loaded via CDN for simple page animations.
- An admin account is created automatically on first run using the values in `.env`.
