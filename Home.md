Welcome Comrade!

Here you find excellent Python application that controls your Raspberry Pi I-o-T devices.  We have current big support and we have plans for bigger support too.  At the moment, we support:

* Pimoroni [Unicorn HAT](https://shop.pimoroni.com/products/unicorn-hat) and [Unicorn HAT HD](https://shop.pimoroni.com/products/unicorn-hat-hd)
* [MAX7219 8x8 Pixel LED](http://raspi.tv/2013/8-x-8-led-array-driven-by-max7219-on-the-raspberry-pi-via-python)
* [Blink(1) USB LED](https://blink1.thingm.com)
* PCD8544 LCD display (used in the original Nokia 3310 phones)

Access to these devices is provided using a simple-to-use and consistent web interface.  For example:

`http://192.168.1.1/v2/blink1/0?mode=glimmer&rgb=ff00ff`

Will tell the first Blink(1) connected to the Pi on 192.168.1.1 to glimmer magenta, while:

`http://192.168.1.1/v2/unicornhathd/0?mode=text&text=Hello, world!&icon=thing-world`

Will scroll the text "Hello, world!" on a Unicorn HAT HD using a globe icon.

For more information, check out the API Reference and, if you fancy writing a device driver, check out the Device Interface Reference.

