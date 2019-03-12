## Problem description

### First steps:

* clone the repo :)
* add your IP and hostname to `$REPO/grisp/grisp_base/files/erl_inetrc`;
* add the network SSID and the password to `$REPO/grisp/grisp_base/files/wpa_supplicant.conf`;
* deploy on SD card: `rebar3 grisp deploy --relname rolnik --relvsn 0.1.0`;
* put SD card into GRiSP board, plug it into you macbook and press reset button;
* 


### Useful links:

* [GRiSP Github](https://github.com/grisp) & [GRiSP Specs](https://www.grisp.org/specs/)
* [1-Wire Digital Thermometer ](https://datasheets.maximintegrated.com/en/ds/DS18B20.pdf)
* [Pmod HYGRO](https://reference.digilentinc.com/_media/reference/pmod/pmodhygro/pmod-hygro-rm.pdf)

### Examples from 2018 School of Erlang:

* [e-mail notifications](https://github.com/sebb7/2018.05_erlang/tree/basic-prototype) by Sebastian
* [data visualisation](https://github.com/zofpolkowska/2018.05_erlang/tree/data_visualisation) by Zosia