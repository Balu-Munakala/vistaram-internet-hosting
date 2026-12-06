
# 🌐 Zero to Internet — Host a Website for FREE (No Public IP Needed)

A companion repository for the **Vistaram** YouTube video:

> Host Your Website on the Internet Using Cloudflare Tunnel — No Public IP, No Port Forwarding.

This repository demonstrates a fundamental concept:

**Hosting and networking are independent of programming languages.**

The same product REST API is implemented using four different programming languages — Python, JavaScript, Go, and Java — along with a static HTML frontend.

Using Cloudflare Tunnel, we can expose these locally running applications to the internet without purchasing a public IP address, configuring port forwarding, or renting a cloud server.

---

## 📌 What You Will Learn

- Running applications on localhost
- Understanding IP addresses and ports
- Local hosting vs internet hosting
- NAT and Carrier-Grade NAT (CGNAT)
- How Cloudflare Tunnel works
- Exposing local REST APIs to the internet
- Hosting frontend and backend applications
- Cross-Origin Resource Sharing (CORS)
- Quick Tunnels vs Named Tunnels
- Limitations and security considerations

---

## 📁 Project Structure

```text
vistaram-internet-hosting/
│
├── python/
│   └── server.py
│
├── js/
│   ├── server.js
│   └── package.json
│
├── go/
│   └── main.go
│
├── java/
│   ├── pom.xml
│   └── ...                    # Spring Boot source files
│
├── html/
│   └── index.html
│
└── README.md
```

---

## 🛠️ Technology Stack

| Language | Framework / Library | Port |
|----------|---------------------|------|
| Python | Flask | 3000 |
| JavaScript | Node.js + Express | 3001 |
| Go | Standard Library (`net/http`) | 3002 |
| Java | Spring Boot | 3003 |
| HTML, CSS, JavaScript | Python HTTP Server | 5500 |
| Networking | Cloudflare Tunnel | Public HTTPS URL |

---

## 🔌 API Endpoints

All four backend implementations are designed around the same REST API contract.

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/products` | Retrieve all products |
| GET | `/products/:id` | Retrieve a product by ID |
| POST | `/products` | Create a new product |

### Example GET Response

`GET /products`

```json
{
  "status": "success",
  "count": 5,
  "serverTime": "2026-12-06T10:30:00Z",
  "data": [
    {
      "id": 1,
      "name": "Wireless Headphones",
      "brand": "SoundMax",
      "price": 1999,
      "currency": "INR",
      "rating": 4.6,
      "reviews": 1284,
      "inStock": true,
      "image": "https://picsum.photos/seed/headphones/400/400",
      "tags": [
        "audio",
        "bluetooth",
        "bestseller"
      ]
    }
  ]
}
```

The response above is illustrative. The data array is abbreviated.

The implementations aim to follow a common API structure. Actual timestamps, product data, default values and error responses may differ.

---

## ⚙️ Prerequisites

Install the tools required for the implementation you want to run.

| Tool | Recommended Version | Verification |
|------|---------------------|--------------|
| Git | Recent stable version | `git --version` |
| Python | 3.10+ | `python --version` |
| Node.js | 22+ | `node --version` |
| npm | Included with Node.js | `npm --version` |
| Go | 1.20+ | `go version` |
| Java | JDK 21 | `java -version` |
| Maven | 3.8+ | `mvn -version` |
| cloudflared | Latest stable version | `cloudflared --version` |

You do not need to install every programming language.

Choose any backend implementation and install its corresponding runtime.

Python is also required if you use the built-in HTTP server to serve the HTML frontend.

---

## 📥 Clone the Repository

```bash
git clone https://github.com/Balu-Munakala/vistaram-internet-hosting.git
```

```bash
cd vistaram-internet-hosting
```

Open separate terminals for the backend, frontend and Cloudflare Tunnel processes.

Run the following backend instructions from the repository root.

---

## 🐍 1. Python — Flask

**Port:** `3000`

### Install Dependencies

```bash
cd python
pip install flask
```

### Start the Server

```bash
python server.py
```

### Test the API

```bash
curl http://localhost:3000/products
```

```bash
curl http://localhost:3000/products/3
```

Open in your browser:

http://localhost:3000/products

---

## 🟨 2. JavaScript — Node.js + Express

**Port:** `3001`

### Install Dependencies

```bash
cd js
npm install
```

### Start the Server

```bash
node server.js
```

### Test the API

```bash
curl http://localhost:3001/products
```

```bash
curl http://localhost:3001/products/5
```

Open in your browser:

http://localhost:3001/products

---

## 🐹 3. Go — Standard Library

**Port:** `3002`

This implementation uses Go's built-in `net/http` package and does not require third-party dependencies.

### Start the Server

```bash
cd go
go run main.go
```

### Test the API

```bash
curl http://localhost:3002/products
```

```bash
curl http://localhost:3002/products/2
```

Open in your browser:

http://localhost:3002/products

### Optional: Build an Executable

```bash
go build -o server main.go
```

On Linux or macOS:

```bash
./server
```

On Windows:

```powershell
go build -o server.exe main.go
.\server.exe
```

---

## ☕ 4. Java — Spring Boot

**Port:** `3003`

### Install Dependencies and Build

```bash
cd java
mvn clean install
```

### Start the Server

```bash
mvn spring-boot:run "-Dspring-boot.run.arguments=--server.port=3003"
```

The Spring Boot Maven plugin must be configured in `pom.xml` for reliable use of the `spring-boot:run` goal.

### Test the API

```bash
curl http://localhost:3003/products
```

```bash
curl http://localhost:3003/products/1
```

Open in your browser:

http://localhost:3003/products

The first build may take longer because Maven needs to download the required dependencies.

---

## 🌐 5. HTML Frontend

**Port:** `5500`

The frontend is a static web application that retrieves product information from one of the backend implementations.

It does not require npm, a bundler or a frontend framework.

### Configure the Backend URL

Open:

```text
html/index.html
```

Locate the API base URL in the JavaScript code and configure it according to your running backend.

```javascript
const API_BASE = "http://localhost:3000";
```

Available backend URLs:

```javascript
// Python
const API_BASE = "http://localhost:3000";

// JavaScript
// const API_BASE = "http://localhost:3001";

// Go
// const API_BASE = "http://localhost:3002";

// Java
// const API_BASE = "http://localhost:3003";
```

Use only one active `API_BASE` declaration.

### Start the Frontend

From the repository root:

```bash
cd html
python -m http.server 5500 --bind 127.0.0.1
```

Open in your browser:

http://localhost:5500

> The backend must be running before the frontend can retrieve product data. Cross-origin requests also require appropriate CORS configuration.

---

## 🧪 Testing the REST API

### Retrieve All Products

```bash
curl http://localhost:3000/products
```

### Retrieve a Single Product

```bash
curl http://localhost:3000/products/1
```

### Create a Product

Linux, macOS or Git Bash:

```bash
curl -X POST http://localhost:3000/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Bluetooth Speaker",
    "brand": "BoomBox",
    "price": 1499,
    "tags": ["audio", "portable"]
  }'
```

Windows PowerShell:

```powershell
$body = @{
    name = "Bluetooth Speaker"
    brand = "BoomBox"
    price = 1499
    tags = @("audio", "portable")
} | ConvertTo-Json

Invoke-RestMethod `
    -Uri "http://localhost:3000/products" `
    -Method Post `
    -ContentType "application/json" `
    -Body $body
```

### Example POST Response

```json
{
  "status": "created",
  "data": {
    "id": 6,
    "name": "Bluetooth Speaker",
    "brand": "BoomBox",
    "price": 1499,
    "currency": "INR",
    "rating": 0,
    "reviews": 0,
    "inStock": true,
    "image": "https://picsum.photos/seed/BluetoothSpeaker/400/400",
    "tags": [
      "audio",
      "portable"
    ]
  }
}
```

The response is illustrative and may differ between implementations.

Refresh `/products` to view the newly created product.

Each backend maintains its own independent in-memory product collection.

---

## 🌍 Understanding Localhost

When an application runs on:

```text
http://localhost:3000
```

it is running on your local machine.

`localhost` commonly resolves to the loopback addresses:

```text
IPv4: 127.0.0.1
IPv6: ::1
```

A loopback address refers to the device itself.

If you send a localhost URL to another person, their browser attempts to connect to their own computer instead of yours.

### Local Network vs Internet

| Address | Purpose |
|---------|---------|
| `127.0.0.1` | Loopback address |
| `192.168.x.x` | Private network address range |
| `10.x.x.x` | Private network address range |
| `0.0.0.0` | Bind to all local IPv4 interfaces |
| Public IP | Globally routable IP address, subject to network and firewall configuration |

Binding an application to `0.0.0.0` does not automatically make it accessible over the internet.

---

## 🚧 Traditional Internet Hosting

Traditional IPv4 self-hosting may require:

- A publicly reachable IP address
- Router configuration
- Port forwarding
- Firewall configuration
- DNS configuration
- HTTPS certificates

### Traditional Architecture

```mermaid
flowchart TD
    A[Internet User]
    B[Public IP Address]
    C[Router / NAT]
    D[Port Forwarding]
    E[Local Application]

    A --> B
    B --> C
    C --> D
    D --> E
```

Many Internet Service Providers use Carrier-Grade NAT (CGNAT), allowing multiple customers to share public IPv4 addresses.

This can prevent traditional inbound port forwarding from working.

Cloudflare Tunnel provides an alternative approach.

---

## ☁️ What Is Cloudflare Tunnel?

Cloudflare Tunnel connects locally running services to Cloudflare's network using outbound connections.

Instead of exposing your computer directly to the internet, a lightweight connector called `cloudflared` establishes an encrypted connection to Cloudflare.

Cloudflare receives public requests and forwards them through the established tunnel to your local application.

### Cloudflare Tunnel Architecture

```mermaid
flowchart TD
    A[Internet User]
    B[Cloudflare Edge Network]

    subgraph LocalMachine[Your Local Machine]
        C[cloudflared Connector]
        D[Local Web Server]
        E[Application Data]

        C <-->|Local HTTP| D
        D <--> E
    end

    A <-->|HTTPS| B
    C <-->|Encrypted Tunnel| B
```

The tunnel connection is initiated by `cloudflared`, not by an incoming connection from the internet.

### Advantages

- No publicly reachable origin IP required
- No inbound port forwarding required
- Public HTTPS access
- Works behind NAT and CGNAT
- Independent of programming language
- No cloud server required for local demonstrations
- Quick Tunnels do not require a custom domain

---

## 📦 Installing cloudflared

### Windows

Using Windows Package Manager:

```powershell
winget install --id Cloudflare.cloudflared
```

### macOS

Using Homebrew:

```bash
brew install cloudflared
```

### Linux

Follow the official installation instructions for your Linux distribution:

https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/

### Verify Installation

```bash
cloudflared --version
```

If the command is not recognized after installation, restart your terminal and verify that `cloudflared` is available in your system PATH.

---

## 🚀 Expose Your Local Application to the Internet

Cloudflare Quick Tunnels provide a temporary public HTTPS URL without requiring a Cloudflare account or custom domain.

### Step 1: Start Your Application

For example, start the Python backend:

```bash
cd python
python server.py
```

Verify that the application works locally:

```text
http://localhost:3000/products
```

### Step 2: Create a Quick Tunnel

Open another terminal:

```bash
cloudflared tunnel --url http://127.0.0.1:3000
```

Cloudflare will generate a temporary public URL similar to:

```text
https://random-words.trycloudflare.com
```

The actual URL will be displayed in your terminal.

### Step 3: Access the Public API

Append the API endpoint to the generated URL:

```text
https://random-words.trycloudflare.com/products
```

You can now access your locally running API from another device over the internet.

### Step 4: Verify Using a Different Network

1. Open your mobile phone.
2. Disconnect it from your local Wi-Fi network.
3. Enable mobile data.
4. Open the generated public URL.

If the API responds successfully, your local application is accessible over the internet.

Keep both the application and `cloudflared` running during the demonstration.

---

## 🔗 Tunnel Commands for Every Application

| Application | Tunnel Command |
|-------------|----------------|
| Python | `cloudflared tunnel --url http://127.0.0.1:3000` |
| JavaScript | `cloudflared tunnel --url http://127.0.0.1:3001` |
| Go | `cloudflared tunnel --url http://127.0.0.1:3002` |
| Java | `cloudflared tunnel --url http://127.0.0.1:3003` |
| HTML | `cloudflared tunnel --url http://127.0.0.1:5500` |

Run each tunnel in a separate terminal if you want to expose multiple services simultaneously.

If a service listens only on IPv6, configure the tunnel to use the appropriate IPv6 address instead.

The programming language does not change the tunneling process.

Only the local service address and port change.

---

## 🖥️ Hosting a Complete Website

Exposing only the frontend is not sufficient when the frontend depends on a locally running backend.

Both services must be reachable by the remote browser.

### Step 1: Start the Backend

For example:

```bash
cd python
python server.py
```

### Step 2: Expose the Backend

In another terminal:

```bash
cloudflared tunnel --url http://127.0.0.1:3000
```

Copy the generated backend URL.

Example:

```text
https://example-backend.trycloudflare.com
```

### Step 3: Update the Frontend

Open:

```text
html/index.html
```

Replace the local API URL:

```javascript
const API_BASE = "http://localhost:3000";
```

With your actual public backend URL:

```javascript
const API_BASE =
    "https://example-backend.trycloudflare.com";
```

The example URL is a placeholder. Use the URL generated by your tunnel.

A remote browser cannot use your laptop's localhost address to access the backend.

### Step 4: Start the Frontend

From the repository root:

```bash
cd html
python -m http.server 5500 --bind 127.0.0.1
```

### Step 5: Expose the Frontend

Open another terminal:

```bash
cloudflared tunnel --url http://127.0.0.1:5500
```

Cloudflare generates a separate frontend URL.

Example:

```text
https://example-frontend.trycloudflare.com
```

Open the actual frontend URL from any internet-connected device.

### Complete Architecture

```mermaid
flowchart TD
    A[User Browser]
    B[Cloudflare Frontend URL]
    C[Cloudflare Backend URL]

    subgraph LocalMachine[Your Local Machine]
        D[Frontend Tunnel]
        E[Backend Tunnel]
        F[HTML Server :5500]
        G[REST API :3000]

        D <--> F
        E <--> G
    end

    A <-->|HTTPS - HTML| B
    A <-->|HTTPS - API Requests| C
    B <--> D
    C <--> E
```

The browser retrieves the frontend from one public URL and sends API requests to the other.

Both applications continue running on your local machine.

### Alternative: Single Tunnel

You can also serve the frontend and backend from the same HTTP service.

For example:

```text
https://example.trycloudflare.com/
https://example.trycloudflare.com/products
```

The frontend can then use a relative API path:

```javascript
fetch("/products");
```

This approach requires configuring your backend to serve the frontend files, or using a reverse proxy.

It simplifies deployment and avoids cross-origin requests.

---

## 🔄 Cross-Origin Resource Sharing (CORS)

The frontend and backend run on different origins.

For example:

```text
Frontend: http://localhost:5500
Backend:  http://localhost:3000
```

Even though both use localhost, their ports are different, so browsers treat them as different origins.

The same applies when using two separate Cloudflare Quick Tunnel URLs.

The backend must explicitly allow cross-origin requests.

### Python — Flask

Install Flask-CORS:

```bash
pip install flask-cors
```

Add the following configuration to `server.py`:

```python
from flask_cors import CORS

CORS(app)
```

Place this after initializing the Flask application.

### JavaScript — Express

Install the CORS package:

```bash
npm install cors
```

Add the following middleware before defining the API routes:

```javascript
const cors = require("cors");

app.use(cors());
app.use(express.json());
```

### Go — net/http

Create a CORS middleware:

```go
func enableCORS(next http.Handler) http.Handler {
    return http.HandlerFunc(
        func(w http.ResponseWriter, r *http.Request) {
            w.Header().Set(
                "Access-Control-Allow-Origin", "*",
            )

            w.Header().Set(
                "Access-Control-Allow-Methods",
                "GET, POST, OPTIONS",
            )

            w.Header().Set(
                "Access-Control-Allow-Headers",
                "Content-Type",
            )

            if r.Method == http.MethodOptions {
                w.WriteHeader(http.StatusNoContent)
                return
            }

            next.ServeHTTP(w, r)
        },
    )
}
```

Wrap the HTTP handler:

```go
log.Fatal(
    http.ListenAndServe(
        "127.0.0.1:3002",
        enableCORS(http.DefaultServeMux),
    ),
)
```

Import the `log` package if it is not already imported.

### Java — Spring Boot

Import:

```java
import org.springframework.web.bind.annotation.CrossOrigin;
```

Add the annotation to the REST controller:

```java
@CrossOrigin(origins = "*")
@RestController
```

### Important

These configurations allow unrestricted origins for educational demonstrations involving non-sensitive data.

For production applications:

- Restrict CORS to trusted frontend origins.
- Configure authentication and authorization.
- Validate incoming requests.
- Apply appropriate rate limits.

CORS is a browser security mechanism, not an authentication mechanism.

These code changes must be applied if the corresponding backend does not already support CORS.

---

## 🔒 Localhost vs 0.0.0.0

Cloudflare Tunnel does not require your application to bind to `0.0.0.0`.

When `cloudflared` runs on the same machine as your application, it can connect directly to:

```text
127.0.0.1:3000
```

### Binding Comparison

| Binding Address | Accessibility |
|-----------------|---------------|
| `127.0.0.1` | Local machine only |
| `0.0.0.0` | All local IPv4 interfaces |
| `192.168.x.x` | Specific local network interface |

For this demonstration, binding to localhost is recommended when possible.

It avoids unnecessarily exposing your application to other devices on your local network.

The `PORT` environment variable is also optional for Cloudflare Tunnel.

The tunnel simply forwards requests to the service address and port you configure.

Dynamic port configuration is useful when deploying to hosting platforms that require it, but it is not a universal requirement.

---

## ⚡ Quick Tunnels vs Named Tunnels

| Feature | Quick Tunnel | Named Tunnel |
|---------|--------------|--------------|
| Cloudflare account | Not required | Required |
| Custom domain | Not required | Required for a custom public hostname |
| Public URL | Random subdomain | Configured hostname |
| URL persistence | Temporary | Persistent configuration |
| Setup | Single command | Additional configuration |
| Production use | Not recommended | Supported with proper configuration |
| Server-Sent Events | Not supported | Supported |
| In-flight requests | Limited to 200 | Not subject to the Quick Tunnel-specific limit |
| Best suited for | Development and testing | Long-running applications |

### Quick Tunnels

Use Quick Tunnels for:

- Project demonstrations
- Development and testing
- Sharing temporary websites
- Testing REST APIs
- Webhook development
- Testing applications on mobile devices

### Named Tunnels

Use Named Tunnels when you need:

- A stable public hostname
- Custom domain integration
- Persistent tunnel configuration
- Long-running services
- Cloudflare Access integration

A Named Tunnel does not eliminate the need to maintain your application, network connection and security configuration.

---

## ⚠️ Quick Tunnel Limitations

Quick Tunnels are intended for development and testing.

Important limitations:

- The generated public URL is temporary.
- Restarting the Quick Tunnel generally generates a new URL.
- There is a limit of 200 concurrent in-flight requests.
- Requests exceeding that limit may receive HTTP 429.
- Server-Sent Events (SSE) are not supported.
- There is no guaranteed uptime or SLA.
- Your computer must remain powered on.
- Your application must remain running.
- The cloudflared process must remain running.
- Your internet connection must remain available.

A Quick Tunnel provides a temporary public subdomain under `trycloudflare.com`.

It does not provide ownership of a registered domain.

---

## 🔐 Security Considerations

Making a local application accessible over the internet introduces security risks.

Cloudflare Tunnel removes the need for direct inbound connectivity, but it does not automatically secure your application.

### Before Exposing an Application

- Disable development debug mode.
- Use non-sensitive demonstration data.
- Validate request bodies and input parameters.
- Do not expose credentials or environment files.
- Do not expose administrative endpoints without authentication.
- Protect shared mutable data against concurrent access.
- Restrict CORS origins for real applications.
- Implement authentication for protected endpoints.
- Apply rate limiting where appropriate.
- Keep dependencies updated.

### Public POST Endpoints

The product creation endpoint:

```http
POST /products
```

is intended for demonstration purposes.

Without authentication, anyone who can reach the API may be able to create products.

Do not use this implementation with real customer information or sensitive production data.

### Stop Public Access

Press:

```text
Ctrl + C
```

in the terminal running `cloudflared`.

This stops that tunnel process and its public access, assuming no other active tunnel is serving the same application.

---

## 🛠️ Troubleshooting

### cloudflared Command Not Found

Verify the installation:

```bash
cloudflared --version
```

Restart the terminal and check your system PATH.

### 502 Bad Gateway

Cloudflare may be unable to reach the configured local service.

Check whether:

- Your backend is running.
- The configured port is correct.
- The local URL works.
- The service is listening on the configured IP address.
- The tunnel uses the correct HTTP or HTTPS protocol.

### 429 Too Many Requests

Quick Tunnels have a limit of 200 concurrent in-flight requests.

Reduce request concurrency or consider a Named Tunnel for more demanding use cases.

### CORS Error

Ensure the backend allows requests from the frontend origin.

Also verify that preflight OPTIONS requests are handled correctly when required.

### Frontend Works Locally but Not Publicly

Check the `API_BASE` variable.

Incorrect for a remote browser:

```javascript
const API_BASE = "http://localhost:3000";
```

Correct for the two-tunnel setup:

```javascript
const API_BASE =
    "https://your-backend.trycloudflare.com";
```

Use your actual generated backend URL.

### Mixed Content Error

An HTTPS frontend should not make ordinary API requests to an insecure public HTTP endpoint.

Use the HTTPS backend URL generated by Cloudflare.

### Public URL Stops Working

Verify that:

- Your application is running.
- cloudflared is running.
- Your internet connection is active.
- Your computer has not entered sleep mode.
- You are using the current generated URL.

### Quick Tunnel Fails to Start

Check whether a Cloudflare configuration file exists in your `.cloudflared` directory.

Quick Tunnels may not work when an existing `config.yaml` configuration is present.

Temporarily rename the configuration file if appropriate, and restore it after testing.

Do not delete existing tunnel credentials or configuration files.

Also check that your network permits cloudflared's required outbound connectivity.

---

## 📊 Run All Four Backends Side by Side

Each backend uses a different port, allowing all four implementations to run simultaneously.

| Application | Local API URL |
|-------------|---------------|
| Python | http://localhost:3000/products |
| JavaScript | http://localhost:3001/products |
| Go | http://localhost:3002/products |
| Java | http://localhost:3003/products |

Compare their responses to understand how different programming languages can implement a common REST API contract.

The client does not need to know which language the server uses, provided the server follows the expected API contract.

---

## 📝 Project Notes

- Product data is stored in memory.
- Data resets when the corresponding server restarts.
- Each backend maintains its own independent product collection.
- No database is required for this demonstration.
- The frontend does not require a build step.
- Product images use `picsum.photos` as placeholders.
- API timestamps and default values may vary between implementations.
- CORS configuration must be verified before running the frontend.
- The implementations are educational examples, not production-ready services.
- Cloudflare Tunnel exposes existing services; it does not move application code to a cloud server.

---

## 🤔 Why Four Programming Languages?

The purpose of this project is not to compare programming languages.

It is to demonstrate that networking concepts remain fundamentally the same regardless of the language used to build an application.

Every implementation follows the same general workflow:

```mermaid
flowchart LR
    A[Write Application]
    B[Start Local Server]
    C[Verify Local Endpoint]
    D[Create Cloudflare Tunnel]
    E[Access Over Internet]

    A --> B --> C --> D --> E
```

Different languages.

Different frameworks.

Same networking principles.

**Learn the concept once. Apply it everywhere.**

---

## 📚 References

- [Cloudflare Tunnel Documentation](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
- [Cloudflare Quick Tunnels](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/do-more-with-tunnels/trycloudflare/)
- [Download cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/)
- [Flask Documentation](https://flask.palletsprojects.com/)
- [Express Documentation](https://expressjs.com/)
- [Go net/http Documentation](https://pkg.go.dev/net/http)
- [Spring Boot Documentation](https://docs.spring.io/spring-boot/)
- [MDN — Cross-Origin Resource Sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)

---

## 🎥 Watch the Video

The complete walkthrough explains how to expose a locally running application to the internet using Cloudflare Tunnel.

**YouTube Channel:** Vistaram

**Video Link:** Coming Soon

---

## 🤝 Contributing

Contributions, suggestions and improvements are welcome.

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Commit your changes.
5. Submit a pull request.

---

## 📜 License

This project is intended for educational purposes.

The intended license is MIT. Refer to the LICENSE file once it has been added to the repository.

---

<div align="center">

### VISTARAM

**Explore. Learn. Build.**

If you found this repository helpful, consider giving it a ⭐.

</div>
