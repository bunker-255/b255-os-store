# sky.net

Live aircraft on a 3D globe. Zoom from the whole planet down to your street and tilt toward the horizon: planes fly at their altitude with trails, over real shores, roads, cities and airports. Tap a plane for its route, aircraft and flight data.

<img src="https://raw.githubusercontent.com/ErickWendel/sky-net/main/screenshot.jpg" width="300" alt="sky.net on a phone, with a selected flight's route, aircraft and altitude">

Source and updates: [github.com/ErickWendel/sky-net](https://github.com/ErickWendel/sky-net)

## Works offline

Planes already downloaded keep flying to their destinations (their known route, or the likeliest airport ahead) and land there, so without a connection the globe still opens with every saved plane where it should be by now. The maps are cut into tiles once, after you tap "get" (about 70 MB of Natural Earth data), and kept on the phone.

## Light on battery

It draws only while its page is on screen and runs nothing in the background. Downloads are small and spaced out: every plane in the world once every 15 minutes, a close-up area once a minute.

## Using it

- From far off, each region shows as a bubble with its number of planes; tap one to fly there.
- Tap the 🔒 button at the bottom to drag, flick, pinch to zoom, twist to turn and move two fingers up or down to tilt. Tap it again to give swipes back to the home screen.
- 🔍 finds a flight by its number (AC123 or ACA123), call sign or registration. Suggestions from the planes already on the phone show as you type; tap one, and the globe flies to that plane and follows it.
- The buttons on the side zoom, tilt, go home and show the whole globe; ⚙ picks the city and the data source.

## Data and credits

- Aircraft: [OpenSky Network](https://opensky-network.org) and [adsb.lol](https://adsb.lol)
- Routes and aircraft: [adsbdb.com](https://www.adsbdb.com)
- Maps: [Natural Earth](https://www.naturalearthdata.com)
- World coastlines and globe style: [weather net](../../../widgets/boogercheeseonrye/weather-net) by boogercheeseonrye (MIT)

## License

MIT
