
## Synopsis

Halon brings together the wonderful world of mini gadgets designed for Raspberry Pi and other similar devices.  The aim is to provide a consistent interface that allows users to quickly and easily generate alerts and notifications without needing to know how the specific gadget works, or even which gadget is connected.

## How it works

When launched, Halon will discover the different types of gadget connected to the device.  It will then start a webserver running on a specific port (which can be changed).  After that, it's just a case of sending a `GET` request with the alert details.

## Supported gadgets

At the moment, we support:

* Pimoroni [Unicorn HAT](https://shop.pimoroni.com/products/unicorn-hat) and [Unicorn HAT HD](https://shop.pimoroni.com/products/unicorn-hat-hd)
* [MAX7219 8x8 Pixel LED](http://raspi.tv/2013/8-x-8-led-array-driven-by-max7219-on-the-raspberry-pi-via-python)
* [Blink(1) USB LED](https://blink1.thingm.com)
* PCD8544 LCD display (used in the original Nokia 3310 phones)

## Request syntax

`http://server:port/v2/{gadget}/{unit}?{command}`

`{gadget}` is the name of the gadget; if you have more than one of the same gadget type, you can talk to each gadget using a different `{unit}` number.  `{command}` is the command to send to the specific gadget.

## Example requests

Assuming Halon is running on port 6789 on a device called `cs30`, the following:

`http://cs30:6789/v2/blink1/0?mode=glimmer&rgb=ff00ff`

Will tell the first Blink(1) to glimmer magenta.

This:

`http://cs30:6789/v2/unicornhathd/0?mode=text&text=Hello, world!&icon=thing-world`

Will scroll the text "Hello, world!" on a Unicorn HAT HD using a globe icon.

For more information, check out the API Reference and, if you fancy writing a device driver, check out the Device Interface Reference.

### V3 syntax

`http://server:port/v3/{gadget}/{unit}/{command}[?{additional arguments}]`
