# 📊 Sessions Indicator (Personal Edition)

This is my personal version of the **LuxAlgo Sessions Indicator**, customized and simplified for my own use.  
It highlights major global trading sessions directly on the chart and provides optional visual tools like VWAP, session range boxes, and trendlines.

---

## 🕓 Features

✅ Displays **New York, London, Tokyo, and Sydney** trading sessions  
🎨 Custom colors and labels for each session  
📦 Optional overlays:
- Session range box  
- Session trendline  
- Mean price line  
- VWAP  
- Max/Min price levels  

🧭 Adjustable timezones (UTC offset or exchange time)  
📅 Optional daily dividers (Sunday–Saturday)  
🧮 Optional dashboard showing active sessions and statistics  

---

## ⚙️ How It Works

The script identifies each major forex session using `input.session()` times,  
then overlays color-coded boxes and lines during the session.  
You can toggle each feature (Range, VWAP, Trendline, etc.) in the settings menu.

---

## 🧠 My Default Setup

| Session  | Time (UTC)  | Color      |
|-----------|-------------|------------|
| New York  | 13:00–22:00 | 🔶 Orange  |
| London    | 07:00–16:00 | 🔵 Blue    |
| Tokyo     | 00:00–09:00 | 💖 Pink    |
| Sydney    | 21:00–06:00 | 💛 Yellow  |

---

## 🧭 Options

| Option | Description |
|--------|--------------|
| **Use Exchange Timezone** | Syncs sessions to the chart’s exchange time |
| **UTC (+/-)** | Adjusts session start/end manually |
| **Range Area Transparency** | Controls visibility of session background |
| **Show Dashboard** | Enables a small table showing session status |
| **Show Dividers** | Adds vertical or daily dividers for clarity |

---

## 🛠️ Installation

1. Open **TradingView → Pine Editor**  
2. Paste this code  
3. Click **“Add to Chart”**  
4. Customize session times, colors, and overlays as you like

---

## ⚠️ License

This project is for **personal use only**.  
Based on LuxAlgo’s open indicator under [**CC BY-NC-SA 4.0 License**](https://creativecommons.org/licenses/by-nc-sa/4.0/).

---

## 👤 Author

**myself**  
A personal Pine Script mod for better session visualization.  
_(Built from LuxAlgo’s open-source base, customized for personal learning.)_
