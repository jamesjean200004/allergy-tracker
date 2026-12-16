# Allergy Log 湿度过敏记录

A small personal phone app for logging daily itchy-skin allergy levels alongside local humidity, rain and air quality, to show a doctor.

一个自用的手机小 App：每天记录皮肤过敏（痒）的程度，自动配上当天的湿度、降雨和空气质量，方便看医生时给医生看。

**Open the app:** https://jamesjean200004.github.io/allergy-tracker/

## Install on iPhone 安装到 iPhone

1. Open the link above in **Safari**.
2. Tap **Share → Add to Home Screen**.
3. Open it from the home-screen icon. It runs full screen like a normal app.

用 Safari 打开上面的链接 → 分享 → 添加到主屏幕。以后从主屏幕图标打开即可，不需要电脑或其他 App 开着。

## What it does 功能

- **Today**: tap an itch level (0 none – 3 severe), where it itches, the worst time of day, medication (antihistamine, Dermaid) and possible triggers. You can also add photos and a note.
- **Weather, filled in automatically**: daily humidity (mean, min and max), temperature, rain, wind and PM2.5 come from [Open-Meteo](https://open-meteo.com/). Nothing to type.
- **Trends**: 7, 30 or 90 days compared with the period before, a 7-day strip and a chart of humidity, rain, PM2.5 and itch. It also compares itch by humidity band, rain, air quality and trigger.
- **Log**: every saved day. Tap one to edit or delete it.
- **More**: doctor report (Chinese or English, printable or saved as PDF), Excel export with photos embedded, copy as text, backup and restore, and the weather location.

## Your data 数据存在哪

- Records and photos are stored **only on your phone**, in the app's own browser storage. Nothing is uploaded to GitHub or anywhere else.
- To get weather, the app sends the weather location (about 1 km precision) to Open-Meteo. The default location is Matakana. "Use current location" also sends the coordinates to BigDataCloud once, to look up the place name.
- **Back up regularly** (More → Back up). The backup is one `.json` file that contains your records and photos. A red dot on the More tab means it is time for a backup.
- ⚠️ On iPhone, **deleting the home-screen icon deletes its data**. Back up first.

记录和照片只存在你自己的手机里，不会上传到 GitHub。删除主屏幕图标会连数据一起删掉，删之前先备份。

## Updates 更新

The app updates itself: when it is opened online, it loads the newest version. The version number is shown at the bottom of the **More** tab.

## Files 文件

| File | Purpose |
|---|---|
| `index.html` | The whole app: layout, logic, charts, report and export |
| `sw.js` | Service worker: lets the app open offline and fetches the latest version |
| `manifest.webmanifest` | Home-screen name, icon and full-screen mode |
| `icon-*.png`, `apple-touch-icon.png` | App icons |

The app is plain HTML, CSS and JavaScript with no build step. It is hosted on GitHub Pages from the `main` branch. ExcelJS is loaded from jsDelivr only when exporting to Excel.

This log is self-recorded for a doctor's reference. It is not a medical device or diagnosis.
