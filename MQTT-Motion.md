Just publish to topic `homebridge/motion` with the camera name as the message to trigger the motion sensor.

If you publish a message with the camera name to `homebridge/motion/reset` it will reset the motion sensor. If you plan to use this function, it is recommended to set `motionTimeout` under the camera to `-1` to disable the automatic reset of the motion sensor.


```
{
  "platform": "Camera-ffmpeg",
  "mqtt": "127.0.0.1",
  "topics": "homebridge/motion",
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

Available Starting with `v2.1.0`