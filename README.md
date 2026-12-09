# EX01 Developing a Simple Webserver

# Date:09-12-2026
# AIM:
To develop a simple webserver to serve html pages and display the configuration details of laptop.

# DESIGN STEPS:
## Step 1:
HTML content creation.

## Step 2:
Design of webserver workflow.

## Step 3:
Implementation using Python code.

## Step 4:
Serving the HTML pages.

## Step 5:
Testing the webserver.

# PROGRAM:
    from http.server import HTTPServer,BaseHTTPRequestHandler
    content='''
    <!doctype html>
    <html>
    <head>
    <title> My LAPTOP </title>
    </head>
    <body>
    <h1><font color="green"><center>MY LAPTOP CONFIGURATION </center></font></h1>
    <table border="4" cell pading="40" align="center">
    <tr>
       <th>processor</th>
       <th>Intel(R) core(TM) ULTRA5 125H</th>
    </tr>
    <tr>
        <th>Installed RAM</th>
        <th>16.0 GB (usable 15.6)</th>
     </tr>
     <tr>
        <th>Version</th>
        <th>22H2</th>
     </tr>
     <tr>
        <th>System Type </th>
        <th>64-bit operating system,x64-based processor</th>
     </tr>
     <tr>
        <th>Edition </th>
        <th>Windows 11 Home single language</th>
     </tr>
     <tr>
        <th>pen & touch</th>
        <th>No pen or touch input is available for this display</th>
     </tr>
    </table>
    </body>
    </html>
    
    class MyServer(BaseHTTPRequestHandler):
    def do_GET(self):
        print("Get request received...")
        self.send_response(200) 
        self.send_header("content-type", "text/html")       
        self.end_headers()
        self.wfile.write(content.encode())
    
    print("This is my webserver") 
    server_address =('',8000)
    httpd = HTTPServer(server_address,MyServer)
    httpd.serve_forever()

# OUTPUT:
<img width="1047" height="607" alt="Screenshot 2026-12-09 115410" src="https://github.com/user-attachments/assets/dc7a35c5-bfb9-4311-974f-f3b6240c4f35" />

<img width="1023" height="255" alt="Screenshot 2026-12-09 115232" src="https://github.com/user-attachments/assets/15460273-42fe-4da1-a0ab-4c5a992ca5a8" />

# RESULT:
The program for implementing simple webserver is executed successfully.
