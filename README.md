Overlay /system/vendor/etc/displayconfig/*.xml to change diplay values.

Requires a Metamodule on KernelSU.


/sys/class/backlight/panel0-backlight/max_brightness will read 486

Manual adjustment only goes up to 255 can be seen in /sys/class/backlight/panel0-backlight/brightness

This can be manually forced to max by writing into brightness.
