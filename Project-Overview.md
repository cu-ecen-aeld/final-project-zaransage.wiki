# Overview: Project StackWarden

As a person who has a combination of electric mini split, electric resistive heating, oil heat and wood stove, I have to balance the types of fuels and their readiness throughout the year.
While I could look at all of the types of heating fuel sources, the one which is the least accessible but most critical for timing, is wood.

The moisture level and the general health of the wood pile, or stack depending on the level of processing, determines how much other fuels I can offset.

However, getting this data remotely is non-trivial or at least, expensive from what I can find.

Therefore, as an engineer, I want to build a remote sensing station, in which measurement of a wood log's moisture content is continually tested, so that I can prepare the pile or the processing based on that information and be given an event to wait for, vs scheduling time to constantly check the pile manually.

This is the first pass of a remote wood pile moisture sensor, which will let me to check the relative moisture of a log in my wood pile for winter fuel. If this works well, the platform will support other sensor bundles for the other fuel types.

The setup intends to use as many reusable parts, such as soda bottles or other items as possible to permit the system to operate in poor weather year round.

The probe will be a cost effective commercial probe which can be adapted to use by the RPI's GPIO and interpreted or it needs to be made.

1. Probe today is a Triplett MS40 Moisture Meter.

If the probe need to be made, an impedance measurement will need to be made and a commercial probe will be used to calibrate basic sensitivity. (Still only need to consider this if the current probe fails).

The moisture reading as a probe available to the RPI and able to emit that data in such a way that it can function as a remote sensing station, is the real goal. The handling of the probe may take some development.

Messages from the remote probe should be sent to a file or a dashboard or some kind of service to be charted or at least reviewed.

### Scenario 1:

```mermaid

flowchart LR
    A[Wood Pile] --> B[Moisture Sensor]
    B --> C[Raspberry Pi]
    C --> D[Wifi]
    D --> E[Server]
```
### Scenarion 2:

```mermaid

flowchart LR
    A[Moisture Sensor] --> B[Camera] --> C[Local Model Processing] --> D[Metrics] --> E[Server DB Storage]

```

### Scenario 3:

```mermaid

flowchart LR
    A[Moisture Sensor] --> B[Photo Transistor or Resister per LED] --> C[GPIO pins RPI] --> D[Register each value per dedicated pin] --> E[Metrics] --> F[Server DB Storage]

```

### Scenario 4: Current Selected Architecture

```mermaid
flowchart LR
    A["Wood moisture meter LED display"] --> B["12 phototransistors: 4 x 3 array"]
    B --> C["Three ADS1115, I2C or GPIO expanded ADCs"]
    C --> D["Raspberry Pi 4: Yocto Linux"]
    D --> E["Wi-Fi and MQTT broker"]
    E --> F["Remote logging and reporting"]
```

#### Current Selected approach:

The project will use phototransistors positioned against the commercial moisture meter's LED display. Each sensor produces an analog signal, read through I2C analog to digital converters (ADC) by the Raspberry Pi. Specific transistor which fires will provide the indication of how much moisture is read. The meter has approximately 13 LED positions.

The planned configuration uses a 4 x 3 phototransistor array with up to 12 ADC channels. 

# Target Build System
I plan on using the Yocto build system.

# Hardware Platform
I am going to use the Raspberry pi (RPI) 4 Model B/8GB.

I have sourced this device myself.

# Open Source Projects Used

I may use an open source MQTT server and potentially Grafana to plot the data. Minimum, I would use LibreOffice spreadsheets to render the data into graphics to see the moisture change over time.

I am also going to see if I can use Open CV as a viable way to read the probe data consistently.

I have a few projects I want to consider for MQTT brokers and interfacing with some of the analog to digital converters.

1. Eclipse Mosquitto: https://mosquitto.org
    a. MQTT broker for receiving StackWarden telemetry. 
    b. Intended deployment is a container on a local network VM or server, with Raspberry Pi hosting as an alternative.

2. Eclipse Paho: https://github.com/eclipse-paho/paho.mqtt.c
    a. Candidate MQTT client library for publishing sensor measurements from the Raspberry Pi.

3. Linux I2C interface: https://docs.kernel.org/i2c/dev-interface.html  
    a. Used to communicate with ADS1115 analog to digital converters.

4. OpenCV: https://opencv.org
    a. May use this for interpreting signal.

5. Grafana: https://grafana.com/oss/grafana
    a. May use this for viewing telemetry on status of moisture.

# Previously Discussed Content

For the core image, I plan to use the AESD Socket and build image materials as the base. I may be able to reuse the driver interactions for the probe, depending on what I find when I start to inspect the hardware of the probe, which has yet to arrive at the start of this.

I am also considering using the socket server on more than one side, potentially on the remote side with the probe and the server side to share data.

1. https://github.com/cu-ecen-aeld/assignment-9-zaransage
2. https://github.com/cu-ecen-aeld/assignments-3-and-later-zaransage

# New Content

I plan on using the lessons learned in the MQTT portion of the class to handle either data transfer, or commands or telemetry.


# Shared Material
I am going to use the previous lessons for both the Yocto build project for the image.


# Source Code Organization

Primary project page: https://github.com/users/zaransage/projects/2/views/1?groupedBy%5BcolumnId%5D=367603255

StackWardern specific RPI image and Yocto code will be hosted in in a repository at https://github.com/cu-ecen-aeld/final-project-zaransage

The actual application code for the StackWarden is https://github.com/zaransage/StackWarden 

# Schedule and Issue Tracking

- [Final Project Schedule](https://github.com/cu-ecen-aeld/final-project-zaransage/wiki/Final-Project-Assignment-Schedule-Page)
- [StackWarden Issues](https://github.com/zaransage/StackWarden/issues)
- [GitHub Project Board](https://github.com/users/zaransage/projects/2)


# Team Members

1. Dana Marble
