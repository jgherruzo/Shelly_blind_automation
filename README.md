# 🪟 Terrace Blind Auto-Protection System
### Shelly Smart Home Challenge 2026 — *Build the Logic*

Automated two-level wind & rain protection for large-format terrace blinds, using a **Shelly 2PM**, **Home Assistant**, **Node-RED**, and **Meteoclimatic** — with Telegram notifications.

---

## 📋 The Problem

After enclosing a terrace, large-format blinds were installed. Due to their size, there is a high risk of a **sail effect** in windy or rainy conditions, which could tear them off and cause significant damage — especially when nobody is home.

---

## 🏗️ Architecture

```
OpenWeatherMap API
        │
        ▼
   [Node-RED]  ──── Forecast analysis (20:30 daily)
        │               • Rain / Drizzle / Snow / Thunderstorm / Wind > 20 m/s
        │
        ├──► Activates Helper: input_boolean.riesgo_meteo
        ├──► Sends Telegram alert to your group
        │
        ▼
[Home Assistant] ──── At 08:30 → if riesgo_meteo ON & blinds > 20%
        │                          → Set blinds to 20% (safety position)
        │
        ├── Meteoclimatic (real-time neighbor station)
        │       • Wind > 25 km/h  ──► Activates input_boolean.riesgo_meteo_alto
        │       • Rain > 1 mm     ──► Activates input_boolean.riesgo_meteo_alto
        │
        └──► riesgo_meteo_alto ON → Close blinds 100%

[Shelly 2PM] ──── Controls blind motor with position precision (%)
```

---

## ⚙️ How It Works

### Level 1 — Preventive (Night Before)

Every evening at **20:30**, a Node-RED flow queries the OpenWeatherMap forecast API and filters the time window between **17:00–21:00 the next day** (the period before returning home).

It checks for: `Rain`, `Drizzle`, `Snow`, `Thunderstorm`, `Wind > 20 m/s`, and `Fog` (on the commute route).

If any threat is detected:
- The helper `input_boolean.riesgo_meteo` is turned **ON**
- A **Telegram message** is sent to the family group

At **08:30** (weekdays and weekends), Home Assistant checks:
1. Is `riesgo_meteo` ON?
2. Are blinds open more than 20%?

If both → blinds are set to **20%** (minimum safe position before leaving home).

### Level 2 — Reactive (Real Time)

Home Assistant monitors a nearby **Meteoclimatic** weather station in real time:
- Wind speed > **25 km/h** → activates `input_boolean.riesgo_meteo_alto`
- Daily precipitation > **1 mm** → activates `input_boolean.riesgo_meteo_alto`

When `riesgo_meteo_alto` turns ON → **immediate full blind closure**.

---

## 🛒 Hardware Required

| Component | Purpose |
|---|---|
| Shelly 2PM | Blind motor controller with position feedback |
| Blind motor | Tubular motor compatible with Shelly 2PM |
| Home Assistant instance | Automation hub (RPi, NUC, VM…) |
| Node-RED | Forecast logic & Telegram notifications |

---

## 📦 Files in This Repository

```
├── flows.json          # Node-RED flow (import via UI)
├── automation.yaml     # Home Assistant automations
└── README.md
```

---

## 🚀 Setup Instructions

### 1. Shelly 2PM — Configure the Blind Motor

1. Connect the Shelly 2PM to your blind motor following the [official wiring guide](https://www.shelly.com/documents/user_guide_shelly_25.pdf).
2. In the Shelly web UI, set **roller mode** and calibrate the motor (open/close limits).
3. Add the Shelly to Home Assistant via the **Shelly integration** (Settings → Integrations → Shelly).
4. Note the entity ID of your cover — it will look like:
   ```
   cover.shellyswitch25_XXXXXXXXXXXX
   ```
   Replace `XXXXXXXXXXXX` with your device's MAC address (visible in the Shelly app).

---

### 2. Meteoclimatic — Find Your Nearest Station

Meteoclimatic is a network of citizen weather stations across Spain. To find the closest one to your home:

1. Go to [https://www.meteoclimatic.net/mapdb/map](https://www.meteoclimatic.net/mapdb/map)
2. Zoom in to your area and click on the nearest station marker.
3. Note the **station code** — it looks like `ESAND2100000021120A` (yours will differ).
4. In Home Assistant, install the **Meteoclimatic integration**:
   - Settings → Integrations → Add integration → search *Meteoclimatic*
   - Enter your station code when prompted.
5. The sensors created will be named like:
   ```
   sensor.meteoclimatic_weather_for_YOUR_STATION_ID_wind_speed
   sensor.meteoclimatic_weather_for_YOUR_STATION_ID_daily_precipitation
   ```
6. Replace `YOUR_METEOCLIMATIC_STATION_ID` in `automation.yaml` with your actual station code (in lowercase with underscores).

---

### 3. Create a Telegram Bot

1. Open Telegram and search for **@BotFather**.
2. Send the command `/newbot` and follow the steps:
   - Choose a name (e.g. *My Home Bot*)
   - Choose a username ending in `bot` (e.g. `myhome_alerts_bot`)
3. BotFather will give you a **token** like:
   ```
   123456789:ABCDefGhIJKlmNoPQRsTUVwxyZ
   ```
   Keep this token — you'll need it in Node-RED.

4. **Get your Chat ID** (for group notifications):
   - Create a Telegram group and add your bot to it.
   - Send any message in the group.
   - Visit this URL in your browser (replace `YOUR_TOKEN`):
     ```
     https://api.telegram.org/botYOUR_TOKEN/getUpdates
     ```
   - Look for `"chat":{"id":` — the value (a negative number for groups) is your **Chat ID**.
   - Replace `YOUR_TELEGRAM_CHAT_ID` in `flows.json` with this number.

---

### 4. Connect Node-RED to Home Assistant

1. In Node-RED, install the palette **`node-red-contrib-home-assistant-websocket`**:
   - Menu → Manage palette → Install → search `home-assistant-websocket`

2. In your flow, double-click any Home Assistant node and click the **pencil icon** next to *Server*.

3. Fill in:
   - **Base URL**: `http://YOUR_HA_IP:8123` (e.g. `http://192.168.1.100:8123`)
   - **Access Token**: Generate a long-lived token in Home Assistant:
     - Profile (bottom left) → Long-lived access tokens → Create token
   - Click **Add** and **Deploy**.

4. The server connection should show **connected** in green on the node.

---

### 5. Configure the Telegram Node in Node-RED

1. Install the palette **`node-red-contrib-telegrambot`**:
   - Menu → Manage palette → Install → search `telegrambot`

2. In the flow, double-click the **Telegram sender** node.

3. Click the pencil icon next to *Bot* and fill in:
   - **Bot name**: Your bot's username
   - **Token**: The token from BotFather

4. In the **`telegram msg`** function node, update the `chatId` field:
   ```javascript
   msg.payload.chatId = YOUR_TELEGRAM_CHAT_ID; // your group chat ID (negative number)
   ```

---

### 6. Import the Node-RED Flow

1. In Node-RED, go to **Menu → Import**.
2. Upload or paste the contents of `flows.json`.
3. Click **Import** → **Deploy**.
4. Check that the OpenWeatherMap node is configured with your API key:
   - Double-click the **openweathermap** node → enter your [OpenWeatherMap API key](https://openweathermap.org/api).

---

### 7. Import Home Assistant Automations

1. In Home Assistant, go to **Settings → Automations → ⋮ Menu → Edit in YAML**.
2. Paste the content of `automation.yaml`, replacing the placeholders:
   - `shellyswitch25_XXXXXXXXXXXX` → your first blind entity ID
   - `shellyswitch25_YYYYYYYYYYYY` → your second blind entity ID (if applicable)
   - `YOUR_METEOCLIMATIC_STATION_ID` → your station code

3. **Create the two helper booleans** (if not already created):
   - Settings → Devices & Services → Helpers → Create helper → Toggle
   - Name them exactly: `riesgo_meteo` and `riesgo_meteo_alto`

---

## 💡 Potential Improvements

| Improvement | Benefit |
|---|---|
| **Ecowitt personal station** | No dependency on neighbor's station — hyperlocal data |
| **Anemometer threshold tuning** | Fine-tune wind speed per blind size and exposure |
| **Morning reset automation** | Auto-reopen blinds when risk clears and family is home |
| **Voice assistant notification** | Alexa/Google announce closure reason |

---

## 📄 License

MIT — Free to use, adapt and share. Attribution appreciated.
