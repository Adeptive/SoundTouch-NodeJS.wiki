## Basics

After running the set-up guide to start the soundtouch server, your server will expose a web address to read and give instructions.

The ip address that should be used is the ip address of the machine running this server. The port is always 5006.
E.g. http://127.0.0.1:5006/

The SoundTouch Server should run on the same network as all your SoundTouch devices.

## Overview
* http://127.0.0.1:5006/device/list
* ...

## SoundTouch Discovery
### /device/list
This url will return a JSON object with the found soundtouch devices on your network. When unplugging one of your soundtouches, the device will not be in the list when making a new requests. Even the soundotouches that are powered off are returned.
```javascript
{
 TODO: 'TODO'
}
```

## Getting information from your soundtouch

## Setting information to your soundtouch

## Specials