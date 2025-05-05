# Theme Configuration

## Purpose and Scope

This document describes the theme configuration system in the **RozetkaPay React Native SDK**, which allows developers to customize the visual appearance of payment UI components. The theme system ensures a consistent, native experience across both iOS and Android platforms.

## Theme Structure

The theme configuration is based on the `ThemeConfigurator` interface, which defines:

- Color schemes for **light** and **dark** modes
- Size specifications for UI components

### Color Scheme Properties

The `DomainColorScheme` interface defines colors for UI elements in payment screens.

| Property           | Purpose                       | Default (Light) | Default (Dark) |
|--------------------|-------------------------------|------------------|----------------|
| `surface`          | Payment sheet background      | `#FFFFFF`        | `#221F1F`      |
| `onSurface`        | Primary text on background    | `#2B2B2B`        | `#EEEEEE`      |
| `appBarIcon`       | App bar icons                 | `#9DA2A6`        | `#A7A5A5`      |
| `title`            | Title text                    | `#2B2B2B`        | `#EEEEEE`      |
| `subtitle`         | Subtitle text                 | `#414345`        | `#A7A5A5`      |
| `error`            | Error messages                | `#FF0B0B`        | `#E56464`      |
| `primary`          | Brand color (buttons)         | `#00A046`        | `#00A046`      |
| `onPrimary`        | Text on primary elements      | `#FFFFFF`        | `#FFFFFF`      |
| `placeholder`      | Input field placeholders      | `#9DA2A6`        | `#9B9EA0`      |
| `componentSurface` | Input field backgrounds       | `#F6F7F9`        | `#363436`      |
| `componentDivider` | Divider lines                 | `#DFE2E5`        | `#4E4C4C`      |
| `onComponent`      | Text on components            | `#2B2B2B`        | `#EEEEEE`      |

**Note:** Colors are hexadecimal strings (e.g., `#00A046`).

### Size Properties

The `DomainSizes` interface defines dimensions for visual elements.

| Property              | Purpose                    | Default Value |
|-----------------------|----------------------------|----------------|
| `sheetCornerRadius`   | Payment sheet corners      | `20`           |
| `componentCornerRadius` | Input field corners      | `12`           |
| `buttonCornerRadius`  | Button corners             | `12`           |
| `borderWidth`         | Border thickness           | `1`            |

Sizes are specified in logical pixels.

## Default Theme Configuration

The SDK includes a default configuration via the `defaultThemeConfigurator` constant:

```ts
export const defaultThemeConfigurator: ThemeConfigurator = {
  lightColorScheme: {
    surface: '#FFFFFF',
    onSurface: '#2B2B2B',
    // Additional colors...
    primary: '#00A046',
    // Other properties...
  },
  darkColorScheme: {
    surface: '#221F1F',
    onSurface: '#EEEEEE',
    // Additional colors...
    primary: '#00A046',
    // Other properties...
  },
  sizes: {
    sheetCornerRadius: 20,
    componentCornerRadius: 12,
    buttonCornerRadius: 12,
    borderWidth: 1,
  },
};
```

## Customizing the Theme

To tailor the appearance of the payment UI, you can extend the default configuration.

### Example: Creating a Custom Theme

```ts
import { defaultThemeConfigurator, ThemeConfigurator } from '@rozetkapay/rozetka-pay-sdk-react-native';

const customThemeConfiguration: ThemeConfigurator = {
  ...defaultThemeConfigurator,
  lightColorScheme: {
    ...defaultThemeConfigurator.lightColorScheme,
    primary: '#00A046', // Modify primary color
  },
  sizes: {
    ...defaultThemeConfigurator.sizes,
    sheetCornerRadius: 32,     // Rounder sheet corners
    componentCornerRadius: 16, // Rounder input fields
  }
};
```

### Applying the Custom Theme

Pass your custom configuration to the `startTokenization` or `makePayment` method.

#### Tokenization Example

```ts
const result = await RozetkaPaySdk.startTokenization({
  widgetKey: "your-widget-key",
  fieldsParameters: { /* ... */ },
  themeConfigurator: customThemeConfiguration
});
```

#### Payment Example

```ts
const result = await RozetkaPaySdk.makePayment({
  token: "your-token",
  widgetKey: "your-widget-key",
  paymentParameters: { /* ... */ },
  themeConfigurator: customThemeConfiguration
});
```
