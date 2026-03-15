## Function and Sub-function

|Functions from User Perspective|Functions from User Perspective|
|-------------------------------|-------------------------------|
|Recieve item|Transfer items to sorting stage|
|Sort items|Distinguish item type|
|Store items|Determine the category of item|
|Retrieve items on request|Assign identification code|
|Dispatch items           |Analyze available space
|Provide inventory informaton |Match item characteristics with location|
| |Assign storage position|
| |Transport item to assigned location|
| |Update storage status|
| |Update quantity and location records|
| |Recieve retrieval request|
| |Identify storage position|
| |Access stored item|
| |Transfer item to output area|
| |Update and display inventory records|
| |Release the item for delivery|

## Function Tree

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/ef7dd427-36c3-4dc9-9d28-c894635e2dca" />

## Morphological Chart

|Serial No.|Sub functions|Means 1|Means 2|Means 3|Means 4|
|----------|-------------|-------|-------|-------|-------|
|1|Accept incoming materials|Automated gate releasing boxes from storage bin|Vibrating feeder mechanism|Gravity chute feed system|Manual loading platform with sensor detection|
|2|Transfer items to sorting stage|Belt conveyer system|Roller conveyer|Linear slide mechanism|Line-following mobile robot|
|3|Distinguish item type|Camera vision detection|QR code scanning|Color sensor detection|RFID tag identification|
|4|Match item characteristics with location|ESP32 microcontroller algorithm|
|5|Transport items to assigned location|Stepper motor driven sorting flaps|Pneumatic push driver|Robotic arm placement|Forklift mechanism|
|6|Recieve retrieval request|Button panel selection|Web dashboard|Keyboard input|
|7|Transfer item to output area|Robotic arm manipulator|
|8|Update inventory records|Shelf weight sensors|Infrared occupancy sensors|Count increments for each item sorted|
|9|Display inventory records|LCD display|

## Concept Design

|Serial No.|Sub functions|Concept 1|Concept 2|Concept 3|Concept 4|
|----------|-------------|---------|---------|---------|---------|
|1|Accept incoming materials|Gravity chute feed system|Automated gate releasing boxes from storage bin|Vibrating feeder mechanism|Manual loading platform with sensor detection|
|2|Transfer items to sorting stage|Belt conveyer system|Roller conveyer|Linear slide mechanism|Line following mobile robot|
|3|Distinguish item type|Camera module|QR code scanning|Color sensor detection|RFID tag identification|
|4|Match item characteristics with location|ESP32 microcontroller algorithm|ESP32 microcontroller algorithm|ESP32 microcontroller algorithm|ESP32 microcontroller algorithm|
|5|Transport items to assigned location|Stepper motor driven sorting flaps|Forklift mechanism|Robotic arm placement|Pneumatic push driver|
|6|Recieve retrieval request|Web dashboard|Keyboard input|Button panel selection|Button panel selection|
|7|Transfer item to output area|Robotic arm manipulator|Robotic arm manipulator|Robotic arm manipulator|Robotic arm manipulator|
|8|Update inventory records|Infrared occupancy sensors|Shelf weight sensors|Count increments for each item sorted|Count increments for each item sorted|
|9|Display inventory records|LCD display|LCD display|LCD display|LCD display|

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/a0aa13f8-e8ca-418d-aadb-24bec54c29cf" />








