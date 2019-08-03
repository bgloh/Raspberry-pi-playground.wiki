### I2S

Raspberry Pi 3 I2S pinout <br>
The GPIO you want are

18 PCM_CLK = BCK = BCLK <br>
19 PCM_FS = LRCK = WSEL <br>
20 PCM_DIN <br>
21 PCM_DOUT <br>
No others are accessible from the Pi3B expansion header.

See the PCM/I2S Audio section (page 119) of the Broadcom peripherals document.

![I2S Pinout](https://github.com/bgloh/Raspberry-pi-playground/blob/master/img/raspberry%20pi%203%20I2S%20pinout.PNG)
