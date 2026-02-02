# Copilot Instructions for Biotech Oman

## Project Overview
- This is a Flask-based single-page web application for Biotech Oman, a healthcare services provider.
- The main entry point is `app.py`, which defines routes for `/`, `/about`, `/services`, and `/contact`, each rendering a corresponding HTML template.
- Static assets (CSS, JS, images) are served from the `static/` directory. Templates are in `templates/`.

## Key Files & Structure
- `app.py`: Flask app, all routes render templates. No database or API integration.
- `templates/`: Contains `index.html` (main page), plus `about.html`, `services.html`, `contact.html` (used by Flask routes).
- `static/CSS/style.css`: Main stylesheet, includes custom section backgrounds and a typing animation.
- `static/js folder/script.js`: Placeholder for JS; currently only logs a message.

## Patterns & Conventions
- All navigation is handled via anchor links and Flask routes. The main page (`index.html`) is a single-page layout with sections for Home, About, Services, and Contact.
- Section backgrounds are set via CSS IDs (`#home`, `#about`, etc.).
- Static files are referenced using Flask's `url_for('static', ...)` pattern in templates.
- No authentication, forms, or dynamic data.
- No custom build or test scripts; run with `python app.py`.
- Debug mode is enabled by default in `app.py`.

## Developer Workflow
- Start the server: `python app.py` (runs on Flask's built-in server, debug mode on).
- Edit HTML in `templates/`, CSS in `static/CSS/style.css`, and JS in `static/js folder/script.js`.
- No database migrations, package management, or test automation present.

## Integration Points
- No external APIs or databases are integrated.
- All content is static except for Flask's template rendering.

## Project-Specific Notes
- The `static/js folder/` directory name contains a space; reference as `'js folder'` in Flask's `url_for`.
- The navigation bar is fixed and uses smooth scrolling (see CSS).
- The project is minimal and intended for static informational purposes.

## Example: Adding a New Page
1. Add a new route in `app.py`:
   ```python
   @app.route("/newpage")
   def newpage():
       return render_template("newpage.html")
   ```
2. Create `templates/newpage.html`.
3. Add a link in the navigation bar in `index.html`.

---
For more details, see `app.py` and `templates/index.html`.
