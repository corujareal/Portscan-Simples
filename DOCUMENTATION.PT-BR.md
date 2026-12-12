# PORTSCAN // SIMPLES // Documentação

[Visão geral](README.PT-BR.md) · [English](DOCUMENTATION.EN.md)

## Documentação em português


## 01 // Sobre o projeto


Scanner TCP educacional escrito em C, com foco nos fundamentos de sockets, conexões TCP e programação de redes em Linux. O programa verifica sequencialmente as portas 1 a 1024 de um endereço IPv4 informado e imprime as conexões bem-sucedidas.

## 02 // Compilação e execução


Requisitos: Linux ou ambiente POSIX compatível, GCC e bibliotecas padrão do sistema.

```bash
git clone https://github.com/corujareal/Portscan-Simples
cd Portscan-Simples
gcc -Wall -Wextra portscan.c -o portscan
./portscan 127.0.0.1
```

O exemplo usa apenas a interface local. O resultado depende dos serviços em execução.

## 03 // Funcionamento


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


- Faixa fixa de portas: 1–1024.
- Execução sequencial, sem paralelismo ou timeout explícito.
- Não implementa resolução de nomes de domínio ou IPv6.
- Não identifica serviços, versões ou vulnerabilidades.
- Conexões sem sucesso não são classificadas entre portas fechadas e filtradas.
- Não é uma alternativa completa a scanners de produção.

## 05 // Finalidade


Projeto curricular para compreender a comunicação TCP e o comportamento de sockets. Execute somente em sistemas próprios ou com autorização expressa.


---

## Licença

O código original do projeto está sob [MIT](LICENSE). Consulte o aviso de escopo: [NOTICE](NOTICE).

[Referência original](README.full.md)
