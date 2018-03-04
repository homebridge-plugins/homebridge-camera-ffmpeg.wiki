Welcome to the homebridge-camera-ffmpeg wiki!

Check the pages on the right for specific topics like Raspberry Pi, Tested configurations for cameras etc.

## Tips & Troubleshooting
- If you get choppy playback for RTSP / H264 streams try adding `-rtsp_transport tcp` before your source URL, e.g. `-rtsp_transport tcp -re -i rtsp://192.168.2.26/ipcam_h264.sdp`
- You can also try lowering the packet size when you have choppy playback, use multiples of 188
