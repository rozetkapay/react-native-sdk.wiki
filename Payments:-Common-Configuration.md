# Payments: Common Configuration

This page describes the common configuration models and parameters used for both single and batch payments in the RozetkaPay React Native SDK.  

---

## ClientAuthParameters

Authentication information required for all payment operations.

```ts
export interface ClientAuthParameters {
  token: string;      // authentication token
  widgetKey: string;  // merchant widget identifier key
}
```

- **token**: Authentication token created as base64-encoded "login:password" 
- **widgetKey**: Provided by RozetkaPay support.

---

## PaymentTypeConfiguration

Defines how a payment should be processed.

```ts
export type PaymentTypeConfiguration =
  | PaymentTypeConfiguration.RegularPayment
  | PaymentTypeConfiguration.SingleTokenPayment;

export namespace PaymentTypeConfiguration {
  export interface RegularPayment {
    type: 'RegularPayment';
    cardFieldsParameters: typeof defaultCardPaymentFieldsParameters;
    allowTokenization: boolean;
    googlePayConfig?: GooglePayConfig;
    applePayConfig?: ApplePayConfig;
  }

  export interface SingleTokenPayment {
    type: 'SingleTokenPayment';
    token: string;
  }
}
```

**Usage:**
```ts
// Regular card payment with Google Pay and Apple Pay
PaymentTypeConfiguration.regularPayment(
  defaultCardPaymentFieldsParameters,
  true,
  GooglePayConfig.test('merchantId', 'merchantName'),
  ApplePayConfig.test('merchantId', 'merchantName')
)

// Payment with a tokenized card
PaymentTypeConfiguration.singleTokenPayment('card_token')
```

---

## GooglePayConfig

Configuration for Google Pay.

```ts
GooglePayConfig.test(
  merchantId: string,
  merchantName: string,
  gateway?: string // optional gateway name
)

GooglePayConfig.production(
  merchantId: string,
  merchantName: string
)
```

**Example:**
```ts
GooglePayConfig.test('your_google_pay_merchant_id', 'Your Merchant Name')
GooglePayConfig.production('your_google_pay_merchant_id', 'Your Merchant Name')
```

---

## ApplePayConfig

Configuration for Apple Pay.

```ts
ApplePayConfig.test(
  merchantId: string,
  merchantName: string
)

ApplePayConfig.production(
  merchantId: string,
  merchantName: string
)
```

**Example:**
```ts
ApplePayConfig.test('your_apple_pay_merchant_id', 'Your Merchant Name')
ApplePayConfig.production('your_apple_pay_merchant_id', 'Your Merchant Name')
```
