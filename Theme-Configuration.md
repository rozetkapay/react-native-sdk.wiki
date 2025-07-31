# Theme Configuration

## Purpose and Scope

This document describes the theme configuration system in the **RozetkaPay React Native SDK**, which allows developers to customize the visual appearance of payment UI components. The theme system ensures a consistent, native experience across both iOS and Android platforms.

## Theme Structure

The theme configuration is based on the `ThemeConfigurator` interface, which defines:

- **Theme mode** for automatic light/dark switching
- Color schemes for **light** and **dark** modes
- Size specifications for UI components
- Typography settings with font families and text styles

### Theme Mode

The `ThemeMode` enum allows you to control how the theme responds to system settings:

| Mode     | Description                                    |
|----------|------------------------------------------------|
| `System` | Automatically follows device light/dark mode  |
| `Light`  | Always uses light color scheme                 |
| `Dark`   | Always uses dark color scheme                  |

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

| Property                | Purpose                        | Default Value |
|-------------------------|--------------------------------|---------------|
| `sheetCornerRadius`     | Payment sheet corners          | `20`          |
| `componentCornerRadius` | Input field corners            | `12`          |
| `buttonCornerRadius`    | Button corners                 | `12`          |
| `borderWidth`           | Border thickness               | `1`           |
| `buttonHeight`          | Standard button height         | `52`          |
| `googlePayButtonHeight` | Google Pay button height       | `52`          |
| `applePayButtonHeight`  | Apple Pay button height        | `52`          |
| `inputHeight`           | Input field height             | `52`          |
| `mainButtonTopPadding`  | Top padding for main button    | `40`          |

Sizes are specified in logical pixels.

### Typography Configuration

The typography system provides comprehensive text styling options:

#### Font Families

The `DomainTypography.FontFamily` enum offers system font options:

| Font Family | Description                    |
|-------------|--------------------------------|
| `Default`   | System default font            |
| `SansSerif` | Sans-serif font family         |
| `Serif`     | Serif font family              |
| `Monospace` | Monospaced font family         |
| `Cursive`   | Cursive/script font family     |

#### Font Weights

The `DomainTextStyle.FontWeight` enum provides weight options:

| Weight       | Usage                          |
|--------------|--------------------------------|
| `Thin`       | Lightest weight                |
| `ExtraLight` | Extra light weight             |
| `Light`      | Light weight                   |
| `Normal`     | Regular/normal weight          |
| `Medium`     | Medium weight                  |
| `SemiBold`   | Semi-bold weight               |
| `Bold`       | Bold weight                    |
| `ExtraBold`  | Extra bold weight              |
| `Black`      | Heaviest weight                |

#### Text Style Properties

Each text style includes:

| Property     | Description                              | Note                    |
|--------------|------------------------------------------|-------------------------|
| `fontSize`   | Font size in logical pixels             | -                       |
| `lineHeight` | Line height in logical pixels           | Android only            |
| `fontWeight` | Font weight from FontWeight enum        | -                       |

#### Predefined Text Styles

The typography configuration includes these predefined text styles:

| Style                | Default Font Size | Default Line Height | Default Weight | Usage                    |
|----------------------|-------------------|---------------------|----------------|--------------------------|
| `titleTextStyle`     | `22`              | `24`                | `SemiBold`     | Main titles              |
| `subtitleTextStyle`  | `16`              | `20`                | `SemiBold`     | Subtitles                |
| `bodyTextStyle`      | `16`              | `20`                | `Normal`       | Body text                |
| `labelSmallTextStyle`| `14`              | `16`                | `Normal`       | Small labels             |
| `labelLargeTextStyle`| `18`              | `20`                | `SemiBold`     | Large labels             |
| `inputTextStyle`     | `16`              | `24`                | `Normal`       | Input field text         |
| `legalTextTextStyle` | `9`               | `10`                | `Normal`       | Legal/fine print text    |

## Default Theme Configuration

The SDK includes a default configuration via the `defaultThemeConfigurator` constant:

```ts
export const defaultThemeConfigurator: ThemeConfigurator = {
  mode: ThemeMode.System,
  lightColorScheme: {
    surface: '#FFFFFF',
    onSurface: '#2B2B2B',
    appBarIcon: '#9DA2A6',
    title: '#2B2B2B',
    subtitle: '#414345',
    error: '#FF0B0B',
    primary: '#00A046',
    onPrimary: '#FFFFFF',
    placeholder: '#9DA2A6',
    componentSurface: '#F6F7F9',
    componentDivider: '#DFE2E5',
    onComponent: '#2B2B2B',
  },
  darkColorScheme: {
    surface: '#221F1F',
    onSurface: '#EEEEEE',
    appBarIcon: '#A7A5A5',
    title: '#EEEEEE',
    subtitle: '#A7A5A5',
    error: '#E56464',
    primary: '#00A046',
    onPrimary: '#FFFFFF',
    placeholder: '#9B9EA0',
    componentSurface: '#363436',
    componentDivider: '#4E4C4C',
    onComponent: '#EEEEEE',
  },
  sizes: {
    sheetCornerRadius: 20,
    componentCornerRadius: 12,
    buttonCornerRadius: 12,
    borderWidth: 1,
    buttonHeight: 52,
    googlePayButtonHeight: 52,
    applePayButtonHeight: 52,
    inputHeight: 52,
    mainButtonTopPadding: 40,
  },
  typography: {
    fontFamily: DomainTypography.FontFamily.SansSerif,
    titleTextStyle: {
      fontSize: 22,
      lineHeight: 24,
      fontWeight: DomainTextStyle.FontWeight.SemiBold,
    },
    subtitleTextStyle: {
      fontSize: 16,
      lineHeight: 20,
      fontWeight: DomainTextStyle.FontWeight.SemiBold,
    },
    bodyTextStyle: {
      fontSize: 16,
      lineHeight: 20,
      fontWeight: DomainTextStyle.FontWeight.Normal,
    },
    labelSmallTextStyle: {
      fontSize: 14,
      lineHeight: 16,
      fontWeight: DomainTextStyle.FontWeight.Normal,
    },
    labelLargeTextStyle: {
      fontSize: 18,
      lineHeight: 20,
      fontWeight: DomainTextStyle.FontWeight.SemiBold,
    },
    inputTextStyle: {
      fontSize: 16,
      lineHeight: 24,
      fontWeight: DomainTextStyle.FontWeight.Normal,
    },
    legalTextTextStyle: {
      fontSize: 9,
      lineHeight: 10,
      fontWeight: DomainTextStyle.FontWeight.Normal,
    },
  },
};
```

## Customizing the Theme

To tailor the appearance of the payment UI, you can extend the default configuration.

### Example: Creating a Custom Theme

```ts
import { 
  defaultThemeConfigurator, 
  ThemeConfigurator,
  ThemeMode,
  DomainTextStyle,
  DomainTypography
} from '@rozetkapay/rozetka-pay-sdk-react-native';

const customThemeConfiguration: ThemeConfigurator = {
  ...defaultThemeConfigurator,
  mode: ThemeMode.Light, // Force light mode
  lightColorScheme: {
    ...defaultThemeConfigurator.lightColorScheme,
    primary: '#007AFF',      // Custom primary color
    error: '#FF3B30',        // Custom error color
  },
  darkColorScheme: {
    ...defaultThemeConfigurator.darkColorScheme,
    primary: '#007AFF',      // Keep consistent primary color
  },
  sizes: {
    ...defaultThemeConfigurator.sizes,
    sheetCornerRadius: 32,     // Rounder sheet corners
    componentCornerRadius: 16, // Rounder input fields
    buttonHeight: 48,          // Smaller buttons
  },
  typography: {
    ...defaultThemeConfigurator.typography,
    fontFamily: DomainTypography.FontFamily.Serif, // Use serif font
    titleTextStyle: {
      ...defaultThemeConfigurator.typography.titleTextStyle,
      fontSize: 24,                                    // Larger title
      fontWeight: DomainTextStyle.FontWeight.Bold,     // Bolder title
    },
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

