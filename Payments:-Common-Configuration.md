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
  | PaymentTypeConfiguration.SingleTokenPayment
  | PaymentTypeConfiguration.GooglePayPayment
  | PaymentTypeConfiguration.ApplePayPayment;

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

  export interface GooglePayPayment {
    type: 'GooglePayPayment';
    googlePayConfig: GooglePayConfig;
  }

  export interface ApplePayPayment {
    type: 'ApplePayPayment';
    applePayConfig: ApplePayConfig;
  }
}
```

**Usage:**
```ts
// Regular card payment with Google Pay and Apple Pay offered inline
PaymentTypeConfiguration.regularPayment(
  defaultCardPaymentFieldsParameters,
  true,
  GooglePayConfig.test('merchantId', 'merchantName'),
  ApplePayConfig.test('merchantId', 'merchantName')
)

// Payment with a tokenized card
PaymentTypeConfiguration.singleTokenPayment('card_token')

// Payment triggered directly from a Google Pay / Apple Pay button
PaymentTypeConfiguration.googlePayPayment(GooglePayConfig.test('merchantId', 'merchantName'))
PaymentTypeConfiguration.applePayPayment(ApplePayConfig.test('merchantId', 'merchantName'))
```

> **Note:** `googlePayPayment`/`applePayPayment` are meant to be used with the [`RozetkaPayGooglePayButton`/`RozetkaPayApplePayButton` components](https://github.com/rozetkapay/react-native-sdk/wiki/Payments:-Google-Pay-&-Apple-Pay) — see that page for the buttons and availability checks.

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
  merchantIdentifier: string,
  merchantName: string = 'RozetkaPay Test Merchant',
  currencyCode: string = 'UAH',
  countryCode: string = 'UA',
  supportedNetworks: PaymentNetwork[] = ['visa', 'masterCard'],
  merchantCapabilities: MerchantCapabilities[] = ['3ds', 'credit', 'debit']
)

ApplePayConfig.production(
  merchantIdentifier: string,
  merchantName: string,
  supportedNetworks: PaymentNetwork[] = ['visa', 'masterCard'],
  merchantCapabilities: MerchantCapabilities[] = ['3ds', 'credit', 'debit'],
  currencyCode: string = 'UAH',
  countryCode: string = 'UA'
)

type PaymentNetwork = 'visa' | 'masterCard' | 'amex' | 'discover' | 'maestro';
type MerchantCapabilities = '3ds' | 'credit' | 'debit' | 'emv' | 'instantFundsOut';
```

- **merchantIdentifier**: Your Apple Pay merchant identifier (`merchant.*`).
- **merchantName**: Display name shown in the Apple Pay sheet.
- **currencyCode** / **countryCode**: ISO codes used for the payment request.
- **supportedNetworks**: Card networks accepted for this merchant.
- **merchantCapabilities**: Capabilities required from the card (e.g. `3ds`).

**Example:**
```ts
ApplePayConfig.test('your_apple_pay_merchant_id', 'Your Merchant Name')
ApplePayConfig.production(
  'your_apple_pay_merchant_id',
  'Your Merchant Name',
  ['visa', 'masterCard', 'amex'],
  ['3ds', 'credit', 'debit']
)
```
