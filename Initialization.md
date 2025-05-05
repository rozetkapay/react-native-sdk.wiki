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

| Parameter             | Type                 | Description                                                  |
|-----------------------|----------------------|--------------------------------------------------------------|
| `params.mode`         | `RozetkaPaySdkMode`  | Specifies the SDK environment (development or production).   |
| `params.enableLogging`| `boolean`            | Enables or disables SDK debug logging.                       |

## SDK Modes

The SDK supports two operational modes:

| Mode                            | Description                      | Use Case                   |
|---------------------------------|----------------------------------|----------------------------|
| `RozetkaPaySdkMode.Development`| Connects to the test environment | Development and testing    |
| `RozetkaPaySdkMode.Production` | Connects to the live environment | Production/live deployment |

## Example Usage

```ts
import RozetkaPaySdk, { RozetkaPaySdkMode } from '@rozetkapay/rozetka-pay-sdk-react-native';

function initRozetkaPay() {
  RozetkaPaySdk.init({
    mode: RozetkaPaySdkMode.Development,
    enableLogging: true,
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
