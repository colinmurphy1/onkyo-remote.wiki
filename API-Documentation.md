This API document is a work and progress and will be changed as more features are added to the Onkyo Remote software.

Unless otherwise specified, a successful request will return a `200 OK`. Invalid inputs will return `400 Bad Request`. Server/receiver errors will return `500 Internal Server Error`.

## GET `/api/status`

This endpoint returns the general status of the receiver. It includes the power status, current input, volume level, and on network sources, the current song information.

Example output:

	{
	  "data": {
		"Power": {
		  "Status": true
		},
		"Input": {
		  "Name": "NETWORK",
		  "HexCode": "2B"
		},
		"Volume": {
		  "Level": 13,
		  "Mute": false
		},
		"SongInfo": {
		  "Title": "Black Sands",
		  "Artist": "Bonobo",
		  "Album": "Black Sands",
		  "Time": {
			"Current": "00:03:40",
			"Length": "00:06:48"
		  },
		  "Track": {
			"Current": 12,
			"Total": 12
		  }
		},
		"Tuner": {
		  "Frequency": 9330,
		  "Preset": 1
		}
	  },
	  "message": "OK"
	}

## GET `/api/power/:status`

Powers the receiver on or off using `status`. Accepts `on` or `off` for input.

## GET `/api/volume/level/:volume`

Sets the volume to the desired level using `volume`.

## GET `/api/volume/mute/:status`

Mutes audio when `status` is set to `on`. If it is set to `off`, audio is unmuted.

## GET `/api/source`

Lists all available sources and their associated hex value that can be set using the `/api/source/:sourceID` endpoint. Please note that not every source listed will work on your receiver, but the receiver will ignore sources it does not support. If the source does not change then it is likely that your model of receiver does not support this source.

## GET `/api/source/:sourceID`

Sets the source using a defined hexadecimal value (`sourceID`). 

For example, if you were to switch to the PHONO input, you would call the API like so:  
`GET /api/source/22`

