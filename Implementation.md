# Android

## LoginActivity

The first activity presented to the user is LoginActivity, which is used for user authentication and registration. Additionally, it allows setting the IP address and port of the Raspberry Pi server to which it will connect. This activity provides the necessary UI elements to perform the aforementioned functions. After logging in, the user is redirected to MainActivity.

## MainActivity

MainActivity is the central activity of the application and consists of several components:
* Recording List: This component includes a list that shows all the recordings available on the server. Each entry in the list represents a recording and consists of the following elements:
* Delete Button: This button allows users to delete the selected recording.
* Play Video Button: Clicking this button opens the VideoPlayerActivity, which will play the selected recording. This button corresponds to the "body" of the respective entry in the list.
* Logout Button: Users can log out of MainActivity by clicking this button, which redirects them back to LoginActivity.
* Streaming Button: This button allows requesting camera streaming from the server. If successful, the stream is played back by the VideoPlayerActivity.

## VideoPlayerActivity

Finally, VideoPlayerActivity is responsible for playing videos or streams captured by the camera. This activity incorporates the VLC video player, available through the official VLC library: "LibVLC". A URL is used as the player's source, which can be a video URL or a stream URL.

## Communication

Communication between the Android application and the server is done using the HTTP protocol and consists of the following requests (Raspberry Pi REST API):
* "/user/login": Sent when the user clicks the login button. The request body contains authentication data, such as the username and password. An authentication token is received in response.
* "/user/new": Request to create a new user. It contains the username, email, and password in the request body. Both the username and email must be unique.
* "/videos": Request sent at the start of the "MainActivity" activity, whose response is a list of JSON objects with the following fields: video identifier, file name, and recording date and time.
* "/videos/delete&id=...": Request to remove the video specified by the query variable "id".
* "/videos/video_filename": Returns the recording, in the form of an h264 file, specified by the respective file name for playback.
* "/stream/start": Request sent when attempting to start a camera stream. If the response is positive, the stream is started.
* "/stream/stop": Request sent whenever the user stops viewing the stream.
* "/notifications/registerDevice": Request that sends the device's "firebase" token to the server after specifying the server data or after a new token is assigned.

# Raspberry Pi

The Raspberry Pi plays a key role in our project as it acts as the brain of the system, providing processing power and connectivity to other parts of the project. The RPI can run a full operating system and offers a wide range of input and output ports, such as GPIO (General Purpose Input/Output), USB, Ethernet, making it suitable for controlling external devices, processing data, and running applications in general.

In this project, we use Python as the communication interface between the Raspberry Pi, the camera, and the Arduino. Python can be used to control the camera connected to the Raspberry Pi and capture images or videos. Additionally, Python can also be used to send and receive data from the Arduino, allowing for the integration of project components.

We also use Node.js to develop a REST API that acts as an intermediary between the Android device and the Arduino connected to the Raspberry Pi. This API allows Android to send commands and receive data from the Arduino through the Raspberry Pi, facilitating communication and system control.

MongoDB is a NoSQL database that offers flexibility and scalability, making it suitable for storing unstructured or semi-structured data, and it is a popular choice for web and IoT applications. We used MongoDB as the database to store and manage the data collected by the system. The use of MongoDB allows for easy integration with Raspberry Pi, providing an efficient and cost-effective storage solution.

## Server Architecture

The code implemented in Node.js aimed to provide a simple way to make all the information available and manage it, as well as enable communication between different components. This server is structured into 3 distinct components:

* Controllers: Contains all the user authentication logic and handling of recordings or streams.
* Routes: Exposes all the aforementioned routes so that the Android application can access/manage recordings and/or streams. It implements the device notification logic and communication with Arduino.
* app.js: Base code that initializes all the necessary objects, such as the database and state objects. It exposes the service to be able to receive HTTP requests.

When the server is executed, several essential objects are initialized to manage the entire system. First, two essential objects are created: initStreamHandlerObj and initRecHandlerObj. These are used to maintain the state of the stream and the recording, respectively. In the first object, the following information is stored:

* streamOn: Indicates whether the stream is being executed or not.
* stream: Holds the return of the spawn() function and is used to kill the process when no user is viewing the stream.
* nviewers: Counter identifying the current number of people viewing the stream.

In the case of the recording object, it holds the following variables:

* RecON: Indicates whether the recording is already in progress.
* Rec: Holds the return of the spawn() function and allows killing the recording process when necessary.
* intervalId: Stores the return of the setInterval() function, which periodically checks the elapsed recording time. This variable is renewed whenever the Arduino sensor detects movement, allowing us to meet the requirement of automatically ending the recording after 5 minutes without motion being detected.
* startTime: Stores the recording initialization date or the last motion sensor detection, allowing us to manage the elapsed recording time.

Together with the database initialization, these objects will be passed to their respective modules that handle them. After this process, the server is exposed along with the routers that will receive the requests. These routers are part of the Express library logic, which allows building servers in Node.js by configuring the routing of HTTP requests and their manipulation. For this project, these routers segregate the requests received by the server according to the URL paths provided by the REST API.

Regarding authentication, once a user registers and logs in with the correct credentials, a JWT token is generated and sent, which must be included in the headers of each subsequent request to be validated. All created users are stored in a MongoDB collection called "users," containing the username, email, and a password hash. In addition to this collection, two more collections are created to store relevant information about the recordings kept in memory and to register devices using the application, allowing them to be notified.

Another important component of the server is the use of Python scripts, which not only interact with the camera but also with Arduino. Whenever necessary, these files are executed using the spawn() method, launching a new process that will run in parallel and allowing information to be received through stdout streams if relevant. The following scripts can be found:

* receivearduino.py: Allows receiving information from Arduino if the motion sensor or doorbell are active.
* record.py: Executes the stop-motion recording.
* sendarduino.py: Sends information to turn on/off the LED depending on whether the recording has started or ended.
* stream.py: Initializes the stream by opening a socket for viewing (discontinued).
* streamOff.py: Terminates the running stream daemon.
* streamOn.py: Initializes the stream daemon.

Finally, to notify the user of events such as a pressed doorbell or motion detection, Firebase is used. For this, the Android application only needs to register with the Node.js server, which will later send information to the cloud where Firebase is implemented. From that point on, Firebase will be responsible for communicating with the Android application whenever a notification is sent. Thus, all notification management is handled by the Firebase server.

## Server Execution Flow

Initially, the command "node app.js" is executed within the server folder, which will initialize all the previously mentioned objects. Next, an Android client can log in and obtain its access token. After logging in, the Android application sends two requests to register with Firebase so that it can be notified of events and then retrieve all available recordings from storage. It is important to note that at this point, the server has already established communication with Arduino and is continuously "listening" for events in order to initialize the recording. Therefore, the central server will continuously wait to receive requests from the Android client to view recordings or the live stream, as well as receive information from Arduino to notify the Android client and start/stop the recording.

Once the doorbell is pressed or motion is detected by the sensor, Arduino will signal the Raspberry Pi, which will then notify the Android application, initialize the recording if the stream is not being viewed, and finally notify Arduino to turn on the LED. This recording will last at least 5 minutes if the sensor does not detect motion again. Otherwise, the recording timer will be reset whenever the sensor is active. If a recording is already in progress and an Android client wants to start the stream, the recording will be stopped so that the stream can be initialized. To make this possible, both the stream module and the recording module will hold a reference to the initStreamHandlerObj and initRecHandlerObj objects provided during server initialization. In addition, two handling modules (handler_rec, handler_stream) are used to manage the execution logic of the stream and recordings, updating their "state" in real-time so that the server can prioritize the execution of the live stream.

We decided to prioritize streaming over recording due to hardware limitations. This decision was made considering the limited processing and storage capacity of the Raspberry Pi. Thus, to optimize the system's performance and ensure smoother operation, our group decided to prioritize streaming. Real-time streaming allows users to view and access information live, without the need for extensive local storage. This reduces the load on the Raspberry Pi's hardware and ensures a faster and more fluid system response.

# Arduino

To be able to edit and upload code to the Arduino, a platform (Platform.io) was chosen, which allows using the functions of Arduino libraries that have become standard in the development of microcontroller-based systems. This platform was used in conjunction with an IDE, which in our case is Visual Studio Code. This facilitated the development, allowing us to take advantage of all the benefits that an IDE provides.
Initially, the entire system was set up on an online platform, Tinkercad, to mitigate any electronic errors that could be caused by us. Subsequently, the system was physically assembled as shown in the image below.
Next, it was necessary to write the code for all our hardware to work accordingly, which consists of four main parts.

![image9](https://github.com/Francisco261199/SE-2023/assets/71708647/a91b5065-d11d-4b75-8f06-71774ef819ea)

## Variable declaration

This is where we define the pins, in this case, they are all digital, to be used. It is also where the necessary constants to be used with the rest of the code are located.

## Helper functions

In our context, it includes 3 functions. The requestEvent and receiveEvent functions are used for bidirectional communication with the RPI, and the playMelody function is where the loop that plays our doorbell ringtone is located (the musical notes are defined in the song.h file).

### Inter-Integrated Circuit (I2C) Protocol

It is a synchronous serial communication protocol that is widely used in the world of electronics and was used in this system for bidirectional communication between the RPI and Arduino. Only 2 pins are needed (plus 1 for ground) for the protocol to work. One wire for data (SDA) is used for information transmission, and one for the clock (SCL) to synchronize the transfer of this data. In the I2C protocol, each device requires a unique address, and in this case, 0x42 was used so that the RPI can distinguish all connections, in case there is more than one, as the connection on the Raspberry side is the same.
We preferred to use this communication mode because it has some advantages over USB communication. Although not so important to us, I2C supports multiple devices. This protocol has low power consumption and offers simplicity in communication, mainly in terms of ease of use.

## Setup and loop functions

These are the basic functions for an Arduino code to work. In the setup function, we initialize the button, buzzer, and distance sensor pins. It is also where the communication with the RPI is initialized, and initially, the necessary sensors are turned off to prevent errors in the system.
Inside the loop function is where all the functional code of the system is located. The functionalities that can be found here are as follows: while the button is pressed, the buzzer plays the music from the playMelody function (it would also be possible to play a tone with a certain frequency), the distance sensor measures the distance in centimeters, and if it is less than 50 during a half-second delay, it notifies the RPI that there is movement in front of the doorbell.

# Changes to the initial planning/specification

## Software Architecture

Certain parts of the Software diagram had to be modified during the project development:
* The communication between Arduino and Raspberry Pi became bi-directional.
* The Raspberry Pi became responsible for controlling the motion sensor activity.
* The camera stream output is now directly transmitted to the application.
* Additional HTTP requests were added that were not mentioned in the original design.
* Functionalities related to Firebase were added.

## State Diagrams

The operations processing system diagram had to be modified to support prioritizing the stream over recordings. A transition from the "Idle" state to the "Streaming" state was added so that the stream can be initialized without starting a recording, and vice versa.

# Resulting System

![20230530_113446](https://github.com/Francisco261199/SE-2023/assets/71708647/ff6e53a9-899d-402a-9e37-a2f012654e26)