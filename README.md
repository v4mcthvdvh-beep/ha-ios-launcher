# iOS-style launcher for Home Assistant

A black, iPhone-like home screen for Home Assistant. You get a grid of glassy "app" icons, and each one opens its own dashboard with a **‹ Home** button to go back.

## Features

- **App grid:** 4×4 glassy app icons that resize to fill the screen without scrolling. Tested on an iPhone 12 and an iPhone Air.
- **Header:** clock, date and a greeting ("Good afternoon, Alex") based on the logged-in user.
- **Badges:** orange notification badges on app icons, driven by a `counter` or `binary_sensor`. A banner inside the app explains the badge, and opening the app resets the badge.
- **Background glow:** a colored glow per user.
- **Animated weather background:** rain, snow, sun, stars, clouds and lightning, based on your `weather` entity. It can also use an optional rain-radar sensor.
- **Assistant button:** a robot that opens Assist. Tap it to type, or hold it to talk. Some users can be given a different robot.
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
   - `counter.*_unread`, `binary_sensor.garage_door` and the rest: your own badge entities.
5. Optional: set the launcher as the default dashboard in *Settings → Dashboards*.

## How the badges work

1. An automation increases a counter, for example `counter.internet_unread`, and stores a short text in an `input_text`.
2. The app icon shows the counter as a badge, and the app dashboard shows the text in an `ha-alert` banner.
3. A hidden "mark-as-read" card on the app dashboard resets the counter when the app is opened.

## Notes

- The badges are orange instead of red, which is easier to read for people with red-green color blindness.
- Everything is plain YAML with button-card templates, so there is no extra JavaScript to install.
- This is shared as-is. Feel free to fork it and adapt it.

## License

MIT
