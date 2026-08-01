# Overview: Project StackWarden

As a person who has a combination of electric mini split, electric resistive heating, oil heat and wood stove, I have to balance the types of fuels and their readiness throughout the year.
While I could look at all of the types of heating fuel sources, the one which is the least accessible but most critical for timing, is wood.

The moisture level and the general health of the wood pile, or stack depending on the level of processing, determines how much other fuels I can offset.

However, getting this data remotely is non-trivial or at least, expensive from what I can find.

Therefore, as an engineer, I want to build a remote sensing station, in which measurement of a wood log's moisture content is continually tested, so that I can prepare the pile or the processing based on that information and be given an event to wait for, vs scheduling time to constantly check the pile manually.

This is the first pass of a remote wood pile moisture sensor, which will let me to check the relative moisture of a log in my wood pile for winter fuel. If this works well, the platform will support other sensor bundles for the other fuel types.

The setup intends to use as many reusable parts, such as soda bottles or other items as possible to permit the system to operate in poor weather year round.

The probe at this time, will either need to be a cost effective commercial probe which can be adapted to use by the RPI's GPIO and interpreted or it needs to be made.

If the probe need to be made, an impedance measurement will need to be made and a commercial probe will be used to calibrate basic sensitivity.

The moisture reading as a probe available to the RPI and able to emit that data in such a way that it can function as a remote sensing station, is the real goal. The handling of the probe may take some development.

Messages from the remote probe should be sent to a file or a dashboard or some kind of service to be charted or at least reviewed.

```mermaid
flowchart LR
    A[Wood Pile] --> B[Moisture Sensor]
    B --> C[Raspberry Pi]
    C --> D[Wifi]
    D --> E[Server]
```

# Target Build System
I plan on using the Yocto build system.

# Hardware Platform
I am going to use the Raspberry pi (RPI) 4 Model B/8GB.

I have sourced this device myself.

# Open Source Projects Used
TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

I may use an open source MQTT server and potentially grafana to plot the data. Minimum, I would use libraoffice spreadsheets to render the data into graphics to see the moisture change over time.

# Previously Discussed Content

For the core image, I plan to use the AESD Socket and build image materials as the base. I may be able to reuse the driver interactions for the probe, depending on what I find when I start to inspect the hardware of the probe, which has yet to arrive at the start of this.

I am also considering using the socket server on more than one side- potentially on the remote side with the probe and the server side.

1. https://github.com/cu-ecen-aeld/assignment-9-zaransage
2. https://github.com/cu-ecen-aeld/assignments-3-and-later-zaransage

# New Content

I plan on using the lessons learned in the MQTT portion of the class to handle either data transfer, or commands or telemetry.


# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization

Primary project page: https://github.com/users/zaransage/projects/2/views/1?groupedBy%5BcolumnId%5D=367603255

Buildroot or Yocto Repository will be hosted at (https://github.com/cu-ecen-aeld/assignment-9-zaransage).

Application Stack Wardern specific code will be hosted in in a repository at [TBD]

