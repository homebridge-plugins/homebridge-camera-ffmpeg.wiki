### Additional Camera Support

Because many cameras do not support directly sending MQTT messages in the correct format, additional plugins have been written by various developers to convert what the cameras send into the format that homebridge-camera-ffmpeg uses:

* Cameras running [Dafang Hacks](https://github.com/EliasKotlyar/Xiaomi-Dafang-Hacks): [homebridge-dafang-mqtt-republish](https://www.npmjs.com/package/homebridge-dafang-mqtt-republish) (Requires MQTT to be enabled)
* Anything that can upload to FTP when detecting motion: [homebridge-ftp-motion](https://www.npmjs.com/package/homebridge-ftp-motion) (Requires HTTP to be enabled)
* Anything that can send emails over SMTP when detecting motion: [homebridge-smtp-motion](https://www.npmjs.com/package/homebridge-smtp-motion) (Requires HTTP to be enabled)