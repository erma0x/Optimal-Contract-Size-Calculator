# Optimal Contract Size Calculator

A professional GUI application for calculating optimal futures contract sizes based on risk management parameters.

![](./example.png)

## Description

This trading tool helps traders determine the optimal number of contracts to trade while maintaining proper risk management. It calculates the maximum position size based on:

- Account capital
- Maximum acceptable loss per trade
- Entry price
- Stop loss level
- Take profit target

## Features

- 🎨 **Modern Dark Theme UI** - Easy on the eyes for extended use
- 📊 **Real-time Calculations** - Instant results as you input your trade parameters
- ✅ **Input Validation** - Automatic checks for logical price levels
- 📈 **Risk/Reward Ratio** - Displays the R:R ratio for each trade setup
- 🎯 **Dual Position Sizing** - Shows calculations for both full and reduced contract sizes
- 💰 **P&L Projections** - Clear display of potential profits and losses

## Configuration

The application is pre-configured for **MNQ (Micro Nasdaq-100 E-mini Futures)** with the following default settings:

```python
ASSET = "MNQ"
US_DOLLAR_PER_TICKS = 0.5  # $0.50 per tick
TICKS_PER_POINT = 4
MAX_LOSS_SINGLE_TRADE = -100  # Maximum loss of $100 per trade
CAPITAL = 150_000  # $150,000 account size
```

### Customization

You can easily modify these parameters in the code to match your:
- Trading instrument (ES, NQ, YM, RTY, etc.)
- Account size
- Risk tolerance
- Tick values

## Requirements

- Python 3.7 or higher
- tkinter (included with Python standard library)

## Installation

1. Ensure Python is installed on your system:
   ```bash
   python --version
   ```

2. Clone or download this repository

3. No additional dependencies required - tkinter comes with Python!

## Usage

### Running the Application

```bash
python app.py
```

Or on some systems:

```bash
python3 app.py
```

### How to Use

1. **Select Trade Type**: Choose Long or Short
2. **Enter Price Levels**:
   - Entry Price: Your planned entry point
   - Stop Loss Price: Your risk management exit
   - Take Profit Price: Your profit target
3. **Click Calculate**: View optimal contract size and projections
4. **Analyze Results**: Review the detailed breakdown including:
   - Optimal number of contracts
   - Tick distances for TP and SL
   - Maximum potential loss and profit
   - Risk/Reward ratio

### Understanding the Results

The calculator shows two columns of numbers:
- **Left column**: Results for the calculated optimal contracts
- **Right column**: Results for one contract less (conservative sizing)

This allows you to choose between maximum position sizing and a slightly more conservative approach.

## Risk Management

This tool enforces proper risk management by:
- Never exceeding your specified maximum loss per trade
- Automatically calculating position sizes based on your stop loss distance
- Warning you if price levels are illogical
- Showing exact dollar amounts at risk

## Example Trade Setup

**Long Trade Example:**
- Entry: 21,000
- Stop Loss: 20,980 (20 points = 80 ticks)
- Take Profit: 21,040 (40 points = 160 ticks)
- Result: Shows optimal contracts to risk $100 maximum

## Important Notes

⚠️ **Risk Warning**: Trading futures involves substantial risk of loss. This calculator is a tool to help with position sizing but does not guarantee profits or prevent losses.

📌 **Always verify**:
- Your broker's contract specifications
- Current margin requirements
- Commission costs
- Slippage considerations

## License

Free to use and modify for personal trading.

## Disclaimer

This software is for educational purposes only. The author assumes no responsibility for trading losses. Always practice proper risk management and never risk more than you can afford to lose.

## Support

For issues or suggestions, please open an issue in the repository.

---

**Happy Trading! 📈**