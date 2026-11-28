# ❖ Sticker Studio UI Kit & Bot

A modern, modular Telegram Bot UI Kit built with **Aiogram 3**, featuring clean breadcrumb navigation, monochrome Glyphy symbols, structured card layouts, and dynamic randomized color-role buttons.

---

## ✦ Features & How It Works

### 1. Structured Message Cards & Breadcrumbs
Every screen in the application uses a unified layout engine (`card()` and `stage()`) to keep users oriented:
* **Breadcrumb Trails:** Automatically renders navigation paths (e.g., `⌂ Home ✦ ✐ Editor ✦ ↻ Replace`).
* **Visual Dividers & Progress Tracks:** Uses clean Unicode/Glyphy symbols (`✧┄┄┄┄✧`, `◆ ◇ ◇`, `▰▱`) for step tracking, loading spinners, and ETA progress bars without visual clutter.

### 2. Button Color Roles & Dynamic Randomization
Buttons are assigned semantic UI roles passed via Telegram's `style` parameter (gracefully falling back to default buttons on unsupported clients):
* **`PRIMARY` (Blue):** Main screen actions (e.g., *Create pack*, *Edit active pack*).
* **`SUCCESS` (Green):** Confirmations, active toggles, and positive actions (e.g., *Add stickers*, *Clone & edit*).
* **`DANGER` (Red):** Destructive or irreversible actions (e.g., *Delete sticker*, *Delete pack*).
* **`NAV` (Grey):** Back buttons, cancellations, and secondary navigation.
* **Dynamic Random Color Button (`random_color_btn`):** A specialized helper that assigns a random semantic color role (`primary`, `success`, `danger`, or `nav`) every time a keyboard is rendered, keeping interactive action buttons visually dynamic.

---

## ⚙ Requirements

* **Python:** `3.10+`
* **Core Dependencies:**
  * `aiogram>=3.4.0` (Telegram Bot API framework)
  * `python-dotenv>=1.0.0` (Environment variable management)
  * `Pillow>=10.0.0` *(Optional/Recommended if running image resizing for 512×512 stickers and 100×100 icons)*

---

## 🔑 Environment Variables (`.env`)

Create a `.env` file in the root directory of your project and configure the following variables:

```env
# Required: Your Telegram Bot Token from @BotFather
BOT_TOKEN=1234567890:ABCdefGHIjklMNOpqrsTUVwxyz

# Required: Comma-separated Telegram User IDs for Admin access
ADMIN_IDS=123456789,987654321

# Optional: Sticker processing defaults
DEFAULT_EMOJI_MODE=ask        # Options: ask, random, manual
DEFAULT_FRAME_MODE=fit        # Options: fit, pad, rounded
MAX_BULK_QUEUE=50             # Maximum items allowed in the bulk queue

# Optional: Webhook configuration (leave blank for Long Polling)
WEBHOOK_URL=
WEBHOOK_PATH=/webhook
WEBAPP_HOST=0.0.0.0
WEBAPP_PORT=8080
```

---

## ✐ How to Use (`ui_kit.py`)

Import the layout functions and keyboard builders directly into your Aiogram handlers:

```python
from aiogram import Router, F
from aiogram.filters import CommandStart
from aiogram.types import Message
import ui_kit as ui

router = Router()

@router.message(CommandStart())
async def cmd_start(message: Message):
    # Build a structured card layout
    text = ui.card(
        icon="❖",
        title="Sticker Studio",
        trail=["home"],
        body=ui.info("Welcome! Select an action below to manage your sticker packs."),
        hint="Use the dynamic button below to explore random features."
    )
    
    # Attach the home keyboard (includes the randomized color button)
    keyboard = ui.home_kb(open_url="https://t.me/addstickers/example_pack")
    
    await message.answer(text=text, reply_markup=keyboard, parse_mode="HTML")
```

### Creating Custom Dynamic Buttons
To add a button whose color changes on every render:

```python
# Picks randomly between Role.PRIMARY, Role.SUCCESS, Role.DANGER, and Role.NAV
dynamic_btn = ui.random_color_btn("⚡ Surprise Action", cb="act:surprise")
```

---

## ⤓ Local Setup & Deployment

### Local Development (Long Polling)
1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/sticker-studio-ui.git
   cd sticker-studio-ui
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install aiogram python-dotenv Pillow
   ```

4. **Configure environment variables:**
   ```bash
   cp .env.example .env
   # Edit .env and insert your BOT_TOKEN and ADMIN_IDS
   ```

5. **Run the bot:**
   ```bash
   python main.py
   ```

### Production Deployment (Docker)
For reliable 24/7 hosting on VPS providers (Ubuntu/Debian), Railway, Render, or Fly.io:

1. **Create a `Dockerfile`:**
   ```dockerfile
   FROM python:3.11-slim

   WORKDIR /app
   COPY requirements.txt .
   RUN pip install --no-cache-dir -r requirements.txt

   COPY . .

   CMD ["python", "main.py"]
   ```

2. **Build and run the container:**
   ```bash
   docker build -t sticker-studio-bot .
   docker run -d --name sticker-bot --restart unless-stopped --env-file .env sticker-studio-bot
   ```

---

## ❏ Project Structure

```text
├── ui_kit.py          # Core UI components, Glyphy icons, cards, and keyboards
├── main.py            # Bot entry point and dispatcher initialization
├── handlers/          # Command and callback query handlers
├── .env.example       # Template for environment variables
├── requirements.txt   # Python package dependencies
└── README.md          # Project documentation
```

---

## ◈ License

Distributed under the MIT License. See `LICENSE` for more information.
