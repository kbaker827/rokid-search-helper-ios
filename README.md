# Rokid Search Helper iOS

[![Buy Me a Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/goofoo)


> **🔵 Connectivity Update — May 2025**
> The glasses connection has been migrated from **raw TCP sockets** to
> **Bluetooth via the Rokid AI glasses SDK** (`pod 'RokidSDK' ~> 1.10.2`).
> No Wi-Fi port forwarding is needed. See **SDK Setup** below.

iOS companion search assistant for Rokid AR glasses.  
Converted from the [Android original](https://github.com/zxy7906052/RokidSearchHelper).

## What it does

- Type any question into the search bar
- Gets instant answers from **DuckDuckGo Instant Answers** (free, no API key needed)
- Falls back to an **OpenAI-compatible AI** if no instant answer is found (optional, configurable)
- Results are displayed in a **glasses-optimized high-contrast card** (large font, dark background, green border)
- Search history is saved locally
- Results are also broadcast via **TCP on port 8081** for future custom glasses-side companion apps

## Android vs iOS differences

| Feature | Android original | iOS version |
|---------|-----------------|-------------|
| Glasses connection | Rokid CxrApi SDK (Bluetooth) | TCP Wi-Fi server on port 8081 |
| Custom UI on glasses | `CxrApi.openCustomView(json)` | Not available (CxrApi is Android-only) |
| Search | Hardcoded demo answer | Real DuckDuckGo + AI answers |
| Audio from glasses | `CxrApi.openAudioRecord()` | Not available |

> The Rokid CxrApi SDK is proprietary Android-only. On iOS, results are displayed on the phone screen in a glasses-friendly format. A custom glasses-side companion app could connect to the TCP server on port 8081 to receive results.

## File Reference

| File | Purpose |
|------|---------|
| `Data/Settings.swift` | `Settings` struct + `SettingsStore` (UserDefaults persistence) |
| `Data/SearchHistory.swift` | `SearchEntry` model + `SearchHistory` (last 50 entries) |
| `Service/DuckDuckGoService.swift` | DuckDuckGo Instant Answers API (Abstract, Answer, Definition, RelatedTopics) |
| `Service/OpenAiSearchService.swift` | OpenAI-compatible chat completions for AI fallback |
| `Glasses/GlassesDisplayServer.swift` | `NWListener` TCP server, broadcasts results as JSON on port 8081 |
| `ViewModel/SearchViewModel.swift` | Orchestrates search pipeline, updates history, broadcasts to glasses |
| `UI/ContentView.swift` | TabView root: Search / History / Settings |
| `UI/SearchView.swift` | Search bar + result display + recent history chips |
| `UI/ResultCardView.swift` | High-contrast answer card (configurable font size & contrast) |
| `UI/HistoryView.swift` | Scrollable history list with tap-to-re-search |
| `UI/SettingsView.swift` | Display options, AI API key, glasses TCP info |

## Xcode Setup

1. Open `RokidSearchHelper.xcworkspace` in Xcode 15+ (after running `pod install`) 15+
2. Select your Team under **Signing & Capabilities**
3. Build & run on iPhone (iOS 16+)

No third-party dependencies — uses only:
- `Network.framework` — NWListener TCP server
- `Foundation` — URLSession for DuckDuckGo and OpenAI APIs

## Search pipeline

```
Query
  └─ DuckDuckGo Instant Answers (free, always tried first)
       └─ AbstractText (Wikipedia summary)
       └─ Answer (instant facts)
       └─ Definition
       └─ RelatedTopics[0]
  └─ OpenAI-compatible fallback (optional, requires API key)
  └─ "No answer found" error state
```

## Data sent to the glasses

```json
{ "type": "search_result", "query": "...", "answer": "...", "source": "..." }
{ "type": "clear" }
```

## SDK Setup

The glasses now connect over **Bluetooth via the Rokid AI glasses SDK** — no Wi-Fi port or TCP server needed.

The only thing left for each app is filling in the three credential constants (`kAppKey`, `kAppSecret`, `kAccessKey`) from [account.rokid.com/#/setting/prove](https://account.rokid.com/#/setting/prove), then running `pod install`.

1. **Get credentials** at <https://account.rokid.com/#/setting/prove> and paste them into the glasses Swift file:
   ```swift
   private let kAppKey    = "YOUR_APP_KEY"
   private let kAppSecret = "YOUR_APP_SECRET"
   private let kAccessKey = "YOUR_ACCESS_KEY"
   ```

2. **Install CocoaPods dependencies** from the repo root:
   ```bash
   pod install
   open *.xcworkspace   # always open the .xcworkspace, not .xcodeproj
   ```

3. *(Glasses now connect automatically over Bluetooth — no TCP port needed.)*

