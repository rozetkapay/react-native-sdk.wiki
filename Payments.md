# Payments

## Purpose and Scope

This document provides a comprehensive overview of payment processing in the **RozetkaPay React Native SDK**. It covers how to implement payment functionality using a tokenized card or through platform-specific payment methods like Apple Pay and Google Pay.

## Using the `makePayment` Function

The `makePayment` function is the primary method for initiating a payment transaction. It takes a configuration object and returns a Promise that resolves to a payment result.

```ts
function makePayment({
  token,
  widgetKey,
  fieldsParameters,
  paymentParameters,
  themeConfigurator
}: MakePaymentParams): Promise<PaymentResult>
```

### Parameters

| Parameter           | Description                                             | Required |
|---------------------|---------------------------------------------------------|----------|
| `token`             | Authentication token or tokenized card token            | Yes      |
| `widgetKey`         | Merchant widget identifier key                          | Yes      |
| `fieldsParameters`  | Configuration for payment form fields                   | No       |
| `paymentParameters` | Configuration for the payment transaction               | Yes      |
| `themeConfigurator` | Visual theme configuration                              | No       |

## Payment Parameters Structure

Defines the details of the payment transaction including amount, currency, order identification, and optional payment methods.

### Amount Parameters

```ts
amountParameters: {
  amount: number;        // Amount in smallest currency units (e.g., cents)
  currencyCode: string;  // ISO 4217 code (e.g., 'UAH')
}
```

### Order Identification

- `orderId`: A unique identifier for the order in your system

### Tokenization Option

- `allowTokenization`: Boolean flag to allow storing the card for future payments

## Platform-Specific Payment Methods

### Google Pay Configuration

Use `GooglePayConfig` helpers:

```ts
// Test configuration
GooglePayConfig.test(
  merchantId,     // Google Pay Merchant ID
  merchantName,   // Display name
  gateway         // Optional gateway name
)

// Production configuration
GooglePayConfig.production(
  merchantId,
  merchantName
)
```

### Apple Pay Configuration

Use `ApplePayConfig` helpers:

```ts
// Test configuration
ApplePayConfig.test(
  merchantId,
  merchantName
)

// Production configuration
ApplePayConfig.production(
  merchantId,
  merchantName
)
```

## Handling Payment Results

The `makePayment` function resolves to a `PaymentResult`, which can be:

- **Pending**: Payment started but not yet completed
- **Complete**: Payment completed successfully
- **Failed**: Payment attempt failed
- **Cancelled**: User cancelled the payment flow

### Example Handling

```ts
const result = await RozetkaPaySdk.makePayment(params);

switch (result.type) {
  case 'Pending':
    console.log(`Payment is pending. Order ID: ${result.orderId}, Payment ID: ${result.paymentId}`);
    break;
  case 'Complete':
    console.log(`Payment completed successfully. Order ID: ${result.orderId}, Payment ID: ${result.paymentId}`);
    break;
  case 'Failed':
    console.error(`Payment failed: ${result.message || 'Unknown error'}`);
    break;
  case 'Cancelled':
    console.log('Payment was cancelled by the user');
    break;
}
```

## Complete Example

```ts
try {
  const result = await RozetkaPaySdk.makePayment({
    token: 'your_auth_token_here',
    widgetKey: 'your_widget_key_here',
    fieldsParameters: {
      cardNameField: FieldRequirement.Optional,
      cardholderNameField: FieldRequirement.Required,
    },
    paymentParameters: {
      amountParameters: {
        amount: 12345,  // e.g., 123.45 UAH
        currencyCode: 'UAH',
      },
      orderId: 'your_order_id',
      allowTokenization: false,
      googlePayConfig: GooglePayConfig.test(
        'your_google_pay_merchant_id',
        'Your Merchant Name'
      ),
      applePayConfig: ApplePayConfig.test(
        'your_apple_pay_merchant_id',
        'Your Merchant Name'
      ),
    },
    themeConfigurator: {
      // Optional UI customization
    }
  });

  switch (result.type) {
    case 'Pending':
      // Payment is being processed
      break;
    case 'Complete':
      // Payment was successful
      break;
    case 'Failed':
      // Payment failed
      break;
    case 'Cancelled':
      // User cancelled the payment
      break;
  }
} catch (error) {
  console.error('Payment error:', error);
}
```
