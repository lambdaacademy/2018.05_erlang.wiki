## Problem description

In the winter months farmers keep their seedling in the greenhouse to begin the incubation period as early as possible. During these months it is extremely important to maintain a stable temperature and humidity within the greenhouse, so that the growth process is as effective as possible. The sooner a farmer can sell his agricultural yields, the higher price he can get. In the summer time prices drop as many farmers harvest their crops and there is a large supply of goods on the market.

After summer it is beneficial for farmers to preserve the harvested greens as long as possible, because in winter times prices of green-stuff raise again due to high demand and decreasing supply.

![tunel rozsadowy w Wawrzeńczycach](https://apollo-ireland.akamaized.net/v1/files/isf7kpa3mjkm-PL/image;s=644x461)

In the village of Wawrzeńczyce farmers keep their seedlings in tunnels like the one in the picture. The temperature should never drop below 0°C, which is a big risk for proper growth. Harvested plants, on the other hand, should be stored in the optimal temperature of 5.5°C. Lower or higher temperatures can damage the greens and reduce its quality.

## Hackathon goals

Design and implement a product, which helps farmers monitor their greenhouse and storehouse. Farmers should be able to see historical temperature and humidity levels. Farmers should note variations in temperature levels.

## Technologies and limitations

The product can be based on the GRiSP board and its temperature/humidity modules. The GRiSP board does not have RTC, but it has a WiFi module. Farmers have Android smartphones, which can be used to display the user interface. Electricity is available in both greenhouse and storehouse, but network coverage may be limited to GSM network only.

## First steps

* clone the repo :)
* install [GRiSP Plugin](https://github.com/grisp/rebar3_grisp);
* add your IP and hostname to `$REPO/grisp/grisp_base/files/erl_inetrc`;
* change `hostname` in `grisp/grisp_base/files/grisp.ini.mustache`;
* add the network SSID and the password to `$REPO/grisp/grisp_base/files/wpa_supplicant.conf`;
* deploy on SD card: 
```
rebar3 grisp deploy --relname rolnik --relvsn 0.1.0
```
* put SD card into GRiSP board, plug it into your macbook and press reset button;
* [connect over serial](https://github.com/grisp/grisp/wiki/Connecting-over-Serial) to find out GRiSP's IP;

### Remote shell: 
* add GRiSP's IP and hostname to your `/etc/hosts` file;
* start remote shell:
```
erl -sname my_remote_shell -remsh name@board -setcookie cookie
```
* to load modules start another shell in `$REPO` directory:
```
rebar3 as test shell --sname my_dev_node --setcookie cookie
```

```
(my_dev_node@Host)3> r3:do(compile).
Verifying dependencies...
Compiling grisp
Compiling my_project
ok
(my_dev_node@Host)4> nl(my_module).
```

### Example

Simple example with the use of ds18b20 thermometer can be found in `$REPO/src/rolnik_example.erl`.
Functions for reading temperature/humidity via ds18b20 (one wire) or Pmod Hygro (i2c) are provided in `$REPO/src/rolnik_device.erl` file.



### Useful links:

* [GRiSP Wiki](https://github.com/grisp/grisp/wiki) - more info on how to start working with GRiSP
* [GRiSP Github](https://github.com/grisp) & [GRiSP Specs](https://www.grisp.org/specs/)
* [1-Wire Digital Thermometer ](https://datasheets.maximintegrated.com/en/ds/DS18B20.pdf)
* [Pmod HYGRO](https://reference.digilentinc.com/_media/reference/pmod/pmodhygro/pmod-hygro-rm.pdf)

### Examples from 2018 School of Erlang:

* [e-mail notifications](https://github.com/sebb7/2018.05_erlang/tree/basic-prototype) by Sebastian
* [data visualisation](https://github.com/zofpolkowska/2018.05_erlang/tree/data_visualisation) by Zosia