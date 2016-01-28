## Basics

After running the set-up guide to start the soundtouch server, your server will expose a web address to read and give instructions.

The ip address that should be used is the ip address of the machine running this server. The port is always 5006.
E.g. http://127.0.0.1:5006/

The SoundTouch Server should run on the same network as all your SoundTouch devices.

When :deviceName is mentioned in a url, the name of the soundtouch should be used. This name can be retrieved by requesting '/device/list' and choose the soundtouch you want to control or approach.

## Overview
* http://127.0.0.1:5006/device/list
* http://127.0.0.1:5006/device/listAdvanced
* http://127.0.0.1:5006/:deviceName/nowPlaying
* http://127.0.0.1:5006/:deviceName/trackInfo
* http://127.0.0.1:5006/:deviceName/presets
* http://127.0.0.1:5006/:deviceName/sources
* http://127.0.0.1:5006/:deviceName
* http://127.0.0.1:5006/:deviceName/info
* http://127.0.0.1:5006/api/sources-list
* http://127.0.0.1:5006/api/keys-list
* http://127.0.0.1:5006/:deviceName/volume
* http://127.0.0.1:5006/:deviceName/getZone
* http://127.0.0.1:5006/:deviceName/name/:name
* http://127.0.0.1:5006/:deviceName/playPause
* http://127.0.0.1:5006/:deviceName/play
* http://127.0.0.1:5006/:deviceName/powerOff
* http://127.0.0.1:5006/:deviceName/powerOn
* http://127.0.0.1:5006/:deviceName/key/:key
* http://127.0.0.1:5006/:deviceName/select/:source/:sourceAccount/:location
* http://127.0.0.1:5006/:deviceName/select/:source/:location
* http://127.0.0.1:5006/:deviceName/volume/:volume
* http://127.0.0.1:5006/:deviceName/setZone/:slaveDeviceName
* http://127.0.0.1:5006/:deviceName/addZoneSlave/:slaveDeviceName
* http://127.0.0.1:5006/:deviceName/removeZoneSlave/:slaveDeviceName
* http://127.0.0.1:5006/auto/virtualZone

## SoundTouch Discovery
### /device/list
This url will return a JSON object with the found soundtouch devices on your network. When unplugging one of your soundtouches, the device will not be in the list when making a new requests. Even the soundtouches that are powered off are returned. Per soundtouch, only the basic information is displayed.
```javascript
[
   {
      "name": "Bathroom",
      "addresses": ["10.0.1.7"]
   },
   {
      "name": "Kitchen",
      "addresses": ["10.0.1.20"]
   }
]
```

### /device/listAdvanced
This url will return a JSON object with the found soundtouch devices on your network. When unplugging one of your soundtouches, the device will not be in the list when making a new requests. Even the soundtouches that are powered off are returned. This advanced view will display all information known about the soundtouch.
```javascript
[
  {
    "interfaceIndex":2,
    "type":{
      "name":"sound touch",
      "protocol":"tcp",
      "subtypes":[],   
      "fullyQualified":true
     }, 
     "replyDomain":"local.",
     "flags":2, 
     "name":"Bathroom",
     "networkInterface":"ethic", 
     "fullname":"Bathroom._soundtouch._tcp.local.", 
     "host":"001122334455.local.",
     "port":8090, 
     "rawTxtRecord":{
        "type":"Buffer", 
        "data":[00,11,22,33,44,55,66,77,88,99,00,11,22,33,44,55,66]},
        "txtRecord":{"MAC":"001122334455"},
        "addresses":["10.0.1.7"], 
        "ip":"10.0.1.7", 
        "mac_address":"001122334455", 
        "url":"http://10.0.1.7:8090", 
        "ws_url":"ws://10.0.1.7:8080"
   }
]
```

## Getting information from your SoundTouch

### /:device/volume
This url will return a JSON object with the volume of that soundtouch.
```javascript
{
   "volume":{
      "deviceID":"001122334455",
      "targetvolume":"40",
      "actualvolume":"40"
   }
}
```

### /api/keys-list
This method will get all possible keys. These keys can be used in the '/:deviceName/key/:key' to replace the :key placeholder.
```javascript
{
 TODO: 'TODO'
}
```

### /api/sources-list
This method will get all possible sources. These sources can be used to control your SoundTouch or when getting what's playing now, the playing source will be mentioned.
```javascript
{
 TODO: 'TODO'
}
```

### /:deviceName/nowPlaying
TODO
```javascript
{
 TODO: 'TODO'
}
```

### /:deviceName/trackInfo
TODO
```javascript
{
 TODO: 'TODO'
}
```

### /:deviceName/presets
TODO
```javascript
{
 TODO: 'TODO'
}
```

### /:deviceName/sources
TODO
```javascript
{
 TODO: 'TODO'
}
```

### /:deviceName
TODO
```javascript
{
 TODO: 'TODO'
}
```

### /:deviceName/info
TODO
```javascript
{
 TODO: 'TODO'
}
```

## Sending commands to your SoundTouch

When :deviceName is mentioned in a url, the name of the soundtouch should be used. This name can be retrieved by requesting '/device/list' and choose the soundtouch you want to control or approach.

### /:deviceName/name/:name
This will change the name of your SoundTouch. This means that for your next call to the SoundTouch, you'll need to use the new name.
> :name The new name for your SoundTouch

```javascript
{
 TODO: 'TODO'
}
```

### /:device/volume/:volume
This url will set the volume for the selected SoundTouch.
> :volume should be replaced with the volume you want to set. A number between 0 and 100.

```javascript
{
 TODO: 'TODO'
}
```

### /:deviceName/playPause
TODO
```javascript
{
 TODO: 'TODO'
}
```

### /:deviceName/play
TODO
```javascript
{
 TODO: 'TODO'
}
```

### /:deviceName/powerOn
TODO
```javascript
{
 TODO: 'TODO'
}
```

### /:deviceName/powerOff
TODO
```javascript
{
 TODO: 'TODO'
}
```

### /:deviceName/key/:key
TODO
```javascript
{
 TODO: 'TODO'
}
```

### /:deviceName/select/:source/:sourceAccount/:location and /:deviceName/select/:source/:location
TODO
```javascript
{
 TODO: 'TODO'
}
```
## Zone handling
TODO

## TODO

    Registered Key:  PLAY
    Registered Key:  PAUSE
    Registered Key:  PLAY_PAUSE
    Registered Key:  STOP
    Registered Key:  PREV_TRACK
    Registered Key:  NEXT_TRACK
    Registered Key:  THUMBS_UP
    Registered Key:  THUMBS_DOWN
    Registered Key:  BOOKMARK
    Registered Key:  POWER
    Registered Key:  MUTE
    Registered Key:  VOLUME_UP
    Registered Key:  VOLUME_DOWN
    Registered Key:  PRESET_1
    Registered Key:  PRESET_2
    Registered Key:  PRESET_3
    Registered Key:  PRESET_4
    Registered Key:  PRESET_5
    Registered Key:  PRESET_6
    Registered Key:  AUX_INPUT
    Registered Key:  SHUFFLE_OFF
    Registered Key:  SHUFFLE_ON
    Registered Key:  REPEAT_OFF
    Registered Key:  REPEAT_ONE
    Registered Key:  REPEAT_ALL
    Registered Key:  ADD_FAVORITE
    Registered Key:  REMOVE_FAVORITE

    Registered sources:  SLAVE_SOURCE
    Registered sources:  INTERNET_RADIO
    Registered sources:  PANDORA
    Registered sources:  AIRPLAY
    Registered sources:  STORED_MUSIC
    Registered sources:  AUX
    Registered sources:  OFF_SOURCE
    Registered sources:  CURRATED_RADIO
    Registered sources:  STANDBY
    Registered sources:  UPDATE
    Registered sources:  DEEZER
    Registered sources:  SPOTIFY
    Registered sources:  IHEART