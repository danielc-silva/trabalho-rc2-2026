# Trabalho de Redes de Computadores II (IFSul)

Repositório com os arquivos de configuração da infraestrutura de rede desenvolvida em Linux Debian para a disciplina de Redes de Computadores II (IFSul - Passo Fundo).

## Objetivo

Montar e documentar um ambiente corporativo local utilizando três máquinas virtuais Debian integradas na mesma rede interna (`172.16.0.0/16`), cobrindo roteamento/NAT, atribuição de IPs via DHCP com reserva, acesso remoto seguro por chave SSH, resolução de nomes interna (DNS direto e reverso), hospedagem web com HTTPS e servidor de e-mail com autenticação e criptografia TLS.

## Topologia

![Diagrama da topologia de rede](docs/topologia.png)

## Plano de endereçamento

Sub-rede interna: `172.16.0.0/16` (domínio `g07rc2.com.br`)

| Host | FQDN | IP | Interfaces | Serviços / Ferramentas |
| :--- | :--- | :--- | :--- | :--- |
| `servidor` | `ns1.g07rc2.com.br` | `172.16.0.1/16` | `enp0s3` (NAT), `enp0s8` (LAN) | NAT, DHCP, SSH por chave, DNS Bind9 e Apache2 com HTTPS (`www` e `intranet`) |
| `mail` | `mail.g07rc2.com.br` | `172.16.0.2/16` | `enp0s3` (LAN) | Postfix (SMTP Auth) e Dovecot (IMAP TLS) |
| `cliente` | `cliente.g07rc2.com.br` | `172.16.0.77/16` (reserva DHCP) | `enp0s3` (LAN) | Firefox, Thunderbird, `dig`, `ssh` e Wireshark |

## Estrutura do repositório

- `servidor-infra/` — arquivos de configuração da VM `servidor`:
  - `rede/` — configuração de interfaces, regras de firewall/NAT (`rules.v4`) e encaminhamento de pacotes (`sysctl.conf`)
  - `dhcp/` — configuração do `isc-dhcp-server` (`dhcpd.conf` e interface de escuta)
  - `ssh/` — configuração do OpenSSH (`sshd_config`)
  - `dns/` — zonas direta (`db.g07rc2.com.br`) e reversa (`db.172.16`) e opções do Bind9
  - `apache/` — virtual hosts HTTP e HTTPS (`www` e `intranet`)
  - `web/` — páginas HTML de teste e `.htaccess` da intranet
  - `certs-publicos/` — certificado público utilizado no ambiente (`g07rc2-cert.pem`)
- `servidor-email/` — arquivos de configuração da VM `mail`:
  - `rede/` — configuração da interface de rede
  - `postfix/` — `main.cf` e `master.cf` (SMTP com autenticação e TLS)
  - `dovecot/` — autenticação, mailbox, sockets e TLS (`10-auth.conf`, `10-mail.conf`, `10-master.conf`, `10-ssl.conf`)
- `docs/` — diagrama da topologia (`topologia.png`) e espaço para o relatório em PDF
- `capturas/` — reservada para os arquivos `.pcap` coletados nos testes com Wireshark

## Segurança

Chaves privadas (`*.key`, `*-key.pem`, `id_rsa`) e arquivos de senhas (`.htpasswd`) foram omitidos propositalmente deste repositório e bloqueados no `.gitignore`. Apenas o certificado público (`servidor-infra/certs-publicos/g07rc2-cert.pem`) foi mantido para referência.
