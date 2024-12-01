# Integrations

## Binance API
CoinX integrates with Binance API to fetch real-time trading data and manage user accounts. This integration enables:
- Retrieving Spot and Futures account balances.
- Fetching open orders and trade history.
- Providing portfolio insights based on Binance data.

### Key Functions
- **Spot Balances**: Users can view their Spot account holdings with real-time updates.
- **Futures Balances**: Displayed balances include wallet and available margin.
- **Error Handling**: Any API-related errors are caught and logged for debugging.

### Example API Usage

```python
from binance.client import Client

# Initialize the Binance client
client = Client(api_key, api_secret)

# Fetch account information
account_info = client.get_account()
balances = account_info['balances']

# Get open orders
open_orders = client.get_open_orders()

```

# CoinPayments API Integration

## Overview
The CoinPayments integration in CoinX facilitates the handling of cryptocurrency payments. Users pay directly from their wallets or exchange accounts to the CoinPayments wallet address generated for their chosen plan. After the payment is made, CoinPayments sends an **Instant Payment Notification (IPN)** to your server to confirm the transaction.

## Key Features
- **Direct Payment**: Users make payments directly to the displayed wallet address using their preferred platform or wallet.
- **IPN Listener**: Your server listens for payment confirmations from CoinPayments.
- **Payment Matching**: The IPN contains details like transaction ID, user ID, and amount, allowing you to validate and register the payment.

## Payment Workflow
1. **User selects a plan**: On the payment page, the user chooses a subscription plan (e.g., Monthly, Quarterly, or Annual).
2. **Payment instructions**: The page displays:
   - Wallet address
   - Exact amount to send
   - Network to use (e.g., Ethereum, BNB Chain)
3. **User sends payment**: The user transfers the specified amount to the CoinPayments wallet address.
4. **IPN notification**:
   - CoinPayments sends an IPN to your server with payment details.
   - Your system validates the payment and updates the database.

## Example IPN Listener Implementation
Below is an example of how the IPN listener processes notifications from CoinPayments:

```python
@csrf_exempt
def ipn_listener(request):
    if request.method == "POST":
        ipn_data = request.POST

        # Validate IPN using your secret
        ipn_secret = settings.COINPAYMENTS_IPN_SECRET
        ipn_hash = ipn_data.get('ipn_hash')
        ipn_string = '&'.join(f"{key}={value}" for key, value in ipn_data.items() if key != 'ipn_hash')
        expected_hash = hashlib.sha512(f"{ipn_string}{ipn_secret}".encode('utf-8')).hexdigest()

        if ipn_hash == expected_hash:
            # IPN is valid
            status = ipn_data.get('status')
            if status == "100":  # Status 100 means payment completed
                transaction_id = ipn_data.get('txn_id')
                user_id = ipn_data.get('custom')  # Custom field contains user ID

                # Process payment
                Payment.objects.create(
                    user_id=user_id,
                    transaction_id=transaction_id,
                    amount=ipn_data.get('amount1'),
                    status="completed"
                )
                return JsonResponse({'status': 'success', 'message': 'Payment recorded'})

    return JsonResponse({'status': 'error', 'message': 'Invalid IPN or request method'})

```

Common Issues and Solutions

    Delayed Confirmations:
        * Problem: The payment status may remain "Pending" for a while.
        * Solution: Inform users that some cryptocurrencies require multiple confirmations.
    Mismatch in Amount:
        * Problem: The user sends an incorrect amount.
        * Solution: Validate the amount in your IPN listener and handle discrepancies.
    Invalid IPN Signature:
        * Problem: The IPN signature doesn't match.
        * Solution: Double-check your secret and the signature generation logic.





