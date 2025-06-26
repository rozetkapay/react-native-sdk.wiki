# Payments: Batch Payment Flow

This page explains how to initiate a batch payment (multiple orders in one transaction) using the `makeBatchPayment` function.

---

## Function Signature

```ts
export type MakeBatchPaymentParams = {
  clientAuthParameters: ClientAuthParameters,
  paymentParameters: BatchPaymentParameters;
  themeConfigurator?: typeof defaultThemeConfigurator;
}
```

- `clientAuthParameters`: See [Common Configuration](https://github.com/rozetkapay/react-native-sdk/wiki/Payments:-Common-Configuration)
- `paymentParameters`: See below
- `themeConfigurator`: Optional UI customization, see [Theme Configuration](https://github.com/rozetkapay/react-native-sdk/wiki/Theme-Configuration)

---

## BatchPaymentParameters

```ts
export interface BatchPaymentParameters {
  currencyCode: string; // ISO-4217
  externalId: string;
  callbackUrl?: string;
  paymentType: PaymentTypeConfiguration;
  orders: BatchOrder[];
}

export interface BatchOrder {
  apiKey: string;
  amount: number; // in coins
  externalId: string;
  description: string;
}
```

- `currencyCode`: Payment currency (e.g., 'UAH').
- `externalId`: Unique identifier for the batch payment in your system.
- `callbackUrl`: (Optional) URL to receive payment status updates.
- `paymentType`: See [Common Configuration](https://github.com/rozetkapay/react-native-sdk/wiki/Payments:-Common-Configuration) for details and a link to the dedicated PaymentTypeConfiguration page.
- `orders`: Array of orders, each with its own `apiKey`, `amount`, `externalId`, and `description`.

> **Note:** More information about `PaymentTypeConfiguration` and supported payment types can be found on the [Common Configuration](https://github.com/rozetkapay/react-native-sdk/wiki/Payments:-Common-Configuration) page.

---

## Example Usage

```ts
import RozetkaPaySdk, {
  PaymentTypeConfiguration,
  GooglePayConfig,
  ApplePayConfig,
  defaultCardPaymentFieldsParameters
} from '@rozetkapay/rozetka-pay-sdk-react-native';

const result = await RozetkaPaySdk.makeBatchPayment({
  clientAuthParameters: {
    token: 'your_auth_token',
    widgetKey: 'your_widget_key',
  },
  paymentParameters: {
    currencyCode: 'UAH',
    externalId: 'your_batch_id', // unique value
    orders: [
      {
        apiKey: 'merchant_api_key_1',
        amount: 12345,
        externalId: 'order_1_id',  // unique value
        description: 'Order 1 description',
      },
      {
        apiKey: 'merchant_api_key_2',
        amount: 10000,
        externalId: 'order_2_id', // unique value
        description: 'Order 2 description',
      }
    ],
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

## Batch Payment Result

The result of `makeBatchPayment` is a `BatchPaymentResult` object:

```ts
export type BatchPaymentResult =
  | { type: 'Pending'; externalId: string; ordersPayments: BatchOrderPaymentResult[] }
  | { type: 'Complete'; externalId: string; ordersPayments: BatchOrderPaymentResult[]; tokenizedCard?: TokenizedCard }
  | { type: 'Failed'; ordersPayments?: BatchOrderPaymentResult[]; message?: string; error?: string }
  | { type: 'Cancelled' }

export interface BatchOrderPaymentResult {
  externalId: string;
  operationId: string;
}
```

### Result Statuses

- **Pending**:  
  The batch payment process has started but is not yet complete.  
  - `externalId`: Your original identifier for the batch payment.
  - `ordersPayments`: Array of order payment results (`externalId`, `operationId`).
  - *Use this status to check payment status later if needed.*

- **Complete**:  
  The batch payment was successful.  
  - `externalId`: Your original identifier for the batch payment.
  - `ordersPayments`: Array of order payment results.
  - `tokenizedCard` (optional): If card tokenization was enabled and successful, contains tokenized card details for future use.

- **Failed**:  
  The batch payment attempt failed due to an error (e.g., insufficient funds, network issues, or other transaction errors).
  - `ordersPayments` (optional): Array of order payment results.
  - `message` (optional): Additional information about the failure.
  - `error` (optional): Underlying error details.

- **Cancelled**:  
  The user cancelled the batch payment process before completion.
