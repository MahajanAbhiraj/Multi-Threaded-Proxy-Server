# Proxy Server with Cache

## 📌 Overview
This project implements a **multithreaded HTTP proxy server with caching** in C.  
It supports:
- Handling multiple clients simultaneously using **pthreads** and **semaphores**  
- **LRU-based caching** for frequently accessed responses  
- **Error handling** with proper HTTP status codes (400, 403, 404, 500, 501, 505)  
- Communication with remote servers using standard **BSD sockets**  

The server listens on a given port, accepts client requests (only `GET` supported), forwards them to the remote server, and caches responses for future requests.  

---

## 📂 File Structure
```
.
├── Makefile                  # Build instructions
├── proxy_server_with_cache.c # Main proxy server implementation
├── proxy_parse.c             # HTTP request parsing logic
├── proxy_parse.h             # Header for parser functions
├── proxy.o                   # Object file (generated)
├── proxy_parse.o             # Object file (generated)
└── README.md                 # Project documentation
```

---

## ⚙️ Prerequisites
This project is designed for **Linux/WSL Ubuntu** because it relies on:
- `<sys/socket.h>`, `<netinet/in.h>`, `<arpa/inet.h>`, `<pthread.h>`, `<semaphore.h>`  

Make sure you have:
```bash
sudo apt update
sudo apt install build-essential
```

---

## 🛠️ Build Instructions
Clone the repository and build using the `Makefile`:

```bash
git clone <your-repo-url>
cd <repo-folder>

# Build the proxy server
make
```

This will generate an executable named `proxy`.

To clean build files:
```bash
make clean
```

To create a tarball:
```bash
make tar
```

---

## 🚀 Running the Proxy Server
Run the proxy on a specific port (default is `8080`):

```bash
./proxy <port_number>
```

Example:
```bash
./proxy 8080
```

---

## 🌐 Using the Proxy
Once the server is running:
1. Configure your browser or client (e.g., `curl`, Postman) to use **localhost:8080** as the proxy.
   
   Example with `curl`:
   ```bash
   curl -x http://localhost:8080 http://example.com
   ```

2. The server will:
   - Check the cache for the requested URL  
   - If present, serve directly from cache  
   - If not present, fetch from the remote server, send response to client, and cache it  

---

## 📖 Notes
- Only `GET` requests are supported.  
- Maximum number of simultaneous clients: **400**.  
- Cache size: **200 MB** total, **10 MB** per element.  
- Cache replacement policy: **LRU (Least Recently Used)**.  

---

## 💻 Running on Windows with WSL + VS Code
If you are on Windows, you can run this project using **Ubuntu in WSL**:  
1. Install WSL and Ubuntu:
   ```powershell
   wsl --install -d Ubuntu
   ```
   Then restart your PC.  
2. Open Ubuntu from the Start Menu and set up username/password.  
3. Update and install build tools:
   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install build-essential -y
   ```
4. In VS Code, install the **Remote - WSL** extension.  
5. Open a WSL terminal, go to your project folder, and run:
   ```bash
   code .
   ```
   This opens the project in VS Code connected to Ubuntu.  

---

## 👤 Author
Developed as part of a networking systems assignment/project.  
