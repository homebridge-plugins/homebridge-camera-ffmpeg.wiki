> Available Starting with `v2.1.0`

### Usage

To trigger the motions sensor publish to topic `homebridge/motion` with the camera name as the message.

If you publish a message with the camera name to `homebridge/motion/reset` it will reset the motion sensor. If you plan to use this function, it is recommended to set `motionTimeout` under the camera to `-1` to disable the automatic reset of the motion sensor.

### Config Example

```
{
  "platform": "Camera-ffmpeg",
  "mqtt": "127.0.0.1",
  "topic": "homebridge/motion",
  "cameras": [
    {
      "name": "Camera name",
      "motion": true,
      "motionTimeout": 1,
      "videoConfig": {
        "source": "-re -i http://10.0.0.1",
        "stillImageSource": "-i http://10.0.0.1",
        "maxStreams": 5,
        "maxWidth": 1280,
        "maxHeight": 720,
        "maxFPS": 15,
        "maxBitrate": 1000
      }
    }
  ]
}
```

### Additional Camera Support

Because many cameras do not support directly sending MQTT messages in the correct format, additional plugins have been written by various developers to convert what the cameras send into the format that homebridge-camera-ffmpeg uses:

* Cameras running [Dafang Hacks](https://github.com/EliasKotlyar/Xiaomi-Dafang-Hacks): [homebridge-dafang-mqtt-republish](https://www.npmjs.com/package/homebridge-dafang-mqtt-republish)
* Anything that can send HTTP requests: [homebridge-http-mqtt-motion](https://www.npmjs.com/package/homebridge-http-mqtt-motion)