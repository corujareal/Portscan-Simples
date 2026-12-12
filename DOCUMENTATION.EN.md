# PORTSCAN // SIMPLES // Documentation

[Overview](README.EN.md) · [Português](DOCUMENTATION.PT-BR.md)

## English guide


Portscan-Simples is a small educational TCP port scanner written in C. Its purpose is to demonstrate IPv4 sockets, TCP connections and fundamental network programming on Linux/POSIX systems.

### Build and run

Requirements: GCC, a compatible POSIX environment and standard networking headers.

```bash
git clone https://github.com/corujareal/Portscan-Simples.git
cd Portscan-Simples
gcc -Wall -Wextra portscan.c -o portscan
./portscan 127.0.0.1
```

The example uses the local loopback interface. The program takes an IPv4 address, iterates sequentially through ports 1–1024, attempts a TCP connection using `connect()`, prints successful connections and closes each socket. The results depend on running services and network conditions.

| C function | Purpose |
| --- | --- |
| socket() | Creates an IPv4 TCP socket |
| inet_addr() | Converts the IPv4 address |
| htons() | Converts the port to network byte order |
| connect() | Attempts a TCP connection |
| close() | Releases the socket descriptor |

### Limitations

The range is fixed, with no concurrency or explicit connection timeout. It does not resolve hostnames, support IPv6, identify service versions, or distinguish filtered ports from closed ones. It is not a production vulnerability scanner. Use only on your own systems or in explicitly authorized training environments.

### Connection flow

```text
IPv4 input -> Address validation -> TCP socket
                 |                    |
                 +----------------> connect()
                                      |
                     successful? -> print port
                                      |
                                 close socket
```

`sockaddr_in` represents the IPv4 address and port. The tool does not identify vulnerabilities. The goal is to understand the protocol, not merely use the tool.

---

## License

Original project code is licensed under [MIT](LICENSE). See the scope notice: [NOTICE](NOTICE).

[Original reference](README.full.md)
