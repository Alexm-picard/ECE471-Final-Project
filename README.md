# Gas Sensor Web Server

A Raspberry Pi 3B+ reads a MiCS 5524 gas sensor and an SGP30 air-quality sensor and shows the readings live on a web page served by Flask. Final project for ECE 471 at the University of Maine, built with Siddhartha Bajracharya.

## Hardware

- Raspberry Pi 3B+
- MiCS 5524 gas sensor. Its analog output is read through an analog-to-digital converter on SPI bus 0, chip select 0, channel 0, and the code converts the 10-bit reading to volts against a 5 V reference.
- SGP30 air-quality sensor on I2C (SCL and SDA at 100 kHz), read for eCO2 and TVOC. The code sets a fixed baseline and humidity compensation for 22.1 °C and 44% relative humidity.

## Stack

Python, Flask, JavaScript, HTML and Tailwind CSS (loaded from a CDN).

## How it works

- `app.py` serves `templates/index.html` at `/` and the current readings as JSON at `/api/sensor_data`: `{"MiCS_5524": volts, "SGP30_co2": eCO2, "SGP30_tvoc": TVOC}`.
- `static/app.js` fetches `/api/sensor_data` every second and updates the page.
- `final_project.py` prints the SGP30's eCO2 and TVOC readings to the terminal once a second.
- `test_db.py` prints the readings stored in `sensor_data.db` (SQLite). The code in `app.py` that wrote to the database is commented out.

## Run it on the Pi

1. Turn on I2C and SPI: run `sudo raspi-config`, open Interface Options, enable both, and reboot.
2. Install and start the server:

   ```bash
   git clone https://github.com/Alexm-picard/ECE471-Final-Project.git
   cd ECE471-Final-Project
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   python app.py
   ```

3. Open http://127.0.0.1:5000 in a browser on the Pi. `app.py` starts Flask's development server, which only listens on the Pi itself.

The original environment used Python 3.9.

## Credits

Built with Siddhartha Bajracharya for ECE 471 at the University of Maine.
