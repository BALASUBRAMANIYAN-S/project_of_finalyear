# Secure PDS Supply Chain with Real Time Leakage Tracking using IoT

Final year project, B.E. Electronics and Communication Engineering,
Mookambigai College of Engineering, Pudukkottai (Anna University), May 2025.

Team: Balasubramaniyan S, Boopathirajan A, Mohamed Nowsath M, Seenivasan B
Guide: Mrs. PL. Natchiammai, Assistant Professor, Dept. of ECE

## About

Goods in the Public Distribution System (rice, wheat, sugar) often go missing
while they are being transported. Our project monitors the transport container
on the delivery vehicle so any loss on the way can be caught.

The hardware side uses an ESP32 with a load cell to weigh the stock, RFID to
check who is handling it, a vibration sensor to catch tampering, GPS for the
vehicle location and GSM to send SMS alerts. An LCD and buzzer show the status
on the container itself. Readings are pushed to Blynk IoT.

This repo has only the web dashboard. It shows:

- the current weight from the load cell
- underload and overload status
- a data log of every reading with date and time
- the container location on a map

Readings refresh every 5 seconds. Each reading is added to the data log,
which is saved in the browser (so it stays after a refresh) and can be
downloaded as a CSV file.

## Blynk pins used

| Pin | Value |
|-----|-------|
| V1  | Weight in grams |
| V3  | Underload (1 = yes) |
| V5  | Overload (1 = yes) |

## Running it

Open `index.html` in any browser. The values only show up when the hardware
is switched on and connected to Blynk.

To use it with another device, change the `token` in the script at the bottom
of `index.html`, and the map link if needed.

Note: the Blynk token is visible to anyone who opens the page. If this repo is
public, regenerate the token from the Blynk console after the demo.

## Tools

Arduino IDE, Cirkit Designer (simulation), Blynk IoT, HTML/CSS/JavaScript.
