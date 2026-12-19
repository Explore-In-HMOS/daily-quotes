# Daily Quotes

Smart wearable (HarmonyOS watch) quote reader. After an animated splash screen, a swiper shows the built-in quotes (seven, in fixed order) filtered by category (all, motivation, wisdom, life, success, courage). Each quote can be marked as a favorite; a favorites page lists them in their own swiper, and a settings page switches font size (small, medium, large) and light or dark colors. Favorites, settings and the selected category are stored in local preferences. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; `SplashPage` hosts a `Navigation`, the other pages are `NavDestination`s from the router map |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | ArkData preferences (`@ohos.data.preferences`), Ability Kit, ArkUI (`Swiper`, `animateToImmediately`) |
| Permissions | None |
| Bundle | `com.hmosdemos.wearable.daily_quotes` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/entryability/EntryAbility.ets` | Loads `pages/SplashPage`, seeds `AppStorage` defaults, loads preferences into `AppStorage` |
| `entry/src/main/ets/pages/SplashPage.ets` | Icon animation, then `pushPathByName('QuotePage')` |
| `entry/src/main/ets/pages/QuotePage.ets` | Category chips, quote swiper, favorite toggle, links to Favourites and Settings |
| `entry/src/main/ets/pages/FavouriteQuotesPage.ets` | Swiper of favorite quotes |
| `entry/src/main/ets/pages/SettingsPage.ets` | Font size and theme buttons, saved with `putSettings` |
| `entry/src/main/ets/viewmodel/DailyQuoteViewModel.ets` | Quote data (`DAILY_QUOTE_DATA`), category filter, favorites lookup, `getDailyQuote` (by weekday; not used by any page) |
| `entry/src/main/ets/model/DailyQuoteModel.ets` | `DailyQuoteModel` and `QuoteCategory` |
| `entry/src/main/ets/common/utils/Preferences.ets` | `PreferencesModule` singleton over the `dailyquotes.db` preferences file: keys `favourites`, `fontSize`, `themeMode`, `selectedCategory` |
| `entry/src/main/resources/base/profile/route_map.json` | `QuotePage`, `FavouriteQuotesPage`, `SettingsPage` routes |

## State

- `AppStorage` keys shared by the pages: `context`, `fontSizeSetting`, `themeModeSetting`, `isDarkMode`, `favouriteQuotesIDs`, `selectedCategory`. Pages bind them with `@StorageLink`; write changes back through `PreferencesModule` so they survive a restart.
- A new quote needs a unique `id` in `DAILY_QUOTE_DATA`; favorites are stored by id.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
