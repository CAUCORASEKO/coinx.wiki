# Welcome to the CoinX Wiki!

## About CoinX
CoinX is a Django-based application designed to manage users, subscriptions, and cryptocurrency payments. Key features include:
- **User Management**: Registration, login, and API key management.
- **Subscription Plans**: Monthly, quarterly, and yearly plans.
- **Payments**: Cryptocurrency payments via CoinPayments integration.
- **Integrations**: Binance API for real-time trading data and CoinPayments API for transactions.
- **Admin Panel**: User management tools for administrators.

## Key Sections
- [User Guide](./EN/User-Guide)
- [Technical Documentation](./EN/Technical-Documentation)
- [Integrations](./EN/Integrations)
- [FAQ](./EN/FAQ)


# User Guide

## Registering an Account
To create a new account:
1. Go to the [Registration Page](./EN/Register).
2. Enter your personal details and API keys.
3. Submit the form and confirm your email.

## Logging In
- Use the [Login Page](./EN/Login) to access your account.
- Forgot your password? Use the password reset link.

## Admin Panel
- Admins can view and manage users.
- Toggle user status (active/inactive) or delete accounts.

## Payments
- Select a subscription plan.
- Follow the instructions to send the payment.
- Ensure you send the exact amount to the specified wallet address.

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

