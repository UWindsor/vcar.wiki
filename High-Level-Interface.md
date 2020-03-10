# vCar High Level Structure

The entire vCar application consists of 4 components:
* vCar Server
* vCar Embedded
* vCar Components
* vCar Web Interface

| Element            | Description                                                                                                                                                           |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| vCar Embedded      | The vCar embedded submodule is used within vCar components in order to parse and send CAN messages to/from the CAN bus.                                               |
| vCar Components    | vCar components emulate real world ECUs used in the vehicles, vCar comes with prebuilt with basic components and also a template to create your own.                  |
| vCar Web Interface | The Web Interface is built for easy UI control of the vCar server and a comprehensive real time view of the component states.                                         |
| vCar Server        | The vCar server is the centre of this whole architecture, all of the vCar embedded components will connect to the server in order to send and/or receive CAN signals. |
