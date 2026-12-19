# Fase 02 — Configuração das ferramentas

## Otimização do acesso administrativo

Para facilitar a execução dos comandos e a coleta de evidências, foi estabelecido acesso SSH às máquinas virtuais a partir do WSL2 no hospedeiro Windows.

Foram configurados os seguintes aliases no cliente OpenSSH:

| Alias | Destino | Endereço IPv4 |
|---|---|---|
| kali-lab | Kali Linux | 192.168.56.101 |
| metasploitable-lab | Metasploitable 2 | 192.168.56.102 |

Devido à incompatibilidade entre o cliente OpenSSH moderno e o servidor legado do Metasploitable 2, foi necessária uma exceção de compatibilidade para o algoritmo de chave de host ssh-rsa.

A exceção foi restrita à configuração individual do destino, preservando as configurações globais do cliente SSH.

Ambas as conexões foram testadas com sucesso, mantendo a topologia Host-only.

## Inventário das ferramentas

Foi realizado um inventário dos executáveis, pacotes instalados e wordlists disponíveis na distribuição Kali Linux.

| Ferramenta | Versão do pacote |
|---|---|
| Medusa | 2.3-3 |
| Nmap | 7.99+dfsg-1kali1 |
| enum4linux | 0.9.1-0kali2 |
| smbclient | 4.24.6+dfsg-1 |
| curl | 8.21.0-2 |
| tnftp | 20260211-2 |
| wordlists | 2026.2.0 |

As ferramentas essenciais foram identificadas na instalação original do Kali Linux, dispensando instalações adicionais nesta etapa.

A wordlist RockYou foi identificada em formato compactado no diretório `/usr/share/wordlists/`.

Não foi necessário habilitar acesso externo à internet para a realização do inventário.


## Validação funcional das ferramentas

Os executáveis foram submetidos a testes locais de inicialização, identificação de versões e disponibilidade de módulos.

### Medusa

- Versão: 2.3.
- Total de módulos identificados: 24.
- Diretório: `/usr/lib/x86_64-linux-gnu/medusa/modules`.

| Módulo | Versão | Finalidade |
|---|---|---|
| ftp.mod | 2.1 | Testes de autenticação FTP |
| web-form.mod | 2.1 | Testes de autenticação em formulários web |
| smbnt.mod | 3.0 | Testes de autenticação SMB |

Todos os módulos necessários para os experimentos previstos foram identificados.

### Ferramentas auxiliares

| Ferramenta | Versão |
|---|---|
| Nmap | 7.99 |
| enum4linux | 0.9.1 |
| smbclient | 4.24.6 |
| curl | 8.21.0 |

A execução local das ferramentas foi validada com sucesso, sem necessidade de instalação de pacotes adicionais ou acesso externo à internet.

Os resultados de interoperabilidade entre os clientes e os serviços legados estão documentados na fase de experimentos.

Nenhuma tentativa de autenticação automatizada foi realizada nesta etapa.


A disponibilidade das dependências auxiliares rpcclient, net, nmblookup e polenum, utilizadas pelo enum4linux, também foi confirmada. O cliente FTP foi identificado no sistema.

Não foram identificadas dependências ausentes entre os executáveis consultados. Os resultados dos testes de interoperabilidade realizados estão disponíveis na documentação dos experimentos.


## Validação remota dos serviços-alvo

A acessibilidade dos serviços foi validada a partir do Kali Linux, utilizando o Nmap na rede Host-only.

| Porta TCP | Serviço | Estado |
|---|---|---|
| 21 | FTP | Open |
| 80 | HTTP | Open |
| 139 | NetBIOS Session | Open |
| 445 | Microsoft-DS / SMB | Open |

O host apresentou latência de 9,3 ms, com tempo total de varredura de 0,23 segundos.

O endereço MAC identificado corresponde ao adaptador virtual do Metasploitable 2.

### Validação da aplicação DVWA

A aplicação DVWA respondeu à requisição HTTP com status 302 Found, indicando redirecionamento para a página login.php.

Foram identificadas as seguintes informações nos cabeçalhos HTTP:

- Apache 2.2.8 (Ubuntu).
- PHP 5.2.4-2ubuntu5.10.
- Cookie de sessão PHPSESSID.
- Cookie de segurança com valor high.

A acessibilidade HTTP da aplicação foi confirmada. Os testes de autenticação realizados posteriormente estão documentados na fase de experimentos.

O identificador de sessão foi omitido da documentação pública por boas práticas de segurança.

Nenhuma alteração nos serviços ou na topologia de rede foi necessária.


## Preparação das wordlists

Foram criadas listas sintéticas destinadas exclusivamente aos experimentos controlados do laboratório.

Os arquivos foram armazenados no diretório `/home/kali/cybersecurity-brute-force-lab/wordlists/`.

| Arquivo | Entradas | Tamanho |
|---|---|---|
| users.txt | 3 | 30 bytes |
| passwords.txt | 5 | 50 bytes |

A integridade estrutural das listas foi verificada utilizando os comandos ls, wc e cat.

Optou-se por listas reduzidas para favorecer a previsibilidade, a reprodução dos experimentos e a análise das evidências, evitando o processamento desnecessário de grandes volumes de credenciais.

A wordlist RockYou, embora disponível na distribuição Kali Linux, não foi utilizada.

As contas administrativas do ambiente permaneceram fora do escopo dos testes automatizados.

Foram utilizadas contas dedicadas de laboratório, sem privilégios administrativos, organizadas de acordo com os mecanismos de autenticação de cada serviço-alvo.

A criação dessas contas foi realizada separadamente durante a preparação dos experimentos.


### Transferência e validação de integridade

As wordlists foram transferidas do Kali Linux para o repositório local no WSL utilizando SCP sobre SSH.

A integridade dos arquivos foi validada por meio da comparação dos hashes SHA-256 nos ambientes de origem e destino.

| Arquivo | SHA-256 |
|---|---|
| passwords.txt | `79193c453930a6f657e7c625c901d3293d4350f1322ff6fce2139ba57f9c8578` |
| users.txt | `ab5b6ef555560fef9671bb0f4cf82bc8719f002b2e1c74f8636de026e029353e` |

Os hashes apresentaram correspondência integral, confirmando a preservação do conteúdo durante a transferência.

As listas contêm exclusivamente dados sintéticos de laboratório, permitindo seu versionamento no repositório público.



---

[Fase anterior: Ambiente](environment.md) | [Voltar ao início](../README.md) | [Próxima fase: Experimentos](experiments.md)
