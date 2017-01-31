Please share your tested configurations at here.

#D-Link ip camera (932L)

This config also "sort of" works. Images update but no streaming works running on Raspberry Pi Model B

`

                "name": "D-Link Camera",
                "videoConfig": {
                "source": "-r 1 -f mjpeg -i http://admin:password@10.0.1.101/mjpeg.cgi",
                "stillImageSource": "-f mjpeg -i http://admin:password@10.0.1.101/mjpeg.cgi",
                "maxStreams": 2,
                "maxWidth": 352,
                "maxHeight": 288,
                "maxFPS": 1
                }},
`

#Generic Chinese DVR (Anran DVR)

This "sort of" works. I am currently running this on a Raspberry Pi Model B. The clips on the homescreen update but I can never get a live stream to start. This may just be due to other issues with my setup. I am using the low quality stream (stream=1) but the HD stream can be accessed by changing the 1 to a 0. Each channel is a different camera attached to the DVR. I am also having the DVR send motion emails to the smtpsensor plugin. This triggers a motion sensor for the area and immediately sends a homekit notification with a clip from the camera.

DVR system: https://www.amazon.com/ANRAN-Detection-Surveillance-Security-Recorder/dp/B00JUPFVQE/ref=sr_1_3?ie=UTF8&qid=1485448120&sr=8-3&keywords=anran+dvr

`
 
  		"platform": "Camera-ffmpeg",  
  		"cameras": [  
    		{  
      		"name": "Outside Front",
      		"videoConfig": {
        	"source": "-re -i rtsp://10.0.1.93:554/user=admin&password=XXXXXX&channel=3&stream=1.sdp",
        	"maxStreams": 2,
        	"maxWidth": 352,
        	"maxHeight": 288,
        	"maxFPS": 1
      		}},
		{
      		"name": "Outside Rear",
      		"videoConfig": {
        	"source": "-re -i rtsp://10.0.1.93:554/user=admin&password=XXXXX&channel=4&stream=1.sdp",
        	"maxStreams": 2,
        	"maxWidth": 352,
        	"maxHeight": 288,
        	"maxFPS": 1
      		}},
		{
      		"name": "Outside Left",
      		"videoConfig": {
        	"source": "-re -i rtsp://10.0.1.93:554/user=admin&password=XXXXX&channel=2&stream=1.sdp",
        	"maxStreams": 2,
        	"maxWidth": 352,
        	"maxHeight": 288,
        	"maxFPS": 1
      		}},
		{
      		"name": "Outside Right",
      		"videoConfig": {
        	"source": "-re -i rtsp://10.0.1.93:554/user=admin&password=XXXXX&channel=1&stream=1.sdp",
        	"maxStreams": 2,
        	"maxWidth": 352,
        	"maxHeight": 288,
        	"maxFPS": 1
      		}
    		}
  	]
	}]`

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

# Raspberry PI 3 and Samsung SNH-P6410BN - Samsung SmartCam (firmware 1.08)
I had to use the OMX fork to get the PI 3 and FFMPEG to work more or less reliably.
https://github.com/legotheboss/homebridge-camera-ffmpeg-omx

### Camera Settings

I disabled WDR on the camera via the iOS app to get better frame rates at higher quality for my BlueIris setup using profile 5.

rtsp://username:password@IPAddress:554/profile5/media.smp

For the PI 3 I ended up using profile 2.

rtsp://username:password@IPAddress:554/profile2/media.smp

If you don't use the HD quality profile 5 or don't need/want higher frame rates when using it then you can experiment with WDR ON or OFF for your setup.

There are also other profiles to try:
rtsp://username:password@IPAddress:554/profile3/media.smp
rtsp://username:password@IPAddress:554/profile4/media.smp
rtsp://username:password@IPAddress:554/profile6/media.smp

### config.json

        {
          "platform": "Camera-ffmpeg",
          "cameras": [
                {
                  "name": "CamNameHere",
                  "videoConfig": {
                        "source": "-re -i rtsp://username:password@ipaddress:554/profile2/media.smp",
                        "maxStreams": 2,
                        "maxWidth": 640,
                        "maxHeight": 360,
                        "maxFPS": 15
                  }
                }
          ]
        }