# Payments: Single Payment Flow

This page explains how to initiate a single payment using the `makePayment` function.

---

## Function Signature

```ts
export type MakePaymentParams = {
  clientAuthParameters: ClientAuthParameters,
  paymentParameters: PaymentParameters;
  themeConfigurator?: typeof defaultThemeConfigurator;
}
```

- `clientAuthParameters`: See [Common Configuration](https://github.com/rozetkapay/react-native-sdk/wiki/Payments:-Common-Configuration)
- `paymentParameters`: See below
- `themeConfigurator`: Optional UI customization, see [Theme-Configuration](https://github.com/rozetkapay/react-native-sdk/wiki/Theme-Configuration)

---

## PaymentParameters

```ts
export interface PaymentParameters {
  amountParameters: AmountParameters;
  externalId: string;
  callbackUrl?: string;
  paymentType: PaymentTypeConfiguration;
}

export interface AmountParameters {
  amount: number; // amount in coins
  currencyCode: string; // ISO-4217
}
```

- `amountParameters`: Payment amount and currency.
- `externalId`: Unique identifier for the order/payment in your system.
- `callbackUrl`: (Optional) URL to receive payment status updates.
- `paymentType`: See [Common Configuration](https://github.com/rozetkapay/react-native-sdk/wiki/Payments:-Common-Configuration) for details and a link to the dedicated PaymentTypeConfiguration page.

---

## Example Usage

```ts
import RozetkaPaySdk, {
  PaymentTypeConfiguration,
  GooglePayConfig,
  ApplePayConfig,
  defaultCardPaymentFieldsParameters
} from '@rozetkapay/rozetka-pay-sdk-react-native';

const result = await RozetkaPaySdk.makePayment({
  clientAuthParameters: {
    token: 'your_auth_token',
    widgetKey: 'your_widget_key',
  },
  paymentParameters: {
    amountParameters: {
      amount: 12345,
      currencyCode: 'UAH',
    },
    externalId: 'your_order_id',
    paymentType: PaymentTypeConfiguration.regularPayment(
      defaultCardPaymentFieldsParameters,
      true,
      GooglePayConfig.test('googlePayMerchantId', 'Merchant Name'),
      ApplePayConfig.test('applePayMerchantId', 'Merchant Name')
    ),
  },
  themeConfigurator: {
    // Optional UI customization
  }
});

switch (result.type) {
  case 'Pending':
    // Handle pending
    break;
  case 'Complete':
    // Handle success
    break;
  case 'Failed':
    // Handle failure
    break;
  case 'Cancelled':
    // Handle cancellation
    break;
}
```

---

## Payment Result

The result of `makePayment` is a `PaymentResult` object:

```ts
export type PaymentResult =
  | { type: 'Pending'; externalId: string; paymentId: string }
  | { type: 'Complete'; externalId: string; paymentId: string; tokenizedCard?: TokenizedCard }
  | { type: 'Failed'; paymentId?: string; message?: string; error?: string }
  | { type: 'Cancelled' }
```

### Result Statuses

- **Pending**:  
  The payment process has started but is not yet complete.  
  - `externalId`: Your original identifier for the payment.
  - `paymentId`: Unique identifier for the payment attempt.
  - *Use this status to check payment status later if needed.*

- **Complete**:  
  The payment was successful.  
  - `externalId`: Your original identifier for the payment.
  - `paymentId`: Unique identifier for the payment attempt.
  - `tokenizedCard` (optional): If card tokenization was enabled and successful, contains tokenized card details for future use.

- **Failed**:  
  The payment attempt failed due to an error (e.g., insufficient funds, network issues, or other transaction errors).
  - `paymentId` (optional): Unique identifier for the payment attempt.
  - `message` (optional): Additional information about the failure.
  - `error` (optional): Underlying error details.

- **Cancelled**:  
  The user cancelled the payment process before completion.