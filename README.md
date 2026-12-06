<div align="center">

<img src="assets/banner.svg" alt="PORTSCAN" width="880">

# PORTSCAN // SIMPLES

**Educational TCP Port Scanner**

![C](assets/hud-tech-c.svg)
![Linux](assets/hud-tech-linux.svg)
![TCP](assets/hud-tech-tcp.svg)

[![PORTUGUÊS](assets/hud-nav-pt.svg)](#documentação-em-português) [![ENGLISH](assets/hud-nav-en.svg)](#english-guide) [![PROFILE](assets/hud-nav-profile.svg)](https://github.com/corujareal)

</div>

> **NETWORK PROGRAMMING** — Educational IPv4 TCP socket programming / Aprendizado de sockets e conexões TCP em C.

---

## Documentação em português

![Português — documentação](assets/section-pt.svg)

## 01 // Sobre o projeto

![SOBRE O PROJETO](assets/hud-section-01.svg)

Scanner TCP educacional escrito em C, com foco nos fundamentos de sockets, conexões TCP e programação de redes em Linux. O programa verifica sequencialmente as portas 1 a 1024 de um endereço IPv4 informado e imprime as conexões bem-sucedidas.

## 02 // Compilação e execução

![COMPILAÇÃO E EXECUÇÃO](assets/hud-section-02.svg)

Requisitos: Linux ou ambiente POSIX compatível, GCC e bibliotecas padrão do sistema.

```bash
git clone https://github.com/corujareal/Portscan-Simples
cd Portscan-Simples
gcc -Wall -Wextra portscan.c -o portscan
./portscan 127.0.0.1
```

O exemplo usa apenas a interface local. O resultado depende dos serviços em execução.

## 03 // Funcionamento

![FUNCIONAMENTO](assets/hud-section-03.svg)

```text
IPv4 informado
       |
       v
Validação do endereço
       |
       v
Socket TCP -> connect() -> sucesso? -> exibe a porta
       |
       v
Fecha o socket e continua
```

| Elemento | Finalidade |
| --- | --- |
| socket() | Cria um socket TCP IPv4 |
| sockaddr_in | Representa endereço e porta |
| inet_addr() | Converte o endereço IPv4 |
| htons() | Converte a porta para ordem de bytes da rede |
| connect() | Tenta estabelecer uma conexão |
| close() | Libera o descritor do socket |

## 04 // Limitações

![LIMITAÇÕES](assets/hud-section-04.svg)

- Faixa fixa de portas: 1–1024.
- Execução sequencial, sem paralelismo ou timeout explícito.
- Não implementa resolução de nomes de domínio ou IPv6.
- Não identifica serviços, versões ou vulnerabilidades.
- Conexões sem sucesso não são classificadas entre portas fechadas e filtradas.
- Não é uma alternativa completa a scanners de produção.

## 05 // Finalidade

![FINALIDADE](assets/hud-section-05.svg)

Projeto curricular para compreender a comunicação TCP e o comportamento de sockets. Execute somente em sistemas próprios ou com autorização expressa.

---

## English guide

![English — documentation](assets/section-en.svg)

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

---

<div align="center">

**PORTSCAN // Learn the protocol, not just the tool.**

[corujareal](https://github.com/corujareal)

</div>

---

<div align="center">

**SUPPORT // DEVELOPMENT**

Apoie voluntariamente o desenvolvimento e a manutenção deste projeto. / Voluntarily support the development and maintenance of this project.

[![LivePix — Support Development](https://img.shields.io/badge/LIVEPIX-SUPPORT_DEVELOPMENT-C40233?style=for-the-badge&labelColor=101014)](https://livepix.gg/corujareal)

</div>

---

<div align="center">

[![Coruja — Observe. Understand. Adapt.](assets/footer.svg)](https://github.com/corujareal)

[Back to top / Voltar ao início](#readme)

</div>
