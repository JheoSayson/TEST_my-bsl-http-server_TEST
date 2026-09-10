Jheo L. Sayson ITE 183 *Building an HTTP server using Socket*
BSL HTTP Server using Socket

A simple HTTP web server built using the Bonezegei Scripting Language (BSL) and the BSL Socket Library. The server listens on localhost:8080 and demonstrates basic HTTP routing by serving a Home page, an About page, and a custom 404 Not Found page.

# Project Description

This project was developed as part of the BSL Laboratory Activity: Building an HTTP Server using Socket. It demonstrates how low-level socket programming can be used to create a functional web server capable of handling HTTP requests and returning HTML responses.

Features
Home route (/)
About route (/about)
Custom 404 page for unknown routes
Runs on Port 8080
Uses the BSL Socket Library

# Installation & Setup
1. Install the BSL Interpreter

Install the Bonezegei Scripting Language interpreter by following the instructions provided in the VS Code Bonezegei extension.

2. Install the Socket Library

Open your terminal and run:

 - bzg install socket

3. Clone the Repository
 - git clone https://github.com/YOUR-USERNAME/my-bsl-http-server.git
 - cd my-bsl-http-server

4. Run the Server
 - bonezegei src//http.bzg

If successful, the terminal will display:

Server running on http://localhost:8080/

# Usage Instructions

Open your web browser and visit the following endpoints:

Route	Description
/	Displays the Home page
/about	Displays the About page
/anything	Displays the custom 404 page

Example:

http://localhost:8080/
http://localhost:8080/about
http://localhost:8080/anything

### Repository Structure
my-bsl-http-server/
├── .gitattributes
├── LICENSE
├── README.md
├── src/
│   └── http.bzg
└── documentation/
    ├── home.png
    ├── about.png
    ├── 404.png
    └── terminal.png

Author

Jheo Sayson

BSL Laboratory Activity – Building an HTTP Server using Socket




