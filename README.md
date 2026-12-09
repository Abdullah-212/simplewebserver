# EX01 Developing a Simple Webserver
## Date:24-10-2026

## AIM:
To develop a simple webserver to serve html pages and display the Windows Specifications of your Laptop.

## DESIGN STEPS:
### Step 1: 
HTML content creation.

### Step 2:
Design of webserver workflow.

### Step 3:
Implementation using Python code.

### Step 4:
Import the necessary modules.

### Step 5:
Define a custom request handler.

### Step 6:
Start an HTTP server on a specific port.

### Step 7:
Run the Python script to serve web pages.

### Step 8:
Serve the HTML pages.

### Step 9:
Start the server script and check for errors.

### Step 10:
Open a browser and navigate to http://127.0.0.1:8000 (or the assigned port).

## PROGRAM:
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Network Protocols List</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 40px;
            background-color: #f4f4f9;
            color: #333;
        }
        h2 {
            color: #2c3e50;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
            box-shadow: 0 2px 3px rgba(0,0,0,0.1);
            background-color: #fff;
        }
        th, td {
            padding: 12px 15px;
            text-align: left;
            border-bottom: 1px solid #ddd;
        }
        th {
            background-color: #2c3e50;
            color: white;
            font-weight: bold;
        }
        tr:hover {
            background-color: #f5f5f5;
        }
        .port {
            font-family: 'Courier New', Courier, monospace;
            background-color: #eef2f5;
            padding: 2px 6px;
            border-radius: 4px;
            font-weight: bold;
        }
    </style>
</head>
<body>

    <h2>Common Network Protocols</h2>
    <p>A structured list of standard internet and network protocols, their default ports, and core functions.</p>

    <table>
        <thead>
            <tr>
                <th>Protocol Name</th>
                <th>Acronym</th>
                <th>Default Port</th>
                <th>Layer (OSI)</th>
                <th>Description</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>Hypertext Transfer Protocol</td>
                <td>HTTP</td>
                <td><span class="port">80</span></td>
                <td>Application</td>
                <td>Used for transmitting web pages over the internet.</td>
            </tr>
            <tr>
                <td>Hypertext Transfer Protocol Secure</td>
                <td>HTTPS</td>
                <td><span class="port">443</span></td>
                <td>Application</td>
                <td>Secured version of HTTP using SSL/TLS encryption.</td>
            </tr>
            <tr>
                <td>File Transfer Protocol</td>
                <td>FTP</td>
                <td><span class="port">20, 21</span></td>
                <td>Application</td>
                <td>Used for transferring files between a client and a server.</td>
            </tr>
            <tr>
                <td>Secure Shell</td>
                <td>SSH</td>
                <td><span class="port">22</span></td>
                <td>Application</td>
                <td>Provides a secure, encrypted channel for remote login and command execution.</td>
            </tr>
            <tr>
                <td>Domain Name System</td>
                <td>DNS</td>
                <td><span class="port">53</span></td>
                <td>Application</td>
                <td>Translates human-readable domain names (e.g., google.com) to IP addresses.</td>
            </tr>
            <tr>
                <td>Simple Mail Transfer Protocol</td>
                <td>SMTP</td>
                <td><span class="port">25, 587</span></td>
                <td>Application</td>
                <td>Used for sending email messages between servers.</td>
            </tr>
            <tr>
                <td>Dynamic Host Configuration Protocol</td>
                <td>DHCP</td>
                <td><span class="port">67, 68</span></td>
                <td>Application</td>
                <td>Automatically assigns IP addresses to devices on a network.</td>
            </tr>
            <tr>
                <td>Transmission Control Protocol</td>
                <td>TCP</td>
                <td><span class="port">N/A</span></td>
                <td>Transport</td>
                <td>Connection-oriented protocol that ensures reliable data delivery.</td>
            </tr>
            <tr>
                <td>User Datagram Protocol</td>
                <td>UDP</td>
                <td><span class="port">N/A</span></td>
                <td>Transport</td>
                <td>Connectionless, lightweight protocol used for fast, real-time data streaming.</td>
            </tr>
        </tbody>
    </table>

</body>
</html>
```
## OUTPUT:

<img width="1920" height="1080" alt="Screenshot (14)" src="https://github.com/user-attachments/assets/d0057586-cb09-4f0b-9447-edeece0dc44c" />

## RESULT:
The program for implementing simple webserver is executed successfully.
