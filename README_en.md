# NetTeng Infinite AI City Review

## Project Introduction

**NetTeng Infinite AI City Review** is an interactive city evaluation micro-application designed for digital nomads and travelers, inspired by the style of nomads.com (Nomad List). Built with Vue 3 + Vite + Vanilla CSS, the application allows users to rate cities across five key dimensions (Cost of Living, Wi-Fi Speed, Weather, Safety, and Nomad Friendliness) and optionally share their travel experiences. The AI then calculates its own consensus rating, displays a comparison dashboard (User Ratings vs. AI Consensus), and generates a detailed, engaging review report in Markdown format based on the selected narrative style.

### Key Features
- **Nomad Rating Sliders**: Interactive 1-to-5 star sliders for Cost of Living, Wi-Fi Speed, Weather, Safety, and Nomad Friendliness.
- **AI Consensus & Comparison Dashboard**: Automatic extraction of AI ratings from generated text to render side-by-side progress bars.
- **Nomad Card Style History**: Local persistence of generated reviews in the browser, displayed as beautiful city card grids with reload, single deletion, and clear all functions.
- **Floating Share Button**: A sleek glassmorphism share button at the top-right corner to invoke WeChat moments sharing guidance.
- **Side-by-Side QR Codes**: Parallel WeChat and Alipay payment codes in the donation section, and WeChat and DingTalk codes in the Contact Us modal.
- **Adaptive Modal Views**: Terms and privacy modals support vertical scrolling with max-height limits, while QR code modals adjust height automatically to prevent nested scrollbars.

## Quick Start

### 1. Clone the Project
```bash
git clone https://github.com/WT-Agent/ai-chengping.git
cd ai-chengping
```

### 2. Install Dependencies
This project enforces pnpm as the package manager:
```bash
pnpm install
```

### 3. Local Environment Configuration
Copy and configure the environment variables:
```bash
cp .env.example .env
```
Fill in your API key in the `.env` file:
- `DEEPSEEK_API_KEY`: Your DeepSeek developer API key (used for text generation tasks)

### 4. Development & Build
Start the local development server (with reverse proxy support to prevent API key leaks):
```bash
pnpm dev
```
Build static production assets (outputs to the `dist/` directory, suitable for Vercel, GitHub Pages, or CDN bucket hosting):
```bash
pnpm build
```

## Contact Us

If you have any questions, suggestions, or business cooperation proposals during use, feel free to contact us via WeChat or DingTalk.

## Donation Support

If this project helps you, feel free to support the author. Your support is the driving force for continuous maintenance and optimization.

| WeChat Pay | Alipay |
| :---: | :---: |
| <img src="asset/tenpay.png" width="180" alt="WeChat Pay" /> | <img src="asset/alipay.png" width="180" alt="Alipay" /> |

## License

This project is licensed under the MIT License.

Copyright (c) 2026. All rights reserved.
