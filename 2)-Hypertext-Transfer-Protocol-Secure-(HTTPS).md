**HTTPS**
We explored how HTTP requests are sent and handled. However, a major limitation of HTTP is that it transmits all data in plaintext, making it vulnerable to interception. Attackers can exploit this weakness by performing a Man-in-the-Middle (MiTM) attack to read the exchanged information.

To address this security risk, HTTPS (HTTP Secure) was introduced. Unlike HTTP, HTTPS encrypts all communication between the client and server. Even if a third party intercepts the data, they cannot decipher its contents. Due to this enhanced security, HTTPS has become the standard for modern websites, while HTTP is gradually being phased out. Soon, most web browsers will block access to unsecured HTTP sites entirely.

When analyzing an HTTP request, the risks of unencrypted communication between a web browser and a web application become evident. For instance, consider the following HTTP login request, where credentials are transmitted in plaintext:
## Wireshark Traffic Analysis Examples

### 1. Unencrypted HTTP Login Request (Dangerous)
```plaintext
No.     Time        Source           Destination      Protocol Length Info
1      0.000000    192.168.1.100    93.184.216.34    TCP      66     54321 → 80 [SYN] Seq=0
2      0.028763    93.184.216.34    192.168.1.100    TCP      66     80 → 54321 [SYN, ACK] Seq=0 Ack=1
3      0.028845    192.168.1.100    93.184.216.34    TCP      54     54321 → 80 [ACK] Seq=1 Ack=1
4      0.030112    192.168.1.100    93.184.216.34    HTTP     157    POST /login HTTP/1.1

Frame 4 (157 bytes):
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 29

username=admin&password=Passw0rd123  # CLEARTEXT CREDENTIALS!

**Security Risk:** The login credentials are transmitted in plaintext, making them fully visible to anyone monitoring the network. On a public Wi-Fi hotspot (like a café or airport), an attacker could easily intercept this data and steal the credentials for unauthorized access.

In contrast, when someone intercepts and analyzes traffic from an HTTPS request, they would see something like the following: 
**Key Packets**
No.     Time        Source           Destination      Protocol Length Info
1      0.000000    192.168.1.100    93.184.216.34    TCP        66     54322 → 443 [SYN] Seq=0
2      0.025891    93.184.216.34    192.168.1.100    TCP        66     443 → 54322 [SYN, ACK] Seq=0 Ack=1
3      0.025972    192.168.1.100    93.184.216.34    TCP        54     54322 → 443 [ACK] Seq=1 Ack=1
4      0.027331    192.168.1.100    93.184.216.34    TLSv1.3    151    Client Hello
5      0.052104    93.184.216.34    192.168.1.100    TLSv1.3    1357   Server Hello, Certificate
6      0.052183    192.168.1.100    93.184.216.34    TLSv1.3    70     [ACK]
7      0.053447    192.168.1.100    93.184.216.34    TLSv1.3    163    Application Data (Encrypted)
8      0.078220    93.184.216.34    192.168.1.100    TLSv1.3    109    Application Data (Encrypted)

Frame 7 (Encrypted Payload):
17 03 03 00 2A 4A D2 8F 1B 7C 3E 91 A2 5F ... [TLS 1.3 encrypted data]

**Key Differences**
Feature	     HTTP	                HTTPS
Port	      80	                443
Data	    Plaintext (readable)	Encrypted (TLS 1.3)
Security    Vulnerable to sniffing	Protected from eavesdropping

**Encrypted Data Transmission in HTTPS**

The data is transmitted as a continuous encrypted stream, making it virtually impossible for attackers to extract credentials or sensitive information—even if they intercept the traffic.
Identifying Secure Websites

**Look for these indicators in your browser:**

    https:// prefix in the URL (e.g., https://www.google.com/)

    Lock icon in the address bar: 🔒 https://www.example.com
**Why This Matters**

    The lock icon confirms the website uses TLS/SSL encryption.

    Without it, data is sent in plaintext (visible to attackers).

    Modern browsers warn users when visiting non-HTTPS sites.
Secure Site:   🔒 `https://github.com`  
Insecure Site: ⚠️ `http://example.com` (Warning: No encryption!)
So, if we visit a website that utilizes HTTPS, like Google, all traffic would be encrypted.

Important Security Note

While HTTPS encrypts the content of your requests, the visited domain may still be exposed through:

    Unencrypted DNS queries (if using plain DNS)

    SNI (Server Name Indication) in TLS handshakes

Recommended Protections

    Use Encrypted DNS

        Cloudflare (1.1.1.1/1.0.0.1) or Google (8.8.8.8/8.8.4.4) with DNS-over-HTTPS (DoH)

        Example: https://1.1.1.1/dns-query

    VPN for Full Traffic Obfuscation

        Encrypts DNS + hides your IP + masks SNI

    Browser Support

        Enable "Secure DNS" in Chrome/Firefox/Safari settings
**Why This Matters**

🔍 Without these measures:

    ISPs/adversaries can log visited domains

    Public Wi-Fi operators may track your activity

🔒 With encryption: [User] → [Encrypted DNS/VPN] → [Website]  
                             (No visible domains)

**HTTPS Encryption: High-Level Overview**

HTTPS secures communications through TLS encryption and certificate verification. Here’s the simplified flow:

sequenceDiagram
    participant Client as Web Browser
    participant Server as Website (HTTPS)

    Note over Client,Server: 1. TCP Handshake
    Client->>Server: SYN
    Server->>Client: SYN-ACK
    Client->>Server: ACK

    Note over Client,Server: 2. TLS Handshake
    Client->>Server: Client Hello (TLS version, cipher suites)
    Server->>Client: Server Hello (chosen cipher) + Certificate
    Client->>Server: Pre-master secret (encrypted with server's public key)
    Server->>Client: Finished (verification)

    Note over Client,Server: 3. Encrypted Session
    Client->>Server: HTTP Request (Encrypted as "Application Data")
    Server->>Client: HTTP Response (Encrypted as "Application Data")
Key Steps Explained

    TCP Connection

        Standard 3-way handshake (SYN → SYN-ACK → ACK).

    TLS Handshake

        Client Hello: Browser sends supported encryption methods.

        Server Hello: Picks cipher + sends SSL certificate.

        Key Exchange: Client encrypts a secret with the server’s public key.

        Verification: Both sides confirm encryption is active.

    Secure Data Transfer

        All HTTP traffic (headers, cookies, forms) is encrypted via AES( Advanced Encryption Standard ).
1. [Browser] → [Server] : TCP SYN
2. [Server] → [Browser] : TCP SYN-ACK  
3. [Browser] → [Server] : TCP ACK  
4. [Browser] → [Server] : TLS Client Hello  
5. [Server] → [Browser] : TLS Server Hello + Certificate  
6. [Browser] → [Server] : Encrypted Pre-master Secret  
7. Both sides derive session keys  
8. All further data encrypted (🔒 POST/login, 🔒 cookies, etc.)

HTTP to HTTPS Redirection Process

    Initial HTTP Request (Insecure)

        When entering http://example.com (port 80):

            Browser sends unencrypted request

            Server responds with 301 Moved Permanently redirect to https://example.com

    Secure Connection Establishment

        Browser connects to HTTPS port 443 and initiates TLS handshake:

            Client Hello: Browser sends supported TLS versions/ciphers

            Server Hello:

                Server selects strongest compatible cipher

                Sends SSL certificate

            Key Exchange:

                Client verifies certificate (checks CA, expiration, domain match)

                Symmetric session keys are established

    Encrypted Communication

        After successful handshake:

            All HTTP traffic (headers, cookies, forms) is encrypted

            Data appears as random bytes if intercepted
                         [Visual Flow]:
            HTTP Request → 301 Redirect → TLS Handshake → 🔒 Encrypted Session




