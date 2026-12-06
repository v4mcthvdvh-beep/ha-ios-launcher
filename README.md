# iOS-style launcher for Home Assistant

A black, iPhone-like home screen for Home Assistant. You get a grid of glassy "app" icons, and each one opens its own dashboard with a **‹ Home** button to go back.

## Screenshots

Taken on an iPhone, with a Dutch interface. Names, entities, addresses and camera images are covered.

| | | | |
|---|---|---|---|
| <img src="screenshots/home.jpg" width="200"> | <img src="screenshots/network.jpg" width="200"> | <img src="screenshots/automations.jpg" width="200"> | <img src="screenshots/energy.jpg" width="200"> |
| Home screen | Network status | Automations | Energy |
| <img src="screenshots/lights.jpg" width="200"> | <img src="screenshots/covers.jpg" width="200"> | <img src="screenshots/climate.jpg" width="200"> | <img src="screenshots/pool.jpg" width="200"> |
| Lights | Covers | Climate | Pool |
| <img src="screenshots/sonos.jpg" width="200"> | <img src="screenshots/alarm.jpg" width="200"> | <img src="screenshots/cars.jpg" width="200"> | <img src="screenshots/mower.jpg" width="200"> |
| Sonos | Alarm | Cars | Mower |
| <img src="screenshots/waste.jpg" width="200"> | <img src="screenshots/weather.jpg" width="200"> | <img src="screenshots/garage.jpg" width="200"> | <img src="screenshots/cameras.jpg" width="200"> |
| Waste calendar | Weather | Garage | Cameras |

## Features

- **App grid:** 4×4 glassy app icons that resize to fill the screen without scrolling. Tested on an iPhone 12 and an iPhone Air.
- **Header:** clock, date and a greeting ("Good afternoon, Alex") based on the logged-in user. The greeting and date follow your Home Assistant language (Dutch and English included).
- **Badges:** orange notification badges on app icons, driven by a `counter` or `binary_sensor`. A banner inside the app explains the badge, and opening the app resets the badge.
- **Background glow:** a colored glow per user.
- **Animated weather background:** rain, snow, sun, stars, clouds and lightning, based on your `weather` entity. It can also use an optional rain-radar sensor.
- **Assistant button:** a robot that opens Assist. Tap it to type, or hold it to talk. Some users can be given a different robot.
- **Network status card:** your internet connection, router and every Wi-Fi access point in one glass card, with a glowing dot (green online, orange unreachable), the ping time and a Fast / OK / Slow label. See below.
- **Back button:** a floating **‹ Home** button on every app dashboard that stays clear of the iPhone notch and Dynamic Island.

## Requirements

- Home Assistant 2025.x or newer (sections view)
- [button-card](https://github.com/custom-cards/button-card)
- [card-mod](https://github.com/thomasloven/lovelace-card-mod)
- Optional: [kiosk-mode](https://github.com/NemesisRE/kiosk-mode), to hide the header on phones

## Installation

1. Copy the two images in `www/` to your `config/www/` folder. They are then served as `/local/robot-male.svg` and `/local/robot-female.svg`.
2. Create a dashboard with the URL `home-launcher`. Open the raw configuration editor and paste `dashboards/home-launcher.yaml`.
3. For every app, create a dashboard named `app-<name>`, for example `app-internet`. Start from `dashboards/app-example.yaml`.
4. Replace the placeholders:
   - `USER_ID_1`, `USER_ID_2`, `USER_ID_3`: user ids from *Settings → People → Users*, for the per-user glow and the robot.
   - `weather.home`: your weather entity. Optionally, set `rain_entity` in the `weather_background` template.
   - On the `weather-background` card, list the same weather entity (and your `rain_entity`, if you use one) under `triggers_update`. The background only redraws when those change, so the rain doesn't jump around on every update elsewhere in Home Assistant.
   - `counter.*_unread`, `binary_sensor.garage_door` and the rest: your own badge entities.
5. Optional: set the launcher as the default dashboard in *Settings → Dashboards*.

## How the badges work

1. An automation increases a counter, for example `counter.internet_unread`, and stores a short text in an `input_text`.
2. The app icon shows the counter as a badge, and the app dashboard shows the text in an `ha-alert` banner.
3. A hidden "mark-as-read" card on the app dashboard resets the counter when the app is opened.

## Network status card

`dashboards/network-status-card.yaml` is a single button-card you can put at the top of any dashboard, for example `app-internet`.

1. Add the built-in **Ping (ICMP)** integration once per host: a public address such as `1.1.1.1` and `8.8.8.8`, your router, and every access point.
2. For each host, enable the **average round trip time** sensor. It is disabled by default.
3. Paste the card and replace the example entity ids, names and IP addresses under `variables`. Add or remove access points in `access_points`.

The speed labels use these limits:

| | Fast | OK | Slow |
|---|---|---|---|
| Router and access points | under 5 ms | 5–20 ms | over 20 ms |
| Internet | under 30 ms | 30–100 ms | over 100 ms |

Unreachable devices turn orange (not red) and show how long they have been offline.

## Notes

- The badges are orange instead of red, which is easier to read for people with red-green color blindness.
- Everything is plain YAML with button-card templates, so there is no extra JavaScript to install.
- This is shared as-is. Feel free to fork it and adapt it.

## License

MIT
