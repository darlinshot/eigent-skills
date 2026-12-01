# UI Color Palette & Material Design 3 Mapping

Here is the extracted color palette from the UI interface mapped to the Material Design 3 (MD3) color system.

## Light Theme
| Color Name | Hex Code | Material Design 3 Key |
| ----- | ----- | ----- |
| Dark Red | `#961418` | **Primary** |
| Light Red / Pink | `#FCDDE0` | **Primary Container** |
| Bright Red | `#DC1F26` | **Secondary** |
| Light Pink / Red | `#FDECEE` | **Secondary Container** |
| Crimson Red | `#E63B41` | **Tertiary** |
| Soft Light Pink | `#FFF5F6` | **Tertiary Container** |
| Golden Amber | `#F3CB3E` | **Accent (Icons Only)** |
| Warm Light Gold | `#F7E6B5` | **Accent Container (Widgets Only)** |
| Dark Grey | `#666666` | **Neutral / Outline** |
| Light Grey | `#EDEDED` | **Neutral Variant** |
| Error Red | `#B5171D` | **Error** |
| Light Error Pink | `#F9D7DA` | **Error Container** |
| Pure White | `#FFFFFF` | **Surface / Background** |
| Near Black | `#1A1A1A` | **On Surface** |

---

Here is the updated HTML login page using this palette. Inspired by the layout in your screenshot, the golden tones (`#F3DBA9` and `#EAB33B`) are reserved strictly for the two quick-access widget cards and select shield/star icons, while the rest of the interface stays within the red, white, and neutral palette.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Digital ID Sign In</title>
  <style>
    :root {
      /* Material Design 3 Light Theme Palette */
      --md-primary: #961418;
      --md-primary-container: #FADCDF;
      --md-secondary: #DC1F26;
      --md-secondary-container: #FDECEE;
      --md-tertiary: #E63B41;
      --md-tertiary-container: #FFF5F6;
      --md-accent-gold: #EAB33B;
      --md-accent-gold-container: #F3DBA9;
      --md-outline: #666666;
      --md-neutral-variant: #EDEDED;
      --md-error: #B5171D;
      --md-error-container: #F9D7DA;
      --md-surface: #FFFFFF;
      --md-on-surface: #1A1A1A;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
      background-color: var(--md-neutral-variant);
      background-image: radial-gradient(circle at top, var(--md-tertiary-container) 0%, var(--md-neutral-variant) 65%);
      color: var(--md-on-surface);
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }

    .login-card {
      width: 100%;
      max-width: 440px;
      background-color: var(--md-surface);
      border-radius: 24px;
      overflow: hidden;
      border: 1px solid var(--md-neutral-variant);
      box-shadow: 0 16px 38px rgba(26, 26, 26, 0.09);
    }

    /* Deep Red Header with Golden Quick Widgets */
    .header-section {
      background: linear-gradient(155deg, var(--md-primary) 0%, #7B0F13 100%);
      padding: 24px 24px 22px;
      color: var(--md-surface);
    }

    .header-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 18px;
    }

    .header-title h1 {
      font-size: 1.35rem;
      font-weight: 700;
      margin-bottom: 2px;
    }

    .header-title p {
      font-size: 0.85rem;
      color: var(--md-primary-container);
    }

    /* Pill with Golden Star Shield Icon */
    .level-pill {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      background-color: var(--md-surface);
      color: var(--md-on-surface);
      padding: 6px 12px;
      border-radius: 100px;
      font-size: 0.78rem;
      font-weight: 700;
      box-shadow: 0 3px 10px rgba(0, 0, 0, 0.15);
    }

    .shield-badge {
      width: 20px;
      height: 20px;
      border-radius: 50%;
      background-color: var(--md-primary);
      color: var(--md-accent-gold);
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* Golden Quick-Access Widgets (kept strictly to these two widgets) */
    .golden-widgets {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    .gold-widget {
      display: flex;
      align-items: center;
      gap: 10px;
      background-color: var(--md-accent-gold-container);
      color: var(--md-on-surface);
      border: 1.5px solid transparent;
      border-radius: 14px;
      padding: 10px 12px;
      text-align: left;
      cursor: pointer;
      transition: transform 0.15s ease, border-color 0.2s ease, box-shadow 0.2s ease;
    }

    .gold-widget:hover {
      transform: translateY(-1px);
      border-color: var(--md-accent-gold);
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.16);
    }

    .gold-widget.active {
      border-color: var(--md-surface);
      box-shadow: 0 0 0 2px var(--md-accent-gold);
    }

    .gold-widget-icon {
      width: 34px;
      height: 34px;
      border-radius: 9px;
      background-color: var(--md-surface);
      color: var(--md-accent-gold);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      border: 1px solid rgba(234, 179, 59, 0.35);
    }

    .gold-widget-text span {
      display: block;
      font-size: 0.72rem;
      color: var(--md-primary);
      font-weight: 600;
    }

    .gold-widget-text strong {
      display: block;
      font-size: 0.82rem;
      color: var(--md-on-surface);
      font-weight: 700;
    }

    /* Optional QR Widget Panel */
    .qr-drawer {
      display: none;
      margin-top: 14px;
      background-color: var(--md-accent-gold-container);
      color: var(--md-on-surface);
      border-radius: 14px;
      padding: 14px;
      align-items: center;
      gap: 14px;
    }

    .qr-drawer.visible {
      display: flex;
    }

    .qr-placeholder {
      width: 64px;
      height: 64px;
      border-radius: 10px;
      background-color: var(--md-surface);
      color: var(--md-primary);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      border: 1.5px solid var(--md-accent-gold);
    }

    .qr-info h2 {
      font-size: 0.88rem;
      font-weight: 700;
      margin-bottom: 3px;
    }

    .qr-info p {
      font-size: 0.78rem;
      color: var(--md-outline);
      line-height: 1.35;
    }

    /* Main Form Body */
    .form-body {
      padding: 26px 24px 28px;
    }

    .error-banner {
      display: none;
      align-items: center;
      gap: 10px;
      background-color: var(--md-error-container);
      color: var(--md-error);
      border-radius: 12px;
      padding: 12px 14px;
      font-size: 0.85rem;
      font-weight: 500;
      margin-bottom: 18px;
    }

    .error-banner.visible {
      display: flex;
    }

    .input-group {
      margin-bottom: 16px;
    }

    .input-group label {
      display: block;
      font-size: 0.84rem;
      font-weight: 600;
      color: var(--md-on-surface);
      margin-bottom: 6px;
    }

    .input-field {
      position: relative;
      display: flex;
      align-items: center;
    }

    .input-field input {
      width: 100%;
      padding: 12px 14px;
      font-size: 0.94rem;
      color: var(--md-on-surface);
      background-color: var(--md-surface);
      border: 1.5px solid var(--md-outline);
      border-radius: 12px;
      outline: none;
      transition: border-color 0.2s ease, box-shadow 0.2s ease;
    }

    .input-field input::placeholder {
      color: var(--md-outline);
      opacity: 0.75;
    }

    .input-field input:focus {
      border-color: var(--md-primary);
      box-shadow: 0 0 0 3px var(--md-primary-container);
    }

    .input-field.error input {
      border-color: var(--md-error);
    }

    .input-field.error input:focus {
      box-shadow: 0 0 0 3px var(--md-error-container);
    }

    .toggle-btn {
      position: absolute;
      right: 10px;
      background: none;
      border: none;
      color: var(--md-outline);
      font-size: 0.78rem;
      font-weight: 600;
      padding: 4px 8px;
      border-radius: 6px;
      cursor: pointer;
    }

    .toggle-btn:hover {
      background-color: var(--md-secondary-container);
      color: var(--md-primary);
    }

    .form-meta {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin: 4px 0 22px;
      font-size: 0.85rem;
    }

    .remember-check {
      display: flex;
      align-items: center;
      gap: 8px;
      color: var(--md-outline);
      cursor: pointer;
    }

    .remember-check input[type="checkbox"] {
      width: 16px;
      height: 16px;
      accent-color: var(--md-primary);
      cursor: pointer;
    }

    .forgot-link {
      color: var(--md-secondary);
      font-weight: 600;
      text-decoration: none;
    }

    .forgot-link:hover {
      color: var(--md-tertiary);
      text-decoration: underline;
    }

    .btn-primary {
      width: 100%;
      padding: 13px;
      border: none;
      border-radius: 100px;
      background-color: var(--md-primary);
      color: var(--md-surface);
      font-size: 0.98rem;
      font-weight: 600;
      cursor: pointer;
      transition: background-color 0.2s ease, transform 0.1s ease;
    }

    .btn-primary:hover {
      background-color: var(--md-secondary);
    }

    .btn-primary:active {
      transform: scale(0.99);
    }

    .btn-tonal {
      width

## Dark Theme
Dark theme is not implemented. You can ignore this section and go to the section below.

## Usage Guide & Recommendations

1. **Buttons & CTAs:**

   * **Primary Action:** Background `#A51B1D` with White text (`#FFFFFF`).

   * **Secondary Action:** White surface (`#FFFFFF`) with Neutral Variant outline (`#F2F2F2`) and Dark Red icon/text (`#A51B1D`).

2. **Typography:**

   * **Headings:** On Surface (`#000000`)

   * **Interactive Links:** Secondary (`#D13437`)

   * **Body/Placeholders:** Neutral (`#858585`)