Just publish to topic, no message, `homebridge/motion/#`.
You must add `_`  to your camera if you have space in the name, `Camera_Name`.

- With # you look all topics after homebridge/motion
  - So for that homebridge/motion/camera1 camera1 must exactly the same that accessory.displayName
    - When mqtt see homebridge/motion/camera1 motion detect on camera1
    - when mqtt see homebridge/motion/camera2 motion detect on camera2



```
{
  "platform": "Camera-ffmpeg",
  "mqtt": "127.0.0.1",
  "topics": "homebridge/motion/#",
  "cameras": [
    {
      "name": "Camera name",
      "motion": true,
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