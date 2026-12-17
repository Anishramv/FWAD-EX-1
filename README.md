
# EX01 Developing a Simple Webserver
## Date:14/11/2026
## REG NO:26002440

## AIM:
To develop a simple webserver to serve html pages and display the list of protocols in TCP/IP Protocol Suite.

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

## PROGRAM:~~~
from http.server import HTTPServer, BaseHTTPRequestHandler
content = """

<!DOCTYPE html>
<html>
<head>
    <title>Network Protocols</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(to right, #dbeafe, #fce7f3);
            text-align: center;
            padding: 30px;
        }

        h2 {
            color: #6d28d9;
            font-size: 30px;
        }

        table {
            width: 90%;
            margin: auto;
            border-collapse: collapse;
            background-color: white;
            box-shadow: 0 5px 15px #999;
        }

        th {
            background-color: #7c3aed;
            color: white;
            padding: 15px;
        }
        
        td {
            padding: 12px;
            border: 1px solid #ddd;
        }

        tr:nth-child(even) {
            background-color: #ede9fe;
        }

        tr:nth-child(odd) {
            background-color: #fdf2f8;
        }

        tr:hover {
            background-color: #bae6fd;
        }
    </style>
</head>

<body>

    <h2>🌐 List of Network Protocols</h2>

    <table>
        <tr>
            <th>S.No</th>
            <th>Protocol</th>
            <th>Full Form</th>
            <th>Purpose</th>
        </tr>

        <tr>
            <td>1</td>
            <td>HTTP</td>
            <td>Hypertext Transfer Protocol</td>
            <td>Transfers web pages</td>
        </tr>

        <tr>
                   <td>2</td>
            <td>HTTPS</td>
            <td>Hypertext Transfer Protocol Secure</td>
            <td>Secure web communication</td>
        </tr>

        <tr>
            <td>3</td>
            <td>FTP</td>
            <td>File Transfer Protocol</td>
            <td>Transfers files</td>
        </tr>

        <tr>
            <td>4</td>
            <td>TCP</td>
            <td>Transmission Control Protocol</td>
            <td>Reliable data transmission</td>
        </tr>

        <tr>
            <td>5</td>
            <td>IP</td>
            <td>Internet Protocol</td>
            <td>Routes data packets</td>
        </tr>

        <tr>
            <td>6</td>
            <td>DNS</td>
            <td>Domain Name System</td>
            <td>Finds IP addresses</td>
        </tr>
        
        <tr>
            <td>7</td>
            <td>SMTP</td>
            <td>Simple Mail Transfer Protocol</td>
            <td>Sends emails</td>
        </tr>

        <tr>
            <td>8</td>
            <td>SSH</td>
            <td>Secure Shell</td>
            <td>Secure remote access</td>
        </tr>
    </table>

</body>
</html> 

"""
class myhandler(BaseHTTPRequestHandler):
    def do_GET(self):
        print("request received")
        self.send_response(200)
        self.send_header('content-type', 'text/html; charset=utf-8')
        self.end_headers()
        self.wfile.write(content.encode())
server_address = ('',880)
httpd = HTTPServer(server_address,myhandler)
print("my webserver is running...")
httpd.serve_forever()
## ~~~
## OUTPUT:
<img width="1247" height="602" alt="Screenshot 2026-12-17 215907" src="https://github.com/user-attachments/assets/7399791d-5aa1-42d9-bc2f-64f01b6b1663" />


## RESULT:
The program for implementing simple webserver is executed successfully.
