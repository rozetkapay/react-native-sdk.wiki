# Tokenization

## Purpose and Scope

This document explains the tokenization process in the **RozetkaPay React Native SDK**, which allows developers to securely collect and store payment card information by converting sensitive card details into a non-sensitive token. The token can then be used for payment processing without storing actual card data in your application.

## Implementing Tokenization

### The `startTokenization` Function

The SDK provides a `startTokenization` function that initiates the tokenization process:

```ts
function startTokenization(params: StartTokenizationParams): Promise<TokenizationResult>
```

### Required Parameters

The `startTokenization` function accepts a single parameter object of type `StartTokenizationParams`:

| Parameter           | Type                         | Required | Description                                             |
|---------------------|------------------------------|----------|---------------------------------------------------------|
| `widgetKey`         | `string`                     | Yes      | The merchant identifier provided by RozetkaPay.         |
| `fieldsParameters`  | `CardPaymentFieldsParameters`| No       | Configuration for card input fields.                    |
| `themeConfigurator` | `ThemeConfigurator`          | No       | UI customization options.                               |

More information about `themeConfigurator` can be found [here](https://github.com/rozetkapay/react-native-sdk/wiki/Theme-Configuration).

### Customizing Card Fields

The `fieldsParameters` object allows you to configure which card fields are displayed and whether they are required, optional, or hidden. Example fields:

- `cardNameField`: Set as `Required`, `Optional`, or `Hidden`.
- `cardholderNameField`: Same options apply.

## Handling Tokenization Results

The `startTokenization` function returns a `Promise` that resolves to a `TokenizationResult` object, which will have one of the following result types:

### `Complete` – Successful Tokenization

The result contains a `tokenizedCard` object with:

- `token`: The secure token representing the card.
- `bin`: The Bank Identification Number (first 6 digits).
- `last4`: The last 4 digits of the card number.
- `expiryMonth`: The card's expiration month.
- `expiryYear`: The card's expiration year.

### `Failed` – Tokenization Error

The result includes:

- `message`: A description of the failure.
- `error`: Additional error details.

### `Cancelled` – User Cancelled

Indicates the user canceled the tokenization process.

## Implementation Example

Here is a complete example of how to implement tokenization in your React Native application:

```ts
import RozetkaPaySdk, {
  defaultCardPaymentFieldsParameters,
  FieldRequirement
} from '@rozetkapay/rozetka-pay-sdk-react-native';

const handleTokenization = async () => {
  try {
    const result = await RozetkaPaySdk.startTokenization({
      widgetKey: 'YOUR_WIDGET_KEY',
      fieldsParameters: {
        ...defaultCardPaymentFieldsParameters,
        cardNameField: FieldRequirement.Optional,
        cardholderNameField: FieldRequirement.Required,
      },
      themeConfigurator: customThemeConfiguration // optional
    });

    switch (result.type) {
      case 'Complete':
        console.log('Tokenization successful:', result.tokenizedCard);
        const token = result.tokenizedCard.token;
        // Store or process the token as needed
        break;
      case 'Failed':
        console.error('Tokenization failed:', result.message);
        // Handle the error appropriately
        break;
      case 'Cancelled':
        console.log('User cancelled tokenization');
        // Handle user cancellation
        break;
    }
  } catch (error) {
    console.error('Tokenization error:', error);
    // Handle unexpected exceptions
  }
};
```
