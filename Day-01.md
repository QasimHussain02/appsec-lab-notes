# Day 01 — Application Security

Date: 1 January 2027

## 1. Burp Suite
- Installed Burp Suite Community Edition.
- Opened Burp's built-in browser.
- Intercepted an HTTP request.
- Modified Google search parameters from `icc` to `fifa`.
- Forwarded the modified request and observed FIFA search results.

## 2. WSL2
- Ubuntu 24.04.4 LTS installed and running.
- WSL version: 2
- Linux kernel: 6.18.58.1-microsoft-standard-WSL2

## 3. Docker
- Installed Docker Desktop.
- Configured WSL2 integration.
- Fixed Docker socket permissions by adding my user to the docker group.
- Successfully ran `docker run hello-world`.

## 4. Key Concepts Learned
- HTTP requests carry information between browsers and servers.
- Burp Suite can intercept and modify HTTP requests.
- Request parameters can influence server responses.
- WSL2 lets Linux run alongside Windows.
- Docker runs applications inside containers.

## 5. Day 01 Status
- [x] Burp Suite interception
- [x] WSL2 verification
- [x] Docker installation
- [x] Docker hello-world test
- [x] First learning note
