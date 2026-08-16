# PoiseSight

PoiseSight is an AI-native trading intelligence workspace designed to help traders research markets, analyze risk, test ideas, and make more disciplined decisions from one desktop application.

It combines an interactive AI Agent, live market context, visual analysis tools, and broker integrations in a local-first desktop experience.

## What PoiseSight Can Do

### AI Trading Agent

Ask questions in natural language, investigate a symbol, compare scenarios, review risk, or turn a trading idea into a structured analysis. The Agent can use specialized tools, inspect workspace files, and continue multi-step tasks while keeping the analysis visible in the conversation.

### Market and Research Intelligence

PoiseSight connects the Agent to dedicated Server capabilities for:

- Quotes and market snapshots
- Candlesticks and historical price data
- Market calendars, rankings, metrics, and analysis
- Screeners and instrument discovery
- Company profiles, fundamentals, news, and announcements
- Economic and financial calendars
- Options, warrants, and related market data

### Interactive Charts

Create and update interactive candlestick, line, area, and bar charts directly from an Agent conversation. Charts remain available in the workspace so market context and conclusions can be reviewed together.

### Options Payoff Analysis

Visualize option expiration payoff and profit-and-loss scenarios. PoiseSight can compare multiple contracts, separate materially different positions, and help explain risk, breakeven levels, and possible outcomes.

### Broker Connections

Connect multiple named broker accounts from the application settings:

- `longbridge` provides approved read-only account, asset, watchlist, alert, sharelist, and owned-topic research capabilities.
- Tiger OpenAPI supports account and position queries, plus explicitly requested paper-account trading.

Broker credentials are encrypted and stored locally. Tiger production-account writes are blocked by the desktop runtime.

### Local Workspace and Extensibility

The Agent works inside a dedicated local workspace and can use files, Skills, and bundled Plugins. Optional shell access is disabled by default and can be enabled explicitly for trusted workspaces.

## Privacy and Security

- Broker credentials remain on the local device.
- Upstream model credentials are managed by the Server and are not stored in the desktop client.
- Model requests use `store: false`.
- File tools are restricted to the configured Agent workspace.
- High-risk production trading operations are restricted at the desktop runtime layer.

## Architecture

```text
React + TypeScript interface
            |
         Tauri IPC
            |
      Rust desktop core
            |
  Server APIs + local tools + broker Plugins
```

## Downloads

Download the latest release for your platform from [GitHub Releases](https://github.com/red-chen/PoiseSight/releases/latest):

- macOS — Apple Silicon
- macOS — Intel
- Windows — x64
- Linux — x64 AppImage or Debian package

## Installation Notes

The macOS packages use ad-hoc signatures and are not notarized. The Windows package is not certificate-signed. Your operating system may display a security warning during installation.

## Disclaimer

PoiseSight is a research and decision-support tool. It does not provide financial advice, and no analysis or generated output guarantees investment performance. You are responsible for reviewing all information and trading decisions.

## License

See [LICENSE](./LICENSE).
