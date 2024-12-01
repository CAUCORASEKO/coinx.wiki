# Technical Documentation

## Architecture
CoinX uses the MVC architecture:
- **Models**: Define database schema (e.g., `UserProfile`, `Payment`).
- **Views**: Handle user requests and responses.
- **Templates**: Render dynamic HTML pages.

## Security
- Encrypted API keys using `cryptography.fernet`.
- CSRF protection for all forms.
- Access control with `@login_required` and `@staff_member_required`.

## Key Files
- `models.py`: Database models.
- `views.py`: Logic for user registration, payments, and dashboards.
- `binance_utils.py`: Integration with Binance API.
