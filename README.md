<div align="center">

# 🎯 4ARMS Sensitivity Generator

Device-specific sensitivity recommendations for Free Fire players.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_Website-22C55E?style=for-the-badge&logo=vercel&logoColor=white)](https://4arms.vercel.app/)
[![GitHub Stars](https://img.shields.io/github/stars/akshaydamarla/4arms-sensitivity-generator?style=for-the-badge&color=yellow)](https://github.com/akshaydamarla/4arms-sensitivity-generator/stargazers)
[![GitHub Last Commit](https://img.shields.io/github/last-commit/akshaydamarla/4arms-sensitivity-generator?style=for-the-badge)](https://github.com/akshaydamarla/4arms-sensitivity-generator/commits)

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

</div>

---

## Overview

**4ARMS Sensitivity Generator** is a React-based web application that generates personalized Free Fire sensitivity recommendations using predefined device characteristics and player preferences.

The application uses a rule-based calculation algorithm that considers device performance, touch responsiveness, display size, gameplay smoothness, and finger sleeve usage.

It supports over 100 device profiles across Android and iOS, with all calculations performed directly in the browser.

## Features

- **100+ Device Profiles** — Predefined Android and iPhone device configurations.
- **Device-Aware Calculations** — Recommendations based on device characteristics.
- **Finger Sleeve Adjustments** — Separate calculations for players with and without finger sleeves.
- **Searchable Device Selection** — Quickly locate supported brands, models, and variants.
- **Instant Recommendations** — Generate five sensitivity settings in a single action.
- **One-Click Copy** — Copy generated settings directly to the clipboard.
- **Interactive Interface** — Animated transitions powered by Framer Motion.
- **Client-Side Processing** — No backend server or database required.

## Supported Devices

| Platform | Supported Brands |
|----------|------------------|
| Android | Samsung, OnePlus, Xiaomi, Google, iQOO |
| Android | Realme, Vivo, Infinix, POCO, OPPO |
| iOS | Apple iPhone |

The device catalog contains 105 predefined device profiles.

## Generated Sensitivity Settings

| Setting | Purpose |
|---------|---------|
| General | General camera movement and aiming |
| Red Dot | Red dot sight aiming |
| 2X Scope | Short to medium-range aiming |
| 4X Scope | Medium to long-range aiming |
| Sniper | Precision aiming with sniper scopes |

## How It Works

### 1. Device Selection

The user selects their platform, device brand, model, and applicable variant.

Each supported device contains a predefined configuration.

```javascript
{
  tier: "flagship",
  touch: 9,
  smoothness: 9,
  displaySize: 6
}
```

### 2. Base Sensitivity

The algorithm assigns an initial sensitivity value according to the device's performance tier.

| Performance Tier | Base Sensitivity |
|------------------|-----------------|
| Flagship | 120 |
| Mid-range | 145 |
| Low-end | 170 |

### 3. Sensitivity Calculation

The base sensitivity is adjusted using the following parameters.

| Parameter | Adjustment |
|-----------|------------|
| With finger sleeves | -10 |
| Without finger sleeves | +25 |
| Touch responsiveness | -2 × Touch score |
| Gameplay smoothness | -1.5 × Smoothness score |
| Display size | +2 × Display size score |

The general sensitivity is calculated using the following formula.

```javascript
general =
  baseSensitivity
  + sleeveAdjustment
  - (touch * 2)
  - (smoothness * 1.5)
  + (displaySize * 2);
```

The calculated general sensitivity is restricted to a range of 70–200.

### 4. Scope Sensitivity

Individual scope settings are derived from the calculated general sensitivity.

| Setting | Calculation |
|---------|-------------|
| General | Calculated value |
| Red Dot | General − 12 |
| 2X Scope | General − 28 |
| 4X Scope | General − 48 |
| Sniper | General − 85 |

All generated values are rounded to the nearest integer.

## Example Output

**Device:** iPhone 13 Pro

| Sensitivity | With Sleeves | Without Sleeves |
|-------------|:------------:|:---------------:|
| General | 91 | 126 |
| Red Dot | 79 | 114 |
| 2X Scope | 63 | 98 |
| 4X Scope | 43 | 78 |
| Sniper | 6 | 41 |

These values are calculated from the predefined iPhone 13 Pro profile.

## Tech Stack

| Technology | Purpose |
|------------|---------|
| React 19 | Component-based user interface |
| JavaScript ES6+ | Application logic and calculations |
| Vite 8 | Development server and production builds |
| Tailwind CSS 4 | Styling |
| Framer Motion | Animations and transitions |
| React Select | Searchable dropdowns |
| React Icons | Interface icons |
| Clipboard API | Copying generated results |
| Vercel | Deployment |
| ESLint | Code quality and linting |

## Project Structure

```text
4arms-sensitivity-generator/
├── src/
│   ├── data/
│   │   └── devices.js
│   ├── utils/
│   │   └── generateSensitivity.js
│   ├── App.jsx
│   └── main.jsx
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

### Core Modules

| Module | Responsibility |
|--------|----------------|
| `App.jsx` | User interface, state management and user interactions |
| `devices.js` | Device profiles and performance characteristics |
| `generateSensitivity.js` | Sensitivity calculation algorithm |
| `main.jsx` | React application entry point |

## Getting Started

### Prerequisites

- Node.js 22.12+ or a compatible newer version
- npm
- Git

### Installation

Clone the repository.

```bash
git clone https://github.com/akshaydamarla/4arms-sensitivity-generator.git
```

Navigate to the project directory.

```bash
cd 4arms-sensitivity-generator
```

Install dependencies.

```bash
npm install
```

Start the development server.

```bash
npm run dev
```

Open the local development URL displayed in your terminal.

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the development server |
| `npm run build` | Generate a production build |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint checks |

## Usage

1. Visit [4ARMS Sensitivity Generator](https://4arms.vercel.app/).
2. Select Android or Apple.
3. Choose your device brand and model.
4. Select your device variant, if applicable.
5. Choose whether you use finger sleeves.
6. Click **Generate Sensitivity**.
7. Copy the generated sensitivity settings.
8. Apply and fine-tune the values manually in Free Fire.

## Future Enhancements

- [ ] Expand the device catalog
- [ ] Add Free Look sensitivity
- [ ] Introduce DPI-based adjustments
- [ ] Support different gameplay styles
- [ ] Add sensitivity history using local storage
- [ ] Download sensitivity settings as an image
- [ ] Introduce community-based sensitivity ratings
- [ ] Add automated unit tests for the calculation algorithm
- [ ] Implement multilingual support

## Contributing

Contributions are welcome, particularly for adding new device profiles and improving sensitivity calculations.

1. Fork the repository.
2. Create a feature branch.

   ```bash
   git checkout -b feature/add-device
   ```

3. Commit your changes.

   ```bash
   git commit -m "feat: add new device profile"
   ```

4. Push your branch.

   ```bash
   git push origin feature/add-device
   ```

5. Open a pull request.

## Disclaimer

4ARMS is an independent, unofficial sensitivity recommendation tool and is not affiliated with Garena or Free Fire.

The generated settings are estimates based on predefined device profiles and mathematical adjustments. Actual gameplay performance depends on individual preferences, hardware conditions, and playing style.

The application does not modify game files or interact directly with the game.

## Author

**Akshay Damarla**

[![GitHub](https://img.shields.io/badge/GitHub-akshaydamarla-181717?style=for-the-badge&logo=github)](https://github.com/akshaydamarla)

---

<div align="center">

If you find this project useful, consider giving it a ⭐.

</div>
