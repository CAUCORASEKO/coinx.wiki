# FAQ (Frequently Asked Questions)

## General Questions
### What is CoinX?
CoinX is a Django-based application that automates trading operations and manages cryptocurrency payments through integrations with Binance and CoinPayments APIs.

### Who can use CoinX?
CoinX is designed for individual users and administrators. Users can manage their API keys, view balances, and pay for subscriptions. Administrators can manage user accounts and subscriptions.

---

## User Questions
### How do I create an account?
1. Go to the [registration page](./EN/User-Guide#registering-an-account).
2. Fill in your personal details, including API keys.
3. Confirm your email address.

### I forgot my password. What should I do?
- Use the "Forgot Password" link on the [login page](./EN/User-Guide#logging-in) to reset your password.

### How do I update my API keys?
1. Navigate to the [Update API Keys page](./EN/User-Guide#api-key-management).
2. Enter your new API keys and save.

### Why do I need to provide API keys?
API keys are required to fetch your Binance trading data, such as account balances and open orders. Your API keys are encrypted for security.

---

## Payment Questions
### How do I make a payment?
1. Select a subscription plan on the [Payment page](./EN/User-Guide#payments).
2. Follow the instructions to send the exact amount to the specified address.

### What happens if I send the wrong amount?
If the amount is incorrect, the payment might not be processed. Contact support for assistance.

### How long does it take for my payment to be confirmed?
Payment confirmation times depend on the cryptocurrency network. Typically, confirmations take a few minutes, but some networks may require more time.

### What is a memo, and why is it required for some payments?
A memo is additional information required by certain cryptocurrency networks (e.g., BNB). Failing to include the memo might result in lost funds.

---

## Technical Questions
### How secure is my data?
- API keys are encrypted using `cryptography.fernet`.
- All sensitive operations are protected by HTTPS.
- User access is restricted using Django’s built-in decorators.

### What happens if the Binance API is unavailable?
The dashboard will show a message indicating data could not be retrieved. Ensure your API keys are correct, and try again later.

### How do administrators manage user accounts?
Administrators can activate/deactivate accounts and delete users from the [Admin Panel](./EN/User-Guide#admin-panel).

---

## Support Questions
### Who can I contact for support?
If you encounter issues, reach out to the support email provided during registration or contact the administrator directly.

