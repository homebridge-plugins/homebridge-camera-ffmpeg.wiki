``
{
	"platform": "Camera-ffmpeg",
	"cameras": [
		{
		"name": "Camera-name",
		"videoConfig": {
			"source": "-re -i http://user:password@ip-adress:8889",
			"maxStreams": 2,
			"maxWidth": 1280,
			"maxHeight": 720,
			"maxFPS": 30
			}
		}
	]
}
``