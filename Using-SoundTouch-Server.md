## Basics

After running the set-up guide to start the soundtouch server, your server will expose a web address to read and give instructions.

The ip address that should be used is the ip address of the machine running this server. The port is always 5006.
E.g. http://127.0.0.1:5006/

The SoundTouch Server should run on the same network as all your SoundTouch devices.

## Overview
* http://127.0.0.1:5006/device/list
* http://127.0.0.1:5006/device/listAdvanced
* http://127.0.0.1:5006/device/:device/:name
* ...

## SoundTouch Discovery
### /device/list
This url will return a JSON object with the found soundtouch devices on your network. When unplugging one of your soundtouches, the device will not be in the list when making a new requests. Even the soundtouches that are powered off are returned. Per soundtouch, only the basic information is displayed.
```javascript
{
 TODO: 'TODO'
}
```

### /device/listAdvanced
This url will return a JSON object with the found soundtouch devices on your network. When unplugging one of your soundtouches, the device will not be in the list when making a new requests. Even the soundtouches that are powered off are returned. This advanced view will display all information known about the soundtouch.
```javascript
{
 TODO: 'TODO'
}
```

### /device/:device/:name
When :device is mentioned in a url, the name of the soundtouch should be used. This name can be retrieved by requesting '/device/list' and choose the soundtouch you want to control or approach.
This will change the name of your SoundTouch. This means that for your next call to the SoundTouch, you'll need to use the new name.
```javascript
{
 TODO: 'TODO'
}
```
## Getting information from your soundtouch

When :device is mentioned in a url, the name of the soundtouch should be used. This name can be retrieved by requesting '/device/list' and choose the soundtouch you want to control or approach.

### /:device/volume
This url will return a JSON object with the volume of that soundtouch.
```javascript
{
 TODO: 'TODO'
}
```

## Sending commands to your SoundTouch

When :device is mentioned in a url, the name of the soundtouch should be used. This name can be retrieved by requesting '/device/list' and choose the soundtouch you want to control or approach.

### /:device/volume/:volume
This url will set the volume for the selected SoundTouch.
> :volume should be replaced with the volume you want to set. A number between 0 and 100.

```javascript
{
 TODO: 'TODO'
}
```

## Specials