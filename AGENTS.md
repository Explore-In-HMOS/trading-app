# Trading Wearable App

Smart watch market quotes demo with mock data. A home page shows market sentiment (UP, DOWN or MIXED), the top 5 movers, a watchlist preview and quick actions; further pages are the watchlist (search and add sheet, remove), a symbol detail page (price, sparkline, high/low, add to watchlist, create alert) and price alerts (ABOVE/BELOW targets with a 30 s cooldown, in-app banner, trigger history). Prices for 15 fictional symbols move randomly every 2 s; the phone sync is simulated. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

|  |  |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `routeMap` builder; singleton services and stores |
| SDK | HarmonyOS 6.1.0(23) target, 6.0.0(20) compatible (`build-profile.json5`); hvigor model 6.1.0 |
| Kits | ArkData (`@ohos.data.preferences`, store `watch_quotes_prefs`), Crypto Architecture Kit (random numbers), ArkUI, Ability Kit |
| Permissions | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| entry/src/main/ets/pages/Index.ets | `NavigationRouter` entry: pushes `HomePage`, routes `WatchlistPage`, `SymbolDetailPage`, `AlertsPage` |
| entry/src/main/ets/pages/ | The four `NavDestination` pages; each takes its stack in `onReady` |
| entry/src/main/ets/services/QuoteService.ets | Mock quote engine: 2 s `setTimeout` ticks, subscribers, search; `changePct` is the change since the last tick |
| entry/src/main/ets/services/AlertEngine.ets | Checks alerts on every tick; haptic feedback is a stub |
| entry/src/main/ets/services/MockSyncService.ets | Simulated phone sync: 80% approved, 10% rejected, 10% timeout |
| entry/src/main/ets/store/ | `WatchlistStore`, `AlertStore`, `SettingsStore` (Preferences), `StoreProvider.initialize` |
| entry/src/main/ets/components/ | `QuoteRow`, `Sparkline` (Canvas), `SectionHeader`, overlay sheets `AddSymbolSheet`, `EditAlertSheet`, `SyncStatusSheet`, `InAppBanner` |
| entry/src/main/ets/model/ | `Asset`, `PriceAlert` (JSON round trip), `Types`, `Formatters` |

## Gotchas

- The overlay sheets are always mounted and shown with `if (this.visible)`. Their `aboutToAppear` runs once at page build, when `visible` is still false, so work placed there (starting the sync, the banner timer, prefilling the alert symbol) does not run when the sheet opens. Use `@Watch` on `visible` or create the sheet conditionally.
- `SymbolDetailPage` reads its `symbol` param in `onPageShow`, which a `@Component` inside `NavDestination` does not receive; read it in `onReady` from `context.pathInfo.param`.
- The company names are deliberate parodies; prices are not real market data.

## Build and run

1. Open the repository root in DevEco Studio 6.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a Huawei watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
