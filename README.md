# aleksandarmironov.github.io

Personal portfolio landing page for **Aleksandar Mironov**, Android developer.

A single, static page (`index.html`) that introduces me and links out to my apps
on Google Play. Deployed with [GitHub Pages](https://pages.github.com/) directly
from the repository root.

## Apps featured

| App | Description |
| --- | --- |
| [Online Radio from Bulgaria](https://play.google.com/store/apps/details?id=com.exceptionteam17.onlineradio) | Stream 150+ live Bulgarian radio stations. |
| [Name Days Bulgaria + Widget](https://play.google.com/store/apps/details?id=com.exceptionteam17.namedaysbulgaria) | Track and get reminders for Bulgarian name days. |
| [Euro Lev Change](https://play.google.com/store/apps/details?id=com.exceptionteam17.evrolev) | Calculator for Bulgaria's Leva-to-Euro currency transition. |
| [Best Cooking Converter](https://play.google.com/store/apps/details?id=com.exceptionteam17.bestcookingconverter) | Convert cooking ingredients between weight, volume and temperature units. |

## Structure

```
index.html              Page markup
assets/css/style.css    Styling (dark, glassmorphism theme)
assets/icons/           Google Play app icons
assets/avatar.png       Site avatar / OG image
assets/favicon.png      Browser favicon
```

## Local preview

No build step required — just open `index.html` in a browser, or serve the
folder locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Contact

exceptionteam17@gmail.com
