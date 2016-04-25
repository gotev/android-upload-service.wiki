To test Android Upload Service, you have the following choices:
* Use your own server (which handles one or more of the supported upload types)
* Use one of the server implementations provided in the examples (read below)
* Use the excellent http://www.posttestserver.com/ (bear in mind that the data you post there is public!) for HTTP Multipart requests

> <i><b>My advice:</b></i><br>
> When dealing with network app debugging, [Wireshark](https://www.wireshark.org/) is your best friend to find where the real problem is. If you are not familiar with it, I suggest you to learn it, as it will have a positive impact your career as a network programmer. [Top 10 reasons to learn Wireshark](http://searchnetworking.techtarget.com/feature/Top-10-reasons-to-learn-Wireshark-the-open-source-network-analyzer).

In the [<b>examples</b>](https://github.com/gotev/android-upload-service/tree/master/examples) folder you will find:

* A simple Android application that uses this library. It's a proof of concept. You can do much more with the library to best suit your specific scenario. Check [JavaDocs](http://gotev.github.io/android-upload-service/javadoc/) to discover all the features. 

* Demo servers which handle uploads:
  * <b>node.js (HTTP Multipart and Binary)</b>. This is the server implementation used in development, as it's the most easy to get up and running in a matter of minutes, it's flexible and it's possible to make rapid changes when needed. You need to have node.js and npm installed. [Refer to this guide](https://nodejs.org/en/download/package-manager/). To run the server, open a terminal, check out the project sources, navigate to ```examples/server-nodejs``` folder and launch the server:

    ```
    git clone https://github.com/gotev/android-upload-service.git
    cd android-upload-service/examples/server-nodejs/
    npm install
    npm start
    ```
    Follow the instructions and the output that you will get in the console. Next times you need to start the demo server, just navigate to its folder from the terminal and execute: `npm start`
  * <b>PHP (HTTP Multipart only)</b>. You need a running web server (e.g. Apache + PHP) in which to put the script. To get up and running in minutes you can use a solution like [XAMPP (supports Windows, OS X and Linux)](https://www.apachefriends.org/download.html).