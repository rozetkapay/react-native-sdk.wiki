# Initialization

This document explains how to properly initialize the **RozetkaPay React Native SDK** in your application. Initialization is a **required step** before any payment processing features can be used.

## Overview

Before using the SDK’s tokenization or payment functionalities, you must initialize it with the appropriate environment configuration. This process sets up the communication bridge between your **React Native application** and the native **RozetkaPay SDKs**.

## `init` Function

The SDK exposes an `init` function used to configure its internal settings:

```ts
function init(params: InitParams): Promise<void>
```

### Parameters

| Parameter               | Type                   | Description                                                                                          |
|--------------------------|------------------------|-------------------------------------------------------------------------------------------------------|
| `params.mode`            | `RozetkaPaySdkMode`    | Specifies the SDK environment (development or production).                                            |
| `params.enableLogging`   | `boolean`              | Enables or disables SDK debug logging.                                                                 |
| `params.apiLanguage`     | `RozetkaPayApiLanguage` (optional) | Language used for status/error text returned by the API (e.g. payment/tokenization failure messages). Defaults to `RozetkaPayApiLanguage.System` when omitted. |

## SDK Modes

The SDK supports two operational modes:

| Mode                            | Description                      | Use Case                   |
|---------------------------------|----------------------------------|----------------------------|
| `RozetkaPaySdkMode.Development`| Connects to the test environment | Development and testing    |
| `RozetkaPaySdkMode.Production` | Connects to the live environment | Production/live deployment |

## API Language

`RozetkaPayApiLanguage` controls which language the backend uses for human-readable status/error text (for example, the message shown when a payment is declined) that comes back from tokenization, single-payment, and batch-payment calls. This only affects that returned text, not the SDK's own UI, which follows the device/app locale separately.

| Value                              | Description                                    |
|-------------------------------------|-------------------------------------------------|
| `RozetkaPayApiLanguage.System`      | Follows the device/app language (default).       |
| `RozetkaPayApiLanguage.Ukrainian`   | Always returns Ukrainian text.                   |
| `RozetkaPayApiLanguage.English`     | Always returns English text.                     |

`apiLanguage` is optional — omit it to keep the default `System` behavior.

## Example Usage

```ts
import RozetkaPaySdk, {
  RozetkaPaySdkMode,
  RozetkaPayApiLanguage,
} from '@rozetkapay/rozetka-pay-sdk-react-native';

function initRozetkaPay() {
  RozetkaPaySdk.init({
    mode: RozetkaPaySdkMode.Development,
    enableLogging: true,
    apiLanguage: RozetkaPayApiLanguage.Ukrainian,
  })
    .then(() => {
      console.log('RozetkaPaySdk initialized successfully');
      // You can now use other SDK features
    })
    .catch((error) => {
      console.error('Error initializing RozetkaPaySdk:', error);
      // Handle initialization error appropriately
    });
}

// Example usage in a React component
useEffect(() => {
  initRozetkaPay();
}, []);
```
