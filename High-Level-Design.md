# vCar High Level Structure

The vCar platform allows for 3 points of entry along with varried degree of control. They are as follows in order of increasing control
 * vCar Frontend
 	 * This layer is available through a public website which allows the user to use predetermined car models by sending CAN messages from the frontend.
 	 * This is intended to be used for quickly testing a few CAN messages.
 	 * vCar Frontend implements vCar API.
 * vCar API
 	 * This layer is available as public API who's documentation can be found in the #vCar-API.md wiki page.
 	 * This is intended to be used for light weight application development without needing to compute the operations of a vehicle's CAN system locally.
 	 * vCar API implements vCar Embedded
 * vCar Embedded
 	 * This layer is available as a locally hostable C++ library who's documentation can be found in the #vCar-Embedded.md iki page.
 	 * This is intended to be used as a virtual network of CAN BUS systems which represent a car hosted locally. CAN messages can be sent to this virtual car directly from the program which implements it or from any other program which can connect to the virtual CAN network.