1. Complete initial setup
2. Enable `I2C` using `sudo raspi-config` command. 
3. Connect `OLED` and `DHT` using the following circuit. 
![circuit](https://i.imgur.com/B9UPwCJ.png)
4. Install `luma.core` using `pip3 install luma.core`, if that doesn't work try this one instead - `pip3 install --user luma.core` 
5. To install examples go here and follow the instructions from the repo : https://github.com/rm-hull/luma.examples 
6. Try out an example from a folder. Example `python3 clock.py`