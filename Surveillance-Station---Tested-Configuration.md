For Synology Surveillance Station
Link for source and stillImageSource are generate by Surveillance Station, right clic on camera and select "Share streaming Path"

```
{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Camera-Salon",
         "videoConfig":{
            "source":"-rtsp_transport tcp -re -i rtsp://syno:cf2db29aa56951ce464347fb9101c3ed@192.168.40.3:554/Sms=12.unicast",
            "stillImageSource":"-rtsp_transport tcp -re -i rtsp://syno:cf2db29aa56951ce464347fb9101c3ed@192.168.40.3:554/Sms=12.unicast -updatefirst",
            "maxStreams":2,
            "maxWidth":2688,
            "maxHeight":1520,
            "maxFPS":20,
            "vcodec": "h264"
         }
      }
   ]
}
```