# Rakshak X

Rakshak X combines a browser dashboard with a remote-controlled car. The dashboard has direction controls and displays local weather alongside sensor readings.

## Project files

- [esp_web_code.html](esp_web_code.html) contains the dashboard. It uses browser geolocation to request local weather and sends movement commands to the controller.
- [thegreatfinalfina.ino](thegreatfinalfina.ino) runs the ESP8266 web server. It handles the root page and the `/command` route and reads the pressure sensor.
- [iid_car_final_code.ino](iid_car_final_code.ino) contains the motor routines for forward, reverse, turns and stopping.

## Previewing the dashboard

Run `python -m http.server 8000` from the repository root and open [the local dashboard](http://localhost:8000/esp_web_code.html). The layout can be viewed without the car. Weather readings require location permission and a valid WeatherAPI key. Live control requires a reachable controller.

The ESP8266 sketch uses the ESP8266 Arduino core and the Adafruit BMP085 library. Check the network settings in your local copy before connecting the board. Keep private settings and service keys out of public commits.
