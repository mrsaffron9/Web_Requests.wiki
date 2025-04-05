Welcome to the Web_Requests!

**Hyper Text Transfer Protocol** **(HTTP)**

Today, most applications we use—whether web or mobile—rely heavily on internet connectivity. These applications communicate primarily through web requests, most of which use the HTTP protocol.

HTTP (Hypertext Transfer Protocol) is an application-layer protocol designed for accessing resources on the World Wide Web. The term "hypertext" refers to text that includes clickable links to other resources, making it easy for users to navigate and interpret content.

**How HTTP Works**

HTTP is a way for your device (the client) to ask a server for something, like a webpage. The server then sends back what you requested.

By default, HTTP uses port 80, but servers can be set up to use a different port if needed.

When you visit a website (like www.google.com), you’re typing a URL (web address), which sends an HTTP request behind the scenes. This is how most internet browsing works!
**Key Points to know :**
Url : Uniform Resource Locator
FQDN : Full Qualified Domain Name (www.google.com)
www: World Wide Web

**Accessing Resources with URLs**

In HTTP, every resource (like a webpage, image, or API) is accessed using a URL (Uniform Resource Locator). A URL does more than just point to a website—it provides detailed instructions on how to locate and retrieve the resource.

**URL Structure Breakdown**

A typical URL consists of the following parts:
https://www.example.com:443/path/to/resource?query=value#section
    Scheme (Protocol) – https:// -> Defines the protocol (HTTP, HTTPS, FTP, etc.).

    Domain (Hostname) – www.example.com -> The website’s address.

    Port – :443 (optional) -> Specifies the communication port (HTTPS defaults to 443, HTTP to 80).

    Path – /path/to/resource -> The location of the specific resource on the server.

    Query Parameters – ?query=value (optional) -> Additional data sent to the server (e.g., search terms, filters).

    Fragment – #section (optional) -> Refers to a specific section within the resource (like an anchor link).

Example URL Explained

    Full URL: https://www.google.com/search?q=http+protocol&lang=en

        Scheme: https://

        Domain: www.google.com

        Path: /search

        Query: ?q=http+protocol&lang=en (search term "http protocol" in English)

This structure ensures precise access to web resources.

**HTTP Flow Diagram (Text Representation)**

+--------+     +---------+     +-----+     +--------+     +-------+
|  User  | --> | Browser | --> | DNS | --> | Server | --> |  DB   |
+--------+     +---------+     +-----+     +--------+     +-------+
    |               |              |             |             |
    | URL Entered   | DNS Query    | IP Returned | GET /       | SQL Query
    |               |              |             |             |
    |               |  TLS Handshake (HTTPS)     | 200 OK      |
    |               | <------------------------- |             |
    | Page Rendered | <------------------------- |             |
    | <-------------|                            |             |
1. User Initiates Request

    Action: User types https://example.com in the browser.

    Behind the Scenes: Browser parses the URL to extract protocol (https), domain (example.com), and path (/).

2. DNS Lookup

    Browser checks cache → If not found, queries DNS servers to resolve example.com to an IP (e.g., 93.184.216.34).

3. TCP/TLS Handshake (HTTPS Only)

    TCP 3-Way Handshake:

        SYN → SYN-ACK → ACK (establishes connection).

    TLS Handshake:

        Negotiates encryption (SSL/TLS) for secure HTTPS.

4. HTTP Request Sent

    Method: GET / (or POST for forms).

    Headers: Includes Host, User-Agent, Cookies, Accept-Language.

5. Server Processing

    Static Content: Serves files directly (e.g., HTML).

    Dynamic Content: Queries databases/APIs (e.g., SELECT * FROM posts).

6. HTTP Response

    Status Code: 200 OK (success) or 404 Not Found.

    Headers: Content-Type (e.g., text/html), Cache-Control.

    Body: HTML/CSS/JS or JSON (for APIs).

7. Browser Rendering

    Parses HTML → Fetches linked resources (CSS/JS/images) → Executes JavaScript → Displays page.

               User → Browser → DNS → Server → CDN/DB → Server → Browser → User

**cURL**
In this module, we'll explore how to send web requests using two essential tools for web penetration testing: a web browser (such as Chrome or Firefox) and the cURL command-line utility.

cURL (client URL) is a powerful command-line tool and library that supports HTTP along with numerous other protocols. Its scriptability and automation capabilities make it particularly valuable for penetration testers, as it allows for sending customized web requests directly from the terminal - a critical capability for many web security assessments.

To send a basic HTTP request using cURL, simply pass the target URL as a command-line argument. The fundamental syntax is:
curl [URL]
for example: curl https://example.com

**Visual Representation of cURL Request Flow:**
  +--------+     +----------+     +------------+     +-------------+
  |        |     |          |     |            |     |             |
  |  User  | --> | Terminal | --> |   cURL     | --> | Web Server  |
  |        |     |          |     |   (CLI)    |     |             |
  +--------+     +----------+     +------------+     +-------------+
       ^                                               |
       |                                               |
       +-----------------------------------------------+
                   HTTP Response Data

Unlike web browsers, cURL doesn’t render HTML, JavaScript, or CSS—it simply displays the raw response. For penetration testers, this is actually an advantage, as it provides direct access to the HTTP request/response data without visual clutter, making analysis faster and more efficient.

**Downloading Files with cURL**

cURL allows you to save remote files directly to your local machine. You have two options for controlling the output filename:

    Preserve the Remote Filename
    Use the -O flag (uppercase "O") to save the file with its original name:
curl -O https://example.com/file.zip → Downloads as file.zip in your current directory.
**Specify a Custom Filename**
Use the -o flag (lowercase "o") followed by your desired name:
curl -o custom_name.zip https://example.com/file.zip → Saves as custom_name.zip instead.


