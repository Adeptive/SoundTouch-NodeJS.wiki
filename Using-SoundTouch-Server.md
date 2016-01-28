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
        "data":[00,11,22,33,44,55,66,77,88,99,00,11,22,33,44,55,66]
     },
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
  "keys":{
    "PLAY":"PLAY", 
    "PAUSE":"PAUSE", 
    "PLAY_PAUSE":"PLAY_PAUSE", 
    "STOP":"STOP",
    "PREV_TRACK":"PREV_TRACK",
    "NEXT_TRACK":"NEXT_TRACK",
    "THUMBS_UP":"THUMBS_UP", 
    "THUMBS_DOWN":"THUMBS_DOWN",
    "BOOKMARK":"BOOKMARK",
    "POWER":"POWER",
    "MUTE":"MUTE",
    "VOLUME_UP":"VOLUME_UP",
    "VOLUME_DOWN":"VOLUME_DOWN", 
    "PRESET_1":"PRESET_1",
    "PRESET_2":"PRESET_2",
    "PRESET_3":"PRESET_3", 
    "PRESET_4":"PRESET_4",
    "PRESET_5":"PRESET_5",
    "PRESET_6":"PRESET_6", 
    "AUX_INPUT":"AUX_INPUT",
    "SHUFFLE_OFF":"SHUFFLE_OFF",
    "SHUFFLE_ON":"SHUFFLE_ON",
    "REPEAT_OFF":"REPEAT_OFF",
    "REPEAT_ONE":"REPEAT_ONE",
    "REPEAT_ALL":"REPEAT_ALL",
    "ADD_FAVORITE":"ADD_FAVORITE",
    "REMOVE_FAVORITE":"REMOVE_FAVORITE"
  }
}
```

### /api/sources-list
This method will get all possible sources and not only the sources your SoundTouch can handle. These sources can be used to control your SoundTouch or when getting what's playing now, the playing source will be mentioned.
```javascript
{
  "sources": {
    "SLAVE_SOURCE":"SLAVE_SOURCE",
    "INTERNET_RADIO":"INTERNET_RADIO",
    "PANDORA":"PANDORA",
    "AIRPLAY":"AIRPLAY",
    "STORED_MUSIC":"STORED_MUSIC",
    "AUX":"AUX",
    "OFF_SOURCE":"OFF_SOURCE",
    "CURRATED_RADIO":"CURRATED_RADIO",
    "STANDBY":"STANDBY",
    "UPDATE":"UPDATE",
    "DEEZER":"DEEZER",
    "SPOTIFY":"SPOTIFY",
    "IHEART":"IHEART"
  }
}
```

### /:deviceName/nowPlaying
This method will indicate what's playing at this moment.
The following example will be returned when the device is turned off.
```javascript
{
  "nowPlaying":{
    "deviceID":"001122334455",
    "source":"STANDBY",
    "ContentItem":{
      "source":"STANDBY",
      "isPresetable":"true"
    }
  }
}
```
The next example is when the SoundTouch is playing an internet radio station.
```javascript
{
  "nowPlaying":{
    "deviceID":"001122334455",
    "source":"INTERNET_RADIO",
    "ContentItem":{
      "source":"INTERNET_RADIO",
      "location":"4712",
      "sourceAccount":"",
      "isPresetable":"true",
      "itemName":"Studio Brussel"
    },
    "track":{},
    "artist":{},
    "album":{},
    "stationName":"Studio Brussel",
    "art":{
      "artImageStatus":"IMAGE_PRESENT",
      "$t":"http://logo.vtuner.net/007452/logo/logo-4712.jpg"
    },
    "playStatus":"PLAY_STATE",
    "description":"...Life is Music",
    "stationLocation":"Brussels Belgium"
  }
}
```
> The 'source' field in the JSON response is one of the sources that can be found when calling the '/api/sources-list' method:
* SLAVE_SOURCE
* INTERNET_RADIO
* PANDORA
* AIRPLAY
* STORED_MUSIC
* AUX
* OFF_SOURCE
* CURRATED_RADIO
* STANDBY
* UPDATE
* DEEZER
* SPOTIFY
* IHEART

### /:deviceName/trackInfo
TODO
```javascript
{
 TODO: 'TODO'
}
```

### /:deviceName/presets
This method will return all 6 presets that are configured on the SoundTouch device.
```javascript
{
  "presets":{
    "preset":[
      {
        "id":"1",
        "ContentItem":{
          "source":"INTERNET_RADIO", 
          "location":"4712",
          "sourceAccount":"",
          "isPresetable":"true",
          "itemName":"Studio Brussel"
        }
      },
      {
        "id":"2",
        "ContentItem":{
          "source":"INTERNET_RADIO",
          "location":"10749", 
          "sourceAccount":"",
          "isPresetable":"true",
          "itemName":"Q-music Belgium"
        }
      },
      {
        "id":"3", 
        "ContentItem":{
          "source":"INTERNET_RADIO",
          "location":"4746",
          "sourceAccount":"",
          "isPresetable":"true",
          "itemName":"MNM"
        }
      },
      {
        "id":"4",
        "ContentItem":{
          "source":"DEEZER",
          "type":"album",
          "location":"102293838",
          "sourceAccount":"mail@mail.com",
          "isPresetable":"true",
          "itemName":"IN DREAM &#40;Deluxe Version&#41;"
        }
      },
      {
        "id":"5",
        "createdOn":"1446545553",
        "updatedOn":"1446545553",
        "ContentItem":{
          "source":"DEEZER",
          "type":"album",
          "location":"00011100",
          "sourceAccount":"mail@mail.com",
          "isPresetable":"true",
          "itemName":"Drones"
        }
      },
      {
        "id":"6",
        "ContentItem":{
          "source":"INTERNET_RADIO",
          "location":"00001",
          "sourceAccount":"",
          "isPresetable":"true",
          "itemName":"Radio Station"
        }
      }
    ]
  }
}
```

### /:deviceName/sources
This methods returns all configured sources on your SoundTouch. For every source, additional information (e.g. account name for Deezer) is also available.
In this example, all default sources are enabled and a Deezer account was attached. Spotify is not configured.
```javascript
{
  "sources":{
    "deviceID":"001122334455",
    "sourceItem":[
      {
        "source":"AUX",
        "sourceAccount":"AUX",
        "status":"READY",
        "isLocal":"true",
        "$t":"AUX IN"
      },
      {
        "source":"INTERNET_RADIO",
        "status":"READY"
      },
      {
        "source":"BLUETOOTH",
        "status":"UNAVAILABLE",
        "isLocal":"true"
      },
      {
        "source":"DEEZER",
        "sourceAccount":"mail@mail.com",
        "status":"READY",
        "$t":"mail@mail.com"
      },
      {
        "source":"SPOTIFY",
        "status":"UNAVAILABLE"
      }
    ]
  }
}
```

### /:deviceName/info
This method gets all known settings for the SoundTouch device. (E.g. The type of SoundTouch) 
```javascript
{
  "info":{
    "deviceID":"001122334455",
    "name":"Bathroom",
    "type":"SoundTouch 20",
    "margeAccountUUID":"1234567",
    "components":{
      "component":[
        {
          "componentCategory":"SCM",
          "softwareVersion":"10.0.11.24675.1494103 epdbuild.trunk.hepdswbld04.2015-11-04T13:43:25",
          "serialNumber":"XXXXXXXXXXXXXXXXXXX1"
        },
        {
          "componentCategory":"PackagedProduct",
          "serialNumber":"YYYYYYYYYYYYYYYYYYY1"
        }
      ]
    },
    "margeURL":"https://streaming.bose.com",
    "networkInfo":[
      {
        "type":"SCM",
        "macAddress":"001122334455",
        "ipAddress":"10.0.1.7"
      }, 
      {
        "type":"SMSC",
        "macAddress":"001122334455",
        "ipAddress":"10.0.1.7"
      }
    ],
    "moduleType":"sm2",
    "variant":"spotty",
    "variantMode":"normal",
    "countryCode":"GB",
    "regionCode":"GB"
  }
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


{"nowPlaying":{"deviceID":"001122334455","source":"DEEZER","sourceAccount":"mail@mail.com","ContentItem":{"source":"DEEZER","type":"album","location":"10506072","sourceAccount":"mail@mail.com","isPresetable":"true","itemName":"Drones"},"track":"Dead Inside","artist":"Muse","album":"Drones","art":{"artImageStatus":"IMAGE_PRESENT","$t":"http://api.deezer.com/album/10506072/image?size=big"},"time":{"total":"262","$t":"13"},"rating":"NONE","skipEnabled":{},"playStatus":"PLAY_STATE","shuffleSetting":"SHUFFLE_OFF","repeatSetting":"REPEAT_OFF","skipPreviousEnabled":{},"streamType":"TRACK_ONDEMAND","artistID":"705","trackID":"101215842"}}