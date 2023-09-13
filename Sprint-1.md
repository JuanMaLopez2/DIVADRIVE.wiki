# 1. Introduction
## 1.1 Purpose
Generate jobs while making a safe environment for women that have the need of transporting thought the city.
## 1.2 Scope
* The software product to be produced is a ride-sharing platform tailored exclusively for women. * This platform, DivaDrive will operate as a mobile application for passengers and drivers. 
* It will serve as a platform connecting women passengers with women drivers. 
* Passengers will be able to request rides through the web app, specify their pickup and drop-off locations, and track the driver's location in real-time. 
* Drivers will receive ride requests, navigate to the passenger's location, and provide safe and comfortable transportation. 
* We will create a safer and more comfortable ride-sharing experience for women passengers. 
* By exclusively connecting them with women drivers, the software aims to address safety concerns that some women may have when using conventional ride-sharing services.
## 1.3 Product overview
### 1.3.1 Product perspective
The web app will use the Google Maps API to display the routes used and show the driver's and passenger's location, while the Django backend will manage ride requests, driver assignments, payment processing, and store the user's information. 
### 1.3.2 Product functions
* The major system capabilities of the ride-sharing platform include user registration, ride booking, real-time tracking, secure payments, driver management.  
* The system operates within the conditions and constraints of gender exclusivity, data privacy, legal compliance, and technical dependencies. 
* Meeting these conditions and addressing these constraints is essential for the successful implementation and operation of the platform.
### 1.3.3 User characteristics
The intended group of users for the platform are women passengers and women drivers. The platform is specifically tailored to cater to the unique needs and concerns of these users, emphasizing on their safety.
### 1.3.3 Limitations
1. Like our biggest competitor (Uber) we share the same legal restriction, because in Colombia it's illegal to use your car with a different use case than the one specified in the car's transit license. \
1. The web-app has to be connected to the internet in order to be used. \
1. The app can only be used by women.
## 1.4 Definitions
**Django:** Open-source web framework written in Python that simplifies and streamlines the development of complex web applications by providing pre-built components and tools for tasks like database management, URL routing, and user authentication. \
**Google Maps API:** Is a set of programming interfaces provided by Google that allows developers to integrate dynamic mapping and geolocation features into their applications. This API enables applications to display maps, calculate routes, and offer location-based services using Google's extensive mapping and geographic data.
# 2. References
Among the problems that will be solved by the initiative are mainly included: the difficulty of transport late at night, the safety for the ladies when transporting, the reliability and time.
Due to the high levels of violence that are registered in the area of the Valle de Aburra towards women in the different transport platforms, it is intended to help reduce all these indices, such as physical and verbal aggression and violations of women. from the area.
Presumed femicides: during the year 2020, 2,020 homicides were registered in Antioquia. Of these cases, 151 corresponded to women, which represents 7% of the total; 22 of these homicides were classified by the National Police as femicides.
# 3. Specific Requirements

## 3.1 External interfaces

* a) Name: Google maps Api

* b) Description: visualization of the map and the design of routes.

* c) Source/Destination: Output routes.

* d) Valid Range/Tolerance: //

* e) Units of Measure: N/A

* f) Timing: less than a second

* g) Relationships: N/A

* h) Screen Formats/Organization: N/A

* i) Window Formats/Organization: Within the app's main interface, accessible from the trip menu.

* j) Data Formats: a json archive.

* k) Command Formats: N/A

* l) End Messages: N/A

## 3.2 Functions
* Accept User Registration
* Log In/Log Out
* Create a trip Request
* View trip Status
* Accept/Decline trip Request
* Confirm trip Completion
* Request to join Divadrive as a driver
* Confirm trip
* Cancel trip
* Rate users
* View user history
* Notifications for new trip requests (drivers)
* Manage account settings
* Contact support
* Provide feedback
* Search for locations on the map
* Estimate trip time
* Display map with route for trip
## 3.3 Usability requirements
* Users shall be able to create accounts using their email addresses.
* The app shall provide a quick and intuitive search feature for users to locate specific destinations on the map.
* Users shall be able to provide feedback directly from within the app.
* Users shall have the ability to easily switch between interfaces.
* The app shall provide clear, concise, and user-friendly error messages in cases of failed actions, emphasizing solutions and necessary steps to rectify the situation.
## 3.4 Performance requirements
* login takes less than 10 seconds
* facial recognition takes less than 5 seconds
* the trip request is sent in less than 2 seconds
* messages sent between driver and passenger take less than 0.5 seconds to be sent
* the response to a ride request takes less than 1 minute
## 3.5 Logical device requirements
* The payment history of each user will be saved
* The travel history of each user will be saved
* Save the payment information (credit / debit card) of each user
* Personal information of each user
* recurring destinations
## 3.6 Design constraints
* the design is limited or conditioned for the exclusive use of women.