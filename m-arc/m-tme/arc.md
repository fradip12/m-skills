# m-tme — Telegram Miniapp Engine

> Module: `platform/tg`

Expert reference for building Telegram Mini Apps with onboarding flows and paywalls using the Telegram Onboarding Kit (Vue.js 3 + TypeScript + python-telegram-bot).

## Stack

| Layer | Tech |
|-------|------|
| Framework | Vue.js 3 Composition API |
| Build | Vite |
| Language | TypeScript |
| Monorepo | Turborepo |
| Bot | python-telegram-bot |
| SDK | @twa-dev/sdk |
| Payments | Telegram Payments + Wallet Pay |

## Project Layout

```
telegram-onboarding-kit/
├── app/                  # Base application
├── bot/                  # Python bot
├── examples/             # ai, meditation, tales, vpn, chatgpt
└── packages/
    ├── ui/               # Reusable UI components
    ├── telegram-ui/      # Telegram-specific wrappers
    ├── generation/       # Core config + presets
    ├── i18n/             # Localization
    └── compress/         # Image compression
```

## defineConfig Pattern

```typescript
import { defineConfig } from '@tok/generation';

export default defineConfig({
  theme?: 'light' | 'dark' | 'auto',
  locale?: { fallback: 'en', en: import('./locales/en.json'), ru: import('./locales/ru.json') },
  currencyConfig?: { currency: 'USD', align: 'left', decimalSeparator: '.', thousandSeparator: ' ' },
  definePresets?: { custom_name: CustomComponent },
  pages: [...],  // REQUIRED
});
```

## Presets

### `slide` — Content Slide
```typescript
{
  extends: 'slide',
  media: { type: 'sticker', src: import('./stickers/duck.tgs'), size: 250 },
  shape: 'square',
  pagination: 'count',
  title: 'Welcome',
  description: 'Subtitle text (HTML supported)',
  list: [
    { media: { type: 'icon', src: import('./icons/star.svg') }, text: 'Feature' },
    'Simple string item',
  ],
  button: 'Next',
}
```

### `form` — Form Slide
```typescript
{
  extends: 'form',
  title: 'Sign Up',
  form: [
    { id: 'name', type: 'text', placeholder: 'Your name' },
    { id: 'age', type: 'number', placeholder: 'Your age' },
    { id: 'agree', type: 'checkbox', placeholder: 'I agree to terms' },
  ],
  button: { content: 'Continue', to: '/paywall' },
}
```

### `paywall` — Product Selection (horizontal cards)
```typescript
{
  extends: 'paywall',
  path: '/paywall',
  title: 'Choose Your Plan',
  products: [
    { id: 'basic', title: 'Basic', description: '$5/month', price: 5 },
    { id: 'pro', title: 'Pro', description: '$10/month', price: 10, discount: 'Best Value' },
  ],
  mainButtonText: 'Buy for {price}',
  links: [{ text: 'Privacy Policy', href: 'https://...' }],
  popup: {
    type: 'web',
    buttons: [
      { id: 'telegram_payments', text: 'Telegram Pay', type: 'default' },
      { id: 'wallet_pay', text: '👛 Wallet Pay', type: 'default' },
    ],
  },
}
```

### `paywall_single` / `paywall_row` — Single/Grid variants

## Media Types

| Type | Config |
|------|--------|
| Image | `{type: 'image', src: import('./img.webp')}` |
| Sticker | `{type: 'sticker', src: import('./duck.tgs'), size: 250}` |
| Video | `{type: 'video', src: import('./vid.mp4'), poster: import('./poster.webp')}` |
| Icon | `{type: 'icon', src: import('./icon.svg'), size: 30}` |
| Emoji | `{type: 'emodji', src: '💳'}` |

## Button Actions

```typescript
button: 'Next'                                    // Next slide
button: { content: 'Go to Paywall', to: '/paywall' }  // Navigate to path
```

## Bot Integration (Python)

```python
from telegram import KeyboardButton, WebAppInfo, ReplyKeyboardMarkup

async def start(update, context):
    url = f"https://your-app.github.io?language_code={update.effective_user.language_code}"
    reply_markup = ReplyKeyboardMarkup.from_button(
        KeyboardButton(text="🌈 Onboarding", web_app=WebAppInfo(url=url))
    )
    await update.message.reply_text("Tap below:", reply_markup=reply_markup)
```

### Receiving Data
```python
async def web_app_data(update, context):
    data = json.loads(update.effective_message.web_app_data.data)
    product = data.get('product')
    form = data.get('form')
    payment_method = product.get('payment_method')  # 'telegram_payments' | 'wallet_pay'
```

### Telegram Payments
```python
await context.bot.send_invoice(
    chat_id=update.effective_chat.id,
    title=product['title'],
    description=product['description'],
    payload=product['id'],
    provider_token=TELEGRAM_PAYMENTS_TOKEN,
    currency=product['currency'],
    prices=[LabeledPrice(label=product['title'], amount=int(product['price'] * 100))],
)
```

### Wallet Pay
```python
async with httpx.AsyncClient() as client:
    response = await client.post(
        "https://pay.wallet.tg/wpay/store-api/v1/order",
        headers={"Wpay-Store-Api-Key": WALLET_PAY_TOKEN},
        json={"amount": {"amount": product['price'], "currencyCode": product['currency']},
              "externalId": str(uuid.uuid4()), "description": product['title'],
              "customerTelegramUserId": update.effective_user.id}
    )
    order_url = response.json()['data']['payLink']
```

## Localization

```typescript
// config.ts
locale: { fallback: 'en', en: import('./locales/en.json'), ru: import('./locales/ru.json') }
currencyConfig: { currency: '_currency', align: '_align' }

// en.json: {"_welcome": "Welcome!", "_currency": "USD", "_price": 10}
// ru.json: {"_welcome": "Добро пожаловать!", "_currency": "RUB", "_price": 1000}
```

## Deployment

1. Fork repo → Enable GitHub Pages (Settings → Pages → `gh-pages`)
2. Push → auto-builds to `https://<user>.github.io/<repo>`
3. Set `bot/.env`: `BOT_TOKEN`, `TELEGRAM_PAYMENTS_TOKEN`, `WALLET_PAY_TOKEN`

## Dev Commands

```bash
npm run dev          # Base app
npm run dev:ai       # AI example
npm run build        # Production build
npm run build:all    # All apps
npm run compress     # Compress images
npm run dev:bot      # Python bot
```

## Best Practices

- Images: WebP, use `npm run compress`
- Max 7-8 slides per onboarding
- Always end with paywall
- Include privacy/terms links
- Test in real Telegram app (payments don't work in test mode)
- Use `theme: 'auto'` for Telegram color scheme

## Quick Start Template

```typescript
export default defineConfig({
  theme: 'auto',
  pages: [
    {
      slides: [
        { media: {type:'sticker', src: import('./stickers/hello.tgs'), size: 250},
          title: 'Welcome', description: 'Start here', pagination: 'count', button: 'Next' },
        { extends: 'form', title: 'Setup',
          form: [{id:'name', type:'text', placeholder:'Your name'}],
          button: {content: 'Continue', to: '/paywall'} },
      ]
    },
    { extends: 'paywall', path: '/paywall', title: 'Get Premium',
      products: [{id:'monthly', title:'Monthly', description:'$9.99/mo', price: 9.99}],
      mainButtonText: 'Subscribe for {price}',
      links: [{text:'Terms', href:'https://example.com/terms'}] }
  ]
});
```
