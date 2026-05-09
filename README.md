# THE CODE ARCHITECT V2.0

**Forging Elite Trading Algorithms**

A sophisticated web application for generating AI prompts AND live MQL5 code for Expert Advisors in algorithmic trading.

## 🆕 What's New in V2.0

- **Dual-Tab Output System**: Switch between AI Blueprint prompts and instant MQL5 code
- **Live MQL5 Code Generator**: See functional, production-ready MQL5 code in real-time
- **Syntax Highlighting**: Beautiful code display with VS Code Dark Plus theme
- **Matrix Background Effect**: Subtle animated grid for that underground tech aesthetic
- **Enhanced Copy System**: "Copied to Vault" animations for both tabs
- **Strategy-Specific Logic**: Dynamic code generation based on selected indicators

## Features

### 🎨 Dark Luxury Theme
- Mafia elegance with champagne gold (#D4AF37) accents
- Deep matte black (#050505) background
- Blood red (#8B0000) warnings
- Glassmorphism cards with sharp corners

### 📊 Multiple Trading Strategies
- **Trend Following**: EMA crossovers and momentum-based entries
- **Martingale**: Position sizing with loss recovery logic
- **Grid Trading**: Multi-level order placement
- **Mean Reversion**: Bollinger Bands and statistical analysis

### ⚙️ Risk Management
- Configurable base lot size
- Maximum drawdown limits with automatic trading halt
- Trailing stop implementation
- Position sizing controls

### 📈 Technical Indicators
- EMA Cross (12/26 periods)
- RSI Filter (14 period)
- Bollinger Bands (20 period, 2 std dev)
- Dynamic integration based on selection

### ✨ Advanced Features
- Smooth animations powered by Framer Motion
- Tab switching with fade transitions
- One-click copy to clipboard
- Fully responsive design
- Line-numbered code display

## Tech Stack

- **Next.js 14** - React framework with App Router
- **TypeScript** - Type safety
- **Tailwind CSS** - Utility-first styling
- **Framer Motion** - Smooth animations
- **Lucide React** - Beautiful icons
- **React Syntax Highlighter** - Code syntax highlighting

## Getting Started

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build for Production

```bash
npm run build
npm start
```

## Usage

### 1. Configure Your Strategy
- Select a trading strategy (Trend Following, Martingale, Grid, Mean Reversion)
- Set risk parameters (lot size, max drawdown, trailing stop)
- Toggle technical indicators (EMA, RSI, Bollinger Bands)
- Add custom requirements in the text area

### 2. Generate
Click **"Generate Blueprint"** to create both:
- **AI Blueprint Tab**: Detailed prompt for LLMs (GPT-4, Gemini, Claude)
- **Instant MQL5 Tab**: Functional MQL5 Expert Advisor code

### 3. Use the Output
- **AI Blueprint**: Copy and paste into ChatGPT/Gemini for enhanced code generation
- **Instant MQL5**: Copy the code directly into MetaTrader 5 Editor and compile

### 4. Test & Deploy
- Test in MT5 Strategy Tester with historical data
- Optimize parameters for your trading style
- Deploy to demo account first
- Monitor performance before live trading

## Code Structure

```
app/
├── page.tsx              # Main application component
├── layout.tsx            # Root layout with fonts
├── globals.css           # Global styles and animations
└── utils/
    └── mql5Generator.ts  # MQL5 code generation logic
```

## MQL5 Code Features

The generated MQL5 code includes:

- ✅ Proper OnInit/OnDeinit/OnTick structure
- ✅ Risk management with drawdown checks
- ✅ Trailing stop implementation
- ✅ Strategy-specific entry/exit logic
- ✅ Indicator integration (when selected)
- ✅ Error handling and logging
- ✅ Position management functions
- ✅ Modular, well-commented code
- ✅ Input parameters for optimization
- ✅ Magic number for trade identification

## Customization

### Adding New Strategies

Edit `app/utils/mql5Generator.ts` and add your strategy logic to the `generateStrategyLogic` function.

### Changing Theme Colors

Edit `tailwind.config.ts`:

```typescript
colors: {
  'matte-black': '#050505',
  'champagne-gold': '#D4AF37',
  'blood-red': '#8B0000',
}
```

## Warning

⚠️ **CRITICAL DISCLAIMER**

Trading involves substantial risk of loss. This tool generates code templates and prompts for educational purposes. Always:

- Test thoroughly in demo accounts
- Understand the code before deploying
- Never risk more than you can afford to lose
- Consult with financial advisors
- Monitor your trading systems continuously

The developers assume no liability for trading losses.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

MIT License - feel free to use this for your projects.

## Support

For issues or questions, please open an issue on GitHub.

---

**Built with 🖤 by The Code Architect**

*"In the shadows of the market, only the prepared survive."*
