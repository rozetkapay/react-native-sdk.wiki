# Payments: Google Pay & Apple Pay

This page covers the native Google Pay / Apple Pay buttons and the availability checks used to decide when to show them. The buttons only render the platform button — tapping them still goes through `makePayment`/`makeBatchPayment` with `PaymentTypeConfiguration.googlePayPayment(...)` / `applePayPayment(...)`, exactly like any other payment type. See [Common Configuration](https://github.com/rozetkapay/react-native-sdk/wiki/Payments:-Common-Configuration) for `GooglePayConfig`/`ApplePayConfig`.

---

## Availability Checks

Both Google Pay and Apple Pay are platform-specific. Check availability before rendering a button — the config you pass here should be the same one you'll later pass to `PaymentTypeConfiguration.googlePayPayment(...)` / `applePayPayment(...)`.

```ts
function isGooglePayAvailable(googlePayConfig: GooglePayConfig): Promise<boolean>
function isApplePayAvailable(applePayConfig: ApplePayConfig): Promise<boolean>
```

- `isGooglePayAvailable` always resolves to `false` on iOS.
- `isApplePayAvailable` always resolves to `false` on Android.
- On their respective platform, these check real device/account capability (e.g. `isApplePayAvailable` reflects whether the device has a wallet card matching the configured `supportedNetworks`/`merchantCapabilities` — not just whether the OS supports Apple Pay in general).

```ts
import {
  isGooglePayAvailable,
  isApplePayAvailable,
  GooglePayConfig,
  ApplePayConfig,
} from '@rozetkapay/rozetka-pay-sdk-react-native';

const googlePayConfig = GooglePayConfig.test('googlePayMerchantId', 'Merchant Name');
const applePayConfig = ApplePayConfig.test('applePayMerchantId', 'Merchant Name');

useEffect(() => {
  isGooglePayAvailable(googlePayConfig).then(setGooglePayAvailable);
  isApplePayAvailable(applePayConfig).then(setApplePayAvailable);
}, []);
```

---

## RozetkaPayGooglePayButton

A native Google Pay button. Renders `null` on iOS.

```ts
interface RozetkaPayGooglePayButtonProps {
  googlePayConfig: GooglePayConfig;
  onPress: () => void;
  style?: StyleProp<ViewStyle>;
  theme?: number;
  type?: number;
  radius?: number;
  disabled?: boolean;
  allowedAuthMethods?: string[];
  allowedCardNetworks?: string[];
}
```

| Prop                  | Type                  | Default                                    | Description                                                                                   |
|------------------------|------------------------|---------------------------------------------|-------------------------------------------------------------------------------------------------|
| `googlePayConfig`      | `GooglePayConfig`      | —                                            | Same config you pass to `PaymentTypeConfiguration.googlePayPayment(...)` / `isGooglePayAvailable(...)`. |
| `onPress`               | `() => void`            | —                                            | Called when the button is tapped. Trigger the payment here.                                     |
| `style`                 | `StyleProp<ViewStyle>` | —                                            | Standard RN style, for sizing/positioning the button.                                           |
| `theme`                 | `number`                | `GooglePayButtonConstants.Themes.Dark`      | Button color theme. Import `GooglePayButtonConstants` from `@google/react-native-make-payment` to override. |
| `type`                  | `number`                | `GooglePayButtonConstants.Types.Pay`        | Button label/type. Import `GooglePayButtonConstants` from `@google/react-native-make-payment` to override. |
| `radius`                | `number`                | `4`                                          | Corner radius, in points.                                                                        |
| `disabled`              | `boolean`               | `false`                                      | Disables the button.                                                                              |
| `allowedAuthMethods`    | `string[]`              | `['PAN_ONLY', 'CRYPTOGRAM_3DS']`            | Google Pay allowed auth methods.                                                                  |
| `allowedCardNetworks`   | `string[]`              | `['VISA', 'MASTERCARD']`                    | Google Pay allowed card networks.                                                                 |

**Example:**

```tsx
{googlePayAvailable && (
  <RozetkaPayGooglePayButton
    googlePayConfig={googlePayConfig}
    onPress={() => handlePayment(DemoPaymentMethod.GooglePay)}
  />
)}
```

---

## RozetkaPayApplePayButton

A native Apple Pay button (`PKPaymentButton`). Renders `null` on Android.

```ts
interface RozetkaPayApplePayButtonProps {
  onPress: () => void;
  style?: StyleProp<ViewStyle>;
  type?: number;
  buttonStyle?: number;
  radius?: number;
}
```

| Prop           | Type                    | Default | Description                                                                 |
|-----------------|--------------------------|---------|-------------------------------------------------------------------------------|
| `onPress`        | `() => void`              | —       | Called when the button is tapped. Trigger the payment here.                  |
| `style`          | `StyleProp<ViewStyle>`   | —       | Standard RN style. Give the button an explicit `width`/`height`.             |
| `type`           | `number`                  | `0`     | `PKPaymentButtonType` raw value — button label. See table below.             |
| `buttonStyle`    | `number`                  | `2`     | `PKPaymentButtonStyle` raw value — visual style. See table below.            |
| `radius`         | `number`                  | `8`     | Corner radius, in points.                                                    |

`PKPaymentButtonType` raw values (`type`):

| Value | Case         |
|-------|--------------|
| `0`   | `.plain`     |
| `1`   | `.buy`       |
| `2`   | `.setUp`     |
| `3`   | `.inStore`   |
| `4`   | `.donate`    |
| `5`   | `.checkout`  |
| `6`   | `.book`      |
| `7`   | `.subscribe` |

`PKPaymentButtonStyle` raw values (`buttonStyle`):

| Value | Case             |
|-------|------------------|
| `0`   | `.white`         |
| `1`   | `.whiteOutline`  |
| `2`   | `.black`         |
| `3`   | `.automatic`     |

**Example:**

```tsx
{applePayAvailable && (
  <RozetkaPayApplePayButton
    style={{ width: 320, height: 48 }}
    onPress={() => handlePayment(DemoPaymentMethod.ApplePay)}
  />
)}
```

---

## Full Example

```tsx
import { useEffect, useState } from 'react';
import RozetkaPaySdk, {
  PaymentTypeConfiguration,
  GooglePayConfig,
  ApplePayConfig,
  isGooglePayAvailable,
  isApplePayAvailable,
  RozetkaPayGooglePayButton,
  RozetkaPayApplePayButton,
  defaultCardPaymentFieldsParameters,
} from '@rozetkapay/rozetka-pay-sdk-react-native';

const googlePayConfig = GooglePayConfig.test('googlePayMerchantId', 'Merchant Name');
const applePayConfig = ApplePayConfig.test('applePayMerchantId', 'Merchant Name');

function PaymentButtons() {
  const [googlePayAvailable, setGooglePayAvailable] = useState(false);
  const [applePayAvailable, setApplePayAvailable] = useState(false);

  useEffect(() => {
    isGooglePayAvailable(googlePayConfig).then(setGooglePayAvailable);
    isApplePayAvailable(applePayConfig).then(setApplePayAvailable);
  }, []);

  const pay = async (paymentType: PaymentTypeConfiguration) => {
    const result = await RozetkaPaySdk.makePayment({
      clientAuthParameters: {
        token: 'your_auth_token',
        widgetKey: 'your_widget_key',
      },
      paymentParameters: {
        amountParameters: { amount: 12345, currencyCode: 'UAH' },
        externalId: 'your_order_id',
        paymentType,
      },
    });
    // handle result.type: 'Pending' | 'Complete' | 'Failed' | 'Cancelled'
  };

  return (
    <>
      {googlePayAvailable && (
        <RozetkaPayGooglePayButton
          googlePayConfig={googlePayConfig}
          onPress={() => pay(PaymentTypeConfiguration.googlePayPayment(googlePayConfig))}
        />
      )}
      {applePayAvailable && (
        <RozetkaPayApplePayButton
          style={{ width: 320, height: 48 }}
          onPress={() => pay(PaymentTypeConfiguration.applePayPayment(applePayConfig))}
        />
      )}
    </>
  );
}
```
