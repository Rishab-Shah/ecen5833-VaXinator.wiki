## Project Overview
Our Project goal is to track the complete status of the vaccines which are transported
from the manufacturing facility to the distribution facility to ensure its potency and efficacy. This
project goal is a subset of a generic in-transit Asset tracking system.

VaXinator is used to monitor the status of vaccines during shipping. Our product is
mounted on the vaccine container or any container in general as per user application needs.

It analyzes the Temperature and Humidity of the storage facility at particular intervals to
understand if the vaccines got transported in the prescribed temperature ranges. Also, an IMU
sensor is used to determine if the handling of the vaccines was done with extra care and the
container didn’t face any shocks during transportation.

In case of any shock or abnormal condition detection, those values will be stored in data
storage along with timestamp. Additionally, the GPS is used to collect the timestamp and
location information to help in the error logging process.

On arrival of the container at the destination, it can be verified for its validity by collecting
error logs stored in VaXinator using Bluetooth technology. If a smartphone app shows status as
in Good Condition then the container’s content will be passed on. In case if the app shows a
status as in Bad condition then the container will be sent for further scrutiny.

VaXinator can be powered up using a battery and USB for charging the battery for
having portable usage during in-transit.

## Features/Specifications:
1. Temperature & Humidity Monitoring: Track the health status of the asset.
2. Vibration Detection: To detect if any mishandling of the package is done
3. Location and time based monitoring - to keep track of all abnormal event occurrence with
their location as well as time
4. Error Logging - Flash memory of 512KB to store the information OF ERRORS
5. Transferring error log through bluetooth to provide an ease to access the data.
6. Battery and USB provision - To charge the product in-transit as well as ensure the device
can operate over a duration of 24 hours without battery.

## Hardware Block Diagram:
![image](https://user-images.githubusercontent.com/77663015/169679509-5f5c2f85-5872-47e3-9acd-9fe8aa6af187.png)

## Software Block Diagram:
![image](https://user-images.githubusercontent.com/77663015/169679640-aa8b19ac-b0a3-4f4a-be73-9952e89918df.png)

## Team project members:
* Rishab Shah
1. PCB layout first draft
2. Worked on IMU sensor for Low power mode configuration
3. Worked on FLASH memory for error logging

* Mukta Darekar
1. Schematic for the hardware
2. Worked on TRH sensor
3. Worked on GPS sensor

## Report Link:
[Altium custom hardware](https://github.com/Rishab-Shah/ecen5833-VaXinator/blob/main/Reports/Team4_Nexus_VaXinator_Schematic_05_04_2022.pdf)

[Project Report](https://github.com/Rishab-Shah/ecen5833-VaXinator/blob/main/Reports/VaXinator_ProjectReport.pdf)


