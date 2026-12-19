# Technical Walkthrough — How This Assignment Was Built

Use this if reviewers ask: *“How did you build this?”* / *“Explain your architecture.”*  
Speak naturally; don’t read word-for-word.

**Length if spoken:** ~3–5 minutes

---

## 1. One-line summary

> “It’s a Flutter app with BLoC, a shared mock market-data feed, and SharedPreferences persistence. Four features share one price source and one portfolio store.”

---

## 2. Architecture (draw this verbally)

```
UI (screens/widgets)
    ↓ events
BLoC (WatchlistBloc, PortfolioBloc)
    ↓
Repositories (Watchlist, Portfolio) → SharedPreferences
    ↑
MarketDataFeed ← single source of LTP for everyone
```

**Say:**
> “UI never owns prices. Every live number comes from `MarketDataFeed`. Watchlists only store **symbols**. Portfolio stores cash, holdings, and orders. That keeps bindings correct after reorder and keeps the same stock in sync across screens.”

---

## 3. Core building blocks

### Mock market feed (`MarketDataFeed`)
- Timer emits ticks in round-robin across the 10 stocks  
- Each symbol has a `ValueNotifier<StockQuote>`  
- UI uses `ValueListenableBuilder` → **only that row rebuilds**  
- Tick rate presets: Normal / Busy / Stress (~50 ticks/sec)  
- Feed is created once in `main.dart` and injected with `RepositoryProvider` — survives tab switches  

### Money (`Money` in paise)
- All money is **integer paise** (₹1 = 100)  
- Order value = `ltp.paise * qty` — no float drift on screen  
- Display formats as `₹x.xx` from integers  

### Stock universe
- Fixed 10 symbols from the brief in `StockUniverse`  
- Picker and feed only allow those  

---

## 4. Feature-by-feature (technical)

### Feature 1 — Watchlists
- `Watchlist` model = `{ id, name, List<String> symbols }`  
- `WatchlistBloc`: create / rename / delete / select / add / remove / reorder  
- Persist JSON via `WatchlistRepository` + SharedPreferences  
- Rows = `LivePriceCell` keyed by **symbol** (not list index) → reorder can’t show wrong tick  
- Same symbol in two lists → same notifier → identical LTP  

### Feature 2 — Live Prices
- `LivePricesScreen` lists all 10 symbols with the same cell widget  
- Flash color from **tick direction** (new LTP vs previous LTP), not day change  
- Stress mode = same feed `updateConfig(MarketFeedConfig.stress)`  
- `IndexedStack` bottom nav keeps screens mounted; feed never stops  

### Feature 3 — Buy/Sell
- `OrderExecutor` = pure Dart validation + apply (easy to unit test)  
- Validate: whole qty only, buy ≤ cash, sell ≤ held qty  
- Execute at **LTP snapshot passed at submit** (not a later tick)  
- Buy → deduct cash, create/update holding with **weighted average cost**  
- Sell → credit cash, reduce qty; remove holding at 0  
- `PortfolioBloc` saves after success → confirmation screen  

### Feature 4 — Holdings
- Reads holdings from `PortfolioBloc` (already persisted)  
- `HoldingMetrics` / `PortfolioMetrics` compute value & P&L in paise  
- Summary listens to **all** held symbols’ notifiers → total = sum of rows  
- Sort by P&L / value re-runs when prices move; symbol sort stays static for less rebuild  

---

## 5. Why these decisions (good interview answers)

| Question | Answer |
|----------|--------|
| Why symbols only in watchlists? | So price binding is by symbol. Reorder moves the widget key, not a stale price blob. |
| Why ValueNotifier not setState on whole list? | Under Stress (50+ ticks/s), full-list rebuilds would jank. Per-symbol listeners stay smooth. |
| Why paise not `double`? | Assignment asked for precise money math; floats show ugly errors on qty × LTP. |
| Why pure `OrderExecutor`? | Business rules testable without Flutter widgets; BLoC only orchestrates I/O. |
| Why one feed for the whole app? | Brief required a single source of truth so Watchlist, Live, Ticket, Holdings never diverge. |

---

## 6. Folder map (if they ask “where is X?”)

```
lib/
  core/           → Money, StockUniverse
  data/market/    → MarketDataFeed
  data/models/    → Watchlist, Quote, Order, Holding, Portfolio
  data/portfolio/ → OrderExecutor, HoldingMetrics
  data/repositories/
  bloc/watchlist/ + bloc/portfolio/
  ui/screens/     → HomeShell, Watchlist, LivePrices, Trade, Holdings
  ui/widgets/     → LivePriceCell, LiveHoldingTile, …
test/             → BLoC + executor + metrics + feed tests
```

---

## 7. How to run / verify (short)

```bash
flutter create . --project-name watchlist_app   # if platforms missing
flutter pub get
flutter run -d chrome
flutter test
```

Persistence: kill app → reopen → watchlists + cash + holdings still there.

---

## 8. Closing line

> “I focused on correct realtime bindings under load, precise money handling, and clear separation between feed, portfolio logic, and UI — with unit tests around the risky parts: reorder, orders, and P&L math.”

---

## Quick Q&A cheat sheet

**Q: How do two watchlists show the same live price?**  
A: Both subscribe to `feed.listenable(symbol)` — one notifier.

**Q: What happens on Buy?**  
A: Validate → `orderValue = ltp * qty` → save portfolio → emit `lastOrder` → navigate to confirmation.

**Q: How is average cost updated?**  
A: `(oldQty*avg + buyQty*ltp) / newQty`, rounded to paise.

**Q: Does the feed stop when I leave Live Prices?**  
A: No. Started in `App` and kept alive for the process lifetime.

**Q: Did you use a real API?**  
A: No — mock feed as required by the brief.
