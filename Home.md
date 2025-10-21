Use Case 15 - Backup of V-16 Signal Connections (Protocol A)

**1.	Objective**

This document is prepared with the aim of serving as a guide for the development of the functionalities required as a backup service in the event of connections of V-16 devices using Protocol A, as described in the Resolution of November 30, 2021, from the Directorate-General for Traffic, which defines the protocol and format for sending data from the V-16 signal to the National Access Point, within the scope of Directive 2010/40/EU of the European Parliament and of the Council of July 7, 2010, which establishes the framework for the implementation of intelligent transport systems in the road transport sector.

**2.	Antecedentes**

On May 23, 2022, the Directive Document MOV 3/2022 was published: Process for the certification of V-16 signals connected to DGT 3.0. [[https://www.dgt.es/muevete-con-seguridad/conoce-las-normas-de-trafico/todas-las-normas/]](https://www.dgt.es/muevete-con-seguridad/conoce-las-normas-de-trafico/todas-las-normas/) As a complement to this, a guide has been published with the field lengths referenced in this regulation and in the Resolution of November 30, 2021, from the Directorate-General for Traffic, which defines the protocol and format for sending data from the V-16 signal to the National Access Point, within the scope of Directive 2010/40/EU of the European Parliament and of the Council of July 7, 2010, which establishes the framework for the implementation of intelligent transport systems in the road transport sector.

**3.	Data model**

As indicated in the reference documentation, it is necessary to have, in addition to a standard channel (Protocol A), a standardized language that enables interoperability between different manufacturers. This is achieved through the standardization of the data model that devices are required to send to the operator, who then routes it to the manufacturer’s cloud.

Below is a description of the set of required attributes, with the fixed length of each.

| Scope        | Field              | Len  | Description                                                                     |
|--------------|--------------------|------|---------------------------------------------------------------------------------|
| message      | Length             | 3    | Length of the current frame                                                     |
|              | Frame Version      | 3    | Version of the frame                                                            |
|              | Frame Type         | 1    | Frame Type: 0 = Incident Start, 1 = Incident, 2 = Incident End                  |
|              | Sequence           | 3    | Sequential number increased per transmitted frame, reset per incident. First sequence must be 000 |
| device       | Manufacturer ID    | 4    | Manufacturer ID provided by DGT3.0 [Link to documentation](https://github.com/dgt30-eng/Use-case-1/wiki/Event)                                     |
|              | SW Version         | 2    | Software version                                                             |
|              | HW Version         | 2    | Hardware version                                                             |
|              | Device ID          | 8    | Integer number that uniquely identifies the device.                                                                |
| quality      | Battery            | 2    | Voltage multiplied by ten, in integer format.                                                                |
|              | Activation Time    | 3    | Awake time since button press (in minutes)                                      |
|              | IMEI               | 15   | ASCII character string. IMEI="000000000000000"                                  |
|              | Cell + ECL         | 8    | 30-bit Cell ID (28 bits actually used) + ECL                                    |
|              | RSSI               | 4    | Received signal strength level                                                  |
|              | RSRP               | 4    | Reference signal received power                                                 |
|              | RSRQ               | 4    | Reference signal received quality                                               |
|              | PLMN               | 6    | PLMN (Public Land Mobile Network) ASCII string 5 to 6 digits (MCC MNC)          |
|              | Auxiliary          | 5    | Auxiliary field reserved for future use                                         |
| location     | NS                 | 1    | N (North) or S (South) (1 character)                                            |
|              | DD.DDDDDD          | 9    | Latitud Grados (DD.DDDDDD)                                                      |
|              | EW                 | 1    | E (Este) o W (oeste) (1 caracter)                                               |
|              | DDD.DDDDDD         | 10   | Latitude Degrees (DDD.DDDDDD)                                                   |
|              | YYYYMMDDHHMISS     | 14   | UTC GPS TIMESTAMP                                                               |
|              | Altitude           | 4    | Meters, integer                                                                 |
|              | EPE_horiz          | 2    | Horizontal Position Error (meters), integer                                     |
|              | Satellites         | 2    | Number of satellites                                                            |
|              | HDOP               | 5    | Horizontal Dilution of Precision * 100, integer                                 |


The attributes related to message, device, and quality shall be provided in text format, as well as those related to location, also in text format. Consultations with hardware manufacturers have confirmed that this is the most efficient solution from the perspective of the chip managing the device.

If any of the fields use fewer characters than those defined in the table above, the field must be left-padded with as many zeros as necessary to reach the required number of characters established for that field.

Below are two examples of frames following the above format. The first frame corresponds to the start of an incident, and the second one to the end of the same incident after several messages.

1. 125001000071060101yFjRSR5I0110012345678987654312345678001000100010ABCCBAXXXXXN40.509784W003.743978202209020844180100020500001
2. 125001201571060101yFjRSR5I0110012345678987654312345678001000100010ABCCBAXXXXXN40.509784W003.743978202209020844190100020500001

**Note on missing GPS location in the message**

If GPS location information cannot be obtained, the generated frames will exclude this data. In such cases, it is not necessary to send the frame to the platform.