## MaQiaTTo 
MaQiaTTo provides a ready-to-use online and free MQTT message broker for your projects. Please check [maqiatto](https://www.maqiatto.com) for more info!

### Samples
MaQiatto provides several IoT device sample codes for you to easily start using it. Just find your platfom on given list and start immediately!  
* [ESP32 via IDF C SDK](https://github.com/cagdasdoner/maqiatto/tree/master/esp32)
* [Raspberry, BeagleBone, Ubuntu Desktop like Linux based platforms](https://github.com/cagdasdoner/maqiatto/tree/master/linux-based)
* [ESP8266 via Arduino](https://github.com/cagdasdoner/maqiatto/tree/master/esp8266_arduino)
* [ESP8266 via Micropython](https://github.com/cagdasdoner/maqiatto/tree/master/esp8266_micropython)
* [ESP8266 via Lua](https://github.com/cagdasdoner/maqiatto/tree/master/esp8266_lua)
* [Particle Photon (Coming soon)]()


### Secure MQTT
TLS on maqiatto.com comes with a paid plan, from **Espresso** ($3.30 a month) up: [compare the plans](https://maqiatto.com/#plans).

Free accounts use **1883** (MQTT) and **8883** (WebSocket), as the samples above do. These ports are not encrypted, so use an MQTT password that you don't use anywhere else. On the TLS ports, a free account gets "not authorized".

    mosquitto_sub -h maqiatto.com -p 1883 -u <username> -P <password> -t '<username>/#'

With a paid plan:
* **3883** is MQTT over TLS and **4883** is MQTT over secure WebSockets.
* The brokers use a certificate from Let's Encrypt, a public certificate authority. TLS 1.2 or newer is required.
* Most clients (desktop, Raspberry Pi, phones) already trust it: just turn TLS on and use the operating system's CA store.
* Devices without a CA store (ESP32, ESP8266) can use [cert/ca.crt](https://github.com/cagdasdoner/maqiatto/tree/master/cert/ca.crt). It holds the two Let's Encrypt roots, ISRG Root X1 and ISRG Root YR.
* Connect by name (`maqiatto.com`), not by IP address, so that the certificate matches.
* The old self-signed `ca.crt` no longer works. If your client pinned it, replace it with the new file.

Example with TLS:

    mosquitto_sub -h maqiatto.com -p 3883 --cafile ca.crt -u <username> -P <password> -t '<username>/#'

