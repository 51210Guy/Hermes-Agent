# Hermes-Trading Integration Plan

## Installation Status

- **OS:** Red Hat Enterprise Linux 10.1
- **Available:** curl, python3, 31G disk, 5.2G RAM
- **Missing (require sudo):** git, node, npm, docker
- **Hermes Source:** `/home/alpha-engine/Hermes Agent/hermes-source/` (extracted tarball - manual install path)
- **Trading Agent:** `/home/alpha-engine/Trading Agent/` (existing, with paper trading + Telegram approval)

## Integration Architecture

### Safety Rules (Preserved)
1. **Paper trading only** - Alpaca paper endpoint enforced via `validate_paper_trading_only()`
2. **Telegram approval required** - No direct order submission; trades route through existing `ApprovalManager`
3. **Risk controls intact** - `RiskManager.validate_trade_with_reason()` validates all proposals
4. **API keys in .env** - Never hardcoded in source

### Flow
```
Hermes (via skill/command) → hermes_integration.propose_trade() → RiskManager validation → Telegram approval → Paper order
```

## Files Created

### `/home/alpha-engine/Trading Agent/hermes_integration.py`
Integration module with functions for Hermes to safely interact with trading bot:
- `validate_paper_trading_only()` - Confirms Alpaca paper endpoint
- `propose_trade(symbol, action, reasoning)` - Creates trade proposal (runs through RiskManager)
- `check_risk_limits(symbol)` - Returns current account/risk state
- `get_account_status()` - Returns market hours and account info

### `/home/alpha-engine/Trading Agent/tests/test_hermes_integration.py`
Tests covering:
- Paper trading enforcement
- Risk check integration
- Missing API key handling
- Daily loss limit detection
- Account status queries

## Test Results
```
tests/test_hermes_integration.py: 10 passed ✓
tests/test_risk_manager.py: 10 passed ✓
tests/test_position_sizing.py: 9 passed ✓
```

## Status: COMPLETE

## Hermes Configuration

### Required Environment Variables (`.env`)
```
OPENROUTER_API_KEY=your_key_here
```

### Optional (matches trading bot)
```
TELEGRAM_BOT_TOKEN=your_bot_token
TELEGRAM_CHAT_ID=your_chat_id
```

## Usage from Hermes

### Option 1: CLI Command (after Hermes installed)
```bash
hermes run python /home/alpha-engine/Trading\ Agent/hermes_integration.py \
  propose_trade --symbol AAPL --action BUY --reasoning "Bullish breakout"
```

### Option 2: Via Skill (recommended)
Create `~/.hermes/skills/trading/skill.md`:
```markdown
---
name: trading-integration
description: Query and propose trades to the trading bot; Telegram approval required.
version: 1.0.0
author: Your Name
---

## Commands

- `propose_trade(symbol, action, reasoning)` - Propose trade through risk controls
- `check_risk_limits(symbol)` - Check current account risk state
- `get_account_status()` - Get market status and account info

## Safety
All trades require Telegram approval. Paper trading only.
```

## Troubleshooting

### PATH Issues
- Hermes command will be at `~/.local/bin/hermes` or `/usr/local/bin/hermes`
- If `hermes: command not found`:
  - Check `$PATH` includes `~/.local/bin`
  - Add: `export PATH="$HOME/.local/bin:$PATH"` to `~/.bashrc`

### API Key Issues
- Ensure `.env` has `OPENROUTER_API_KEY` set
- Verify trading bot has valid Alpaca paper credentials in its `.env`
- Check Telegram credentials if using notifications

### Provider Config Issues
- Hermes uses OpenRouter by default (set `OPENROUTER_API_KEY`)
- Configure model in `~/.hermes/config.yaml`:
  ```yaml
  model:
    default: "anthropic/claude-opus-4"
  ```

### Port/UI Issues
- Hermes TUI/CLI runs on current terminal (no network port by default)
- Gateway mode (Telegram/Discord) runs on configurable port (see `gateway.port` in config.yaml)
- Dashboard runs on `http://localhost:3000` when started with `hermes dashboard`

### Dependency Conflicts
- Hermes uses its own venv at `~/.hermes/hermes-agent/.venv` (or user-specified)
- Trading bot uses its own venv at `/home/alpha-engine/Trading Agent/.venv`
- No shared dependencies required - integration uses system Python with path injection

## Next Steps
1. Run `scripts/run_tests.sh tests/test_hermes_integration.py -q` to verify integration tests
2. Install Hermes when git/sudo becomes available, or use manual Python import approach
3. Create Hermes skill file in `~/.hermes/skills/trading/` for easy access