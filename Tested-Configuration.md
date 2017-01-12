Please share your tested configurations at here.

# Doorbird Video Doorbell

This works for me, it's for a Doorbird Video Doorbell, which I think uses the same hardware or at least same connection method as a Axis IP camera.

    "platforms": [ 
    {
    "platform": "Camera-ffmpeg",
    "cameras": [
      {
      "name": "Front Door Camera",
      "videoConfig": {
        "source": "-re -i http://192.168.1.100:80/bha-api/video.cgi?http-user=username&http-password=password",
        "maxStreams": 2,
        "maxWidth": 640,
        "maxHeight": 480,
        "maxFPS": 3
      }
     }
    ]
    }

# Raspberry PI 2 ( Jessie ) and Vivotek IP Camera ( CC-8130 )

Video playback is choppy.

### Additional packages/steps

    sudo apt-get install libav-tools
    cd /usr/bin && ln -s avconv ffmpeg

### Camera Settings

    the settings for Media->Video->Stream 1 to
      H.264
      Frame Size 640*400
      Maximum frame rate 5
      Intra Frame Period 1/4S
      Video Quality: Good
      Maximum bit rate 10 Mbps

### config.json

    "platform": "Camera-ffmpeg",
    "cameras": [
    {
      "name": "Office Camera",
      "videoConfig": {
        "source": "-re -i rtsp://192.168.1.98/live.sdp",
        "stillImageSource": "-f mjpeg -i http://login:password@192.168.1.98/cgi-bin/viewer/video.jpg",
        "maxStreams": 2,
        "maxWidth": 640,
        "maxHeight": 480,
        "maxFPS": 5
      }
    }
    ]
    }