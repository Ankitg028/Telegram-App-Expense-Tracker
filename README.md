# Telegram App Expense Tracker

A Telegram-based personal expense tracker with dashboard, reporting, and export features.

## Features

- Track daily expenses from Telegram messages
- Store expense data locally
- Export reports and analytics
- Includes dashboard and parser services

## Getting Started

1. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Copy or update `config.json` with your Telegram bot token and settings.
4. Run the application or bot as needed.

## Project Structure

- `app.py` - Main application entry point
- `bot.py` - Telegram bot integration
- `dashboard.py` - Expense dashboard logic
- `db.py` - Database helpers
- `parser.py` - Expense parsing logic
- `services/` - Service layer implementations
- `models/` - Data models
- `tests/` - Unit tests
- `assets/` - Static asset files and mappings

## License

This project is licensed under the MIT License.
