HTTP communication primarily involves two key components: an HTTP request and an HTTP response. The client (such as a browser or cURL) sends an HTTP request to the server (like a web server), which then processes it. The request includes essential details needed from the server, such as the requested resource (URL, path, parameters), submitted data, specified headers, and various other options that we will explore further in this module.

After the server receives and processes the request, it sends back an HTTP response. This response contains a status code and may also include the requested resource data—provided the client has the necessary access permissions.

**HTTP Request**
Let’s analyze a basic HTTP request example:

GET /api/users?id=123 HTTP/1.1

Host: example.com

User-Agent: Mozilla/5.0

Accept: application/json

Authorization: Bearer abc123xyz

Labeled Breakdown

   *  GET: HTTP method (retrieves data).

   *  /api/users?id=123: Path and query parameter (id=123).

   *  HTTP/1.1: Protocol version.

    Headers:

       *  Host: Domain of the server.

       *  User-Agent: Client software (e.g., browser).

       *  Accept: Expected response format (JSON).

       *  Authorization: Credentials for access (Bearer token).

**HTTP Request Structure**
[Method] [Path] [Version]
   * Method: HTTP verb (GET, POST, etc.)
     Example: GET

   * Path: Resource location (may include query string)
     Example: /users/login.html?username=test

   * Version: Protocol version
     Example: HTTP/1.1
**Headers Section**
HeaderName: HeaderValue
Common headers:

    Host: example.com

    User-Agent: Mozilla/5.0

    Content-Type: application/json

    Authorization: Bearer abc123

Headers end with a blank line.

**Body Section (Optional)**

Only present in some requests (like POST/PUT):

POST /api/data HTTP/1.1
Content-Type: application/json
Content-Length: 23

{"key": "value"}

Example: 
GET /search?q=markdown HTTP/1.1
Host: github.com
User-Agent: Mozilla/5.0
Accept: text/html
Accept-Language: en-US
Connection: keep-alive

HTTP Response

Once the server processes our request, it sends its response. The following is an example HTTP response:
[Version] [Status Code] [Status Text]
HTTP/1.1 200 OK

Common Status Codes
Code  Text                 Description
200   OK                  Successful request
201   Created             Resource created
400   Bad Request         Invalid client request
401   Unauthorized        Authentication required
404   Not Found           Resource not found
500   Server Error        Server-side failure

**Headers Section:**
Content-Type: application/json
Server: nginx/1.18.0
Date: Mon, 08 Apr 2024 10:00:00 GMT
Content-Length: 42
Cache-Control: max-age=3600

**Response Body:**
{
  "id": 123,
  "name": "Example Response",
  "status": "success"
}

**Example:**
HTTP/1.1 200 OK
Content-Type: application/json
Server: Apache/2.4.41
Date: Mon, 08 Apr 2024 10:00:00 GMT
Content-Length: 56
Connection: keep-alive
Cache-Control: max-age=3600

{
  "user": {
    "id": 456,
    "name": "John Doe",
    "email": "john@example.com"
  }
}





