# Hotel-Item-Management-System


#### **Problem Statement**

All the hotels have items required for maintaining ambience of room:

* Pillows
* Pillow Covers

* Blankets
* Bed Sheets

* Curtains
* Towels

* Floor-Mats

Some hotels which have a strong financial background have the ability to keep the items in inventory in an organized way, and have their count.So that whenever cleaning is required, the out count is same as in count, preventing the loss of items.

But, small hotels, which dont have proper monitoring system of inventory, tend to the loss of items, making the ambience feel poor.This happens due to the weak financial background of the hotel and unable to maintain a in-out monitoring system.

#### Solution

A scanner based system, which scans QR/Bar code on the item, before and after cleaning. A UI which shows the IN/OUT Count as to prevent any loss of items by the 3rd Party cleaning partners. A database which stores all the info about the cleaning

#### Technical Architecture

Required- AWS IoT, Backend server(Either cloud or local server), Front-end UI(React), Postgres Table

###### FrontEnd - (React.js, CSS)

* item type select button, out scan button(update the QR in db as scanned), in scan button(update the QR in db as scanned), out count display, in count display, update button (over-> send count to db as new count)
* new item scan button->new item type select button, (store in specific table in db)

* view history button(displays all the in and out dates)
* send all the info to AWS IOT Topics

###### Backend - (Python, JS, AWS IoT, Local Postgres)

* hear the AWS IOT Topics and
* send to database

* if some thresholds like incount and outcount dont match, alert
* send the data back to UI using JS

###### Postgres table architecture -

* 7 tables for the 7 items - Item ID, Item name, RFID value, in count, in timestamp, out count, out timestamp, total washes(incriment when new count updated),
* 1 table for login credentials
