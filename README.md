### Validação de integridade da imagem do Kali Linux

- **Data:** 17/12/2026
- **Algoritmo:** SHA-256
- **Ferramenta:** PowerShell — Get-FileHash
- **Hash:** `84863c4fa46b2f1b29b152348583c6fb20f68f91971617c0d684e0eb163aab6d`
- **Resultado:** O hash calculado localmente corresponde integralmente ao hash publicado pelo Kali Linux.
- **Conclusão:** Integridade da imagem validada em relação ao hash oficial.
- **Limitação:** A assinatura digital GPG não foi verificada.

### Preparação e validação da máquina virtual Kali Linux

A imagem oficial pré-configurada do Kali Linux foi extraída e registrada no Oracle VirtualBox utilizando o arquivo `.vbox` fornecido pela distribuição.

A máquina virtual foi inicializada com sucesso, preservando suas configurações originais de hardware.

**Validação dos recursos**

```bash
nproc; free -h; df -h /
```

| Recurso | Valor identificado |
|---|---|
| Processadores virtuais | 2 vCPUs |
| Memória RAM | 1,9 GiB |
| Memória disponível | 1,2 GiB |
| Swap | 953 MiB |
| Capacidade do sistema de arquivos | 79 GiB |
| Armazenamento disponível | 59 GiB |
| Utilização do armazenamento | 22% |

**Conclusão:** os recursos disponibilizados pela configuração original foram considerados inicialmente suficientes para o escopo do laboratório. Nenhuma alteração de hardware foi necessária.

### Configuração da rede Host-only

Para estabelecer um ambiente controlado de auditoria de segurança, a configuração original de rede NAT do Kali Linux foi substituída pelo modo Host-only do Oracle VirtualBox.

Foi reutilizado o adaptador virtual existente no sistema hospedeiro, mantendo o servidor DHCP habilitado.

| Parâmetro | Configuração |
|---|---|
| Modo de conexão | Host-only |
| Adaptador | VirtualBox Host-Only Ethernet Adapter |
| Sub-rede | 192.168.56.0/24 |
| IPv4 do hospedeiro | 192.168.56.1 |
| IPv4 atribuído ao Kali Linux | 192.168.56.101 |
| DHCP | Habilitado |
| Modo promíscuo | Recusar |
| Gateway padrão IPv4 | Ausente |

**Comandos utilizados para validação:**

```bash
ip -br addr
ip route
ping -c 4 192.168.56.1
```

**Resultados obtidos:**

- Pacotes transmitidos: 4.
- Pacotes recebidos: 4.
- Perda de pacotes: 0%.
- Latência mínima: 0,691 ms.
- Latência média: 2,096 ms.
- Latência máxima: 3,650 ms.

**Conclusão:** a comunicação entre o Kali Linux e o sistema hospedeiro foi estabelecida com sucesso. A rota padrão IPv4 anteriormente disponibilizada pelo NAT não está mais presente.

A validação complementar do isolamento externo permanece pendente.

#### Validação complementar do isolamento de rede

Foram executados os seguintes comandos:

```bash
ip route get 1.1.1.1
ip -6 route
```

**Resultado IPv4:**

```text
RTNETLINK answers: Network is unreachable
```

**Resultado IPv6:**

```text
fe80::/64 dev eth0 proto kernel metric 1024 pref medium
```

A validação confirmou a ausência de rota externa IPv4 para o destino consultado e a existência apenas de uma rota IPv6 link-local.

**Conclusão:** a configuração Host-only atende aos critérios de conectividade local e isolamento de roteamento estabelecidos para o laboratório, preservando a comunicação com o sistema hospedeiro.


### Validação operacional do Kali Linux

Após a configuração e validação da rede Host-only, foram realizadas verificações do estado operacional do sistema.

**Comandos utilizados:**

```bash
cat /etc/os-release
uname -r
systemctl --failed --no-pager
uptime
```

**Resultados obtidos:**

| Parâmetro | Resultado |
|---|---|
| Distribuição | Kali GNU/Linux Rolling |
| Versão | 2026.3 |
| Kernel | 7.1.5+kali-amd64 |
| Arquitetura | AMD64 |
| Unidades systemd com falha | 0 |
| Uptime | 3h17min |
| Load average (1 min) | 0.41 |
| Load average (5 min) | 0.24 |
| Load average (15 min) | 0.23 |

**Conclusão:** durante a validação, não foram identificadas unidades do systemd em estado de falha. A carga observada foi considerada adequada aos recursos disponíveis, não sendo necessária nenhuma alteração nas configurações originais de hardware da máquina virtual.


### Criação do snapshot inicial

Após a conclusão das validações de hardware, rede e funcionamento do Kali Linux, foi criado um snapshot no Oracle VirtualBox.

| Parâmetro | Informação |
|---|---|
| Nome | `ENV-01-KALI-BASELINE` |
| Data | 19/12/2026 |
| Sistema operacional | Kali Linux 2026.3 |
| Finalidade | Ponto de recuperação anterior à configuração das ferramentas |
| Status | Criação confirmada |

O snapshot estabelece uma baseline operacional, permitindo restaurar a máquina virtual ao estado previamente validado caso alterações posteriores comprometam seu funcionamento.

**Conclusão:** a preparação inicial do Kali Linux foi concluída com sucesso, preservando as configurações originais de hardware e estabelecendo uma rede Host-only com isolamento de roteamento validado.


#### Hardening inicial

A senha padrão do usuário `kali` foi alterada com sucesso utilizando o comando `passwd`, reduzindo o risco associado à utilização de credenciais conhecidas publicamente.

A nova credencial não foi incluída na documentação ou no repositório.

### Preparação do Metasploitable 2

O Metasploitable 2 foi disponibilizado no VirtualBox utilizando o disco virtual VMDK original, sem necessidade de reinstalação do sistema operacional.

#### Configuração da máquina virtual

| Recurso | Configuração |
|---|---|
| Sistema operacional | Linux / Ubuntu 32-bit |
| Kernel | 2.6.24-16-server |
| Arquitetura | i686 |
| Processadores | 1 vCPU |
| Memória RAM | 1024 MB |
| Disco virtual | VMDK — 8 GB |
| Firmware | BIOS |
| Chipset | PIIX3 |
| Rede | Host-only |
| Adaptador | Intel PRO/1000 MT Desktop |
| Modo promíscuo | Recusar |

#### Validação operacional

A máquina virtual foi inicializada com sucesso, mantendo as características originais do ambiente intencionalmente vulnerável.

Os seguintes comandos foram utilizados para validação:

- `uname -a`
- `cat /etc/issue`
- `free -m`
- `df -h`
- `ip addr`
- `route -n`

Resultados obtidos:

- Memória reconhecida: 1010 MB.
- Memória utilizada, descontando buffers e cache: 136 MB.
- Partição raiz: 7,0 GB, com 22% de utilização.
- Interface de rede: eth0.
- Endereço IPv4: 192.168.56.102/24.
- Ausência de rota padrão IPv4.

As credenciais originais foram preservadas para a execução dos experimentos controlados.

A integridade criptográfica da imagem de origem ainda não foi validada mediante comparação com um hash oficial de referência.


### Validação da comunicação e do isolamento de rede

Após a configuração das máquinas virtuais, foram realizados testes de conectividade utilizando o protocolo ICMP.

| Origem | Destino | Perda de pacotes | RTT médio |
|---|---|---|---|
| Kali Linux | Metasploitable 2 | 0% | 40,256 ms |
| Metasploitable 2 | Kali Linux | 0% | 35,965 ms |
| Metasploitable 2 | Windows Host | 0% | 35,839 ms |

Todos os testes apresentaram quatro pacotes transmitidos e quatro recebidos, confirmando a comunicação bidirecional entre as máquinas virtuais.

A validação do isolamento IPv4 foi realizada utilizando o comando:

```bash
ip route get 1.1.1.1
```

Resultado:

```text
RTNETLINK answers: Network is unreachable
```

O resultado confirmou a ausência de uma rota IPv4 para o endereço externo consultado.

A tabela de roteamento IPv6 também foi verificada, apresentando somente uma rota link-local, sem rota padrão.

O ambiente atende aos critérios de conectividade interna e isolamento de roteamento externo estabelecidos para o laboratório, mantendo a comunicação com o hospedeiro por meio da rede Host-only.


#### Snapshot e recuperação do ambiente

Após a validação operacional e os testes de conectividade e isolamento, foi criado o snapshot `ENV-02-METASPLOITABLE-BASELINE`.

O laboratório possui dois pontos de recuperação:

| Snapshot | Finalidade |
|---|---|
| ENV-01-KALI-BASELINE | Baseline operacional do Kali Linux |
| ENV-02-METASPLOITABLE-BASELINE | Baseline operacional do Metasploitable 2 |

Os snapshots foram estabelecidos antes da execução dos experimentos de segurança, permitindo o retorno às condições iniciais do laboratório.

#### Limitações e ressalvas

- A integridade criptográfica do Metasploitable 2 não foi validada mediante comparação com um hash oficial de referência.
- A assinatura GPG da imagem do Kali Linux não foi verificada.
- A restauração dos snapshots ainda não foi testada.
- O isolamento de rede foi validado por meio das configurações dos adaptadores, tabelas de roteamento e testes de conectividade. A comunicação com o hospedeiro permanece habilitada pela rede Host-only.

#### Conclusão da preparação do ambiente

As duas máquinas virtuais foram configuradas, inicializadas e validadas operacionalmente. A comunicação bidirecional foi confirmada sem perda de pacotes, atendendo aos requisitos operacionais estabelecidos para o início da configuração das ferramentas de segurança.

## Fase 02 — Configuração das ferramentas

### Otimização do acesso administrativo

Para facilitar a execução dos comandos e a coleta de evidências, foi estabelecido acesso SSH às máquinas virtuais a partir do WSL2 no hospedeiro Windows.

Foram configurados os seguintes aliases no cliente OpenSSH:

| Alias | Destino | Endereço IPv4 |
|---|---|---|
| kali-lab | Kali Linux | 192.168.56.101 |
| metasploitable-lab | Metasploitable 2 | 192.168.56.102 |

Devido à incompatibilidade entre o cliente OpenSSH moderno e o servidor legado do Metasploitable 2, foi necessária uma exceção de compatibilidade para o algoritmo de chave de host ssh-rsa.

A exceção foi restrita à configuração individual do destino, preservando as configurações globais do cliente SSH.

Ambas as conexões foram testadas com sucesso, mantendo a topologia Host-only.

### Inventário das ferramentas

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


### Validação funcional das ferramentas

Os executáveis foram submetidos a testes locais de inicialização, identificação de versões e disponibilidade de módulos.

#### Medusa

- Versão: 2.3.
- Total de módulos identificados: 24.
- Diretório: `/usr/lib/x86_64-linux-gnu/medusa/modules`.

| Módulo | Versão | Finalidade |
|---|---|---|
| ftp.mod | 2.1 | Testes de autenticação FTP |
| web-form.mod | 2.1 | Testes de autenticação em formulários web |
| smbnt.mod | 3.0 | Testes de autenticação SMB |

Todos os módulos necessários para os experimentos previstos foram identificados.

#### Ferramentas auxiliares

| Ferramenta | Versão |
|---|---|
| Nmap | 7.99 |
| enum4linux | 0.9.1 |
| smbclient | 4.24.6 |
| curl | 8.21.0 |

A execução local das ferramentas foi validada com sucesso, sem necessidade de instalação de pacotes adicionais ou acesso externo à internet.

A compatibilidade entre os clientes modernos e os serviços legados do Metasploitable 2 será avaliada durante os testes de integração.

Nenhuma tentativa de autenticação automatizada foi realizada nesta etapa.


A disponibilidade das dependências auxiliares rpcclient, net, nmblookup e polenum, utilizadas pelo enum4linux, também foi confirmada. O cliente FTP foi identificado no sistema.

Não foram identificadas dependências ausentes entre os executáveis consultados. A interoperabilidade com os serviços-alvo será validada posteriormente.


### Validação remota dos serviços-alvo

A acessibilidade dos serviços foi validada a partir do Kali Linux, utilizando o Nmap na rede Host-only.

| Porta TCP | Serviço | Estado |
|---|---|---|
| 21 | FTP | Open |
| 80 | HTTP | Open |
| 139 | NetBIOS Session | Open |
| 445 | Microsoft-DS / SMB | Open |

O host apresentou latência de 9,3 ms, com tempo total de varredura de 0,23 segundos.

O endereço MAC identificado corresponde ao adaptador virtual do Metasploitable 2.

#### Validação da aplicação DVWA

A aplicação DVWA respondeu à requisição HTTP com status 302 Found, indicando redirecionamento para a página login.php.

Foram identificadas as seguintes informações nos cabeçalhos HTTP:

- Apache 2.2.8 (Ubuntu).
- PHP 5.2.4-2ubuntu5.10.
- Cookie de sessão PHPSESSID.
- Cookie de segurança com valor high.

A acessibilidade HTTP da aplicação foi confirmada. A autenticação e o funcionamento dos módulos internos ainda não foram testados.

O identificador de sessão foi omitido da documentação pública por boas práticas de segurança.

Nenhuma alteração nos serviços ou na topologia de rede foi necessária.


### Preparação das wordlists

Foram criadas listas sintéticas destinadas exclusivamente aos experimentos controlados do laboratório.

Os arquivos foram armazenados no diretório `/home/kali/cybersecurity-brute-force-lab/wordlists/`.

| Arquivo | Entradas | Tamanho |
|---|---|---|
| users.txt | 3 | 30 bytes |
| passwords.txt | 5 | 50 bytes |

A integridade estrutural das listas foi verificada utilizando os comandos ls, wc e cat.

Optou-se por listas reduzidas para favorecer a previsibilidade, a reprodução dos experimentos e a análise das evidências, evitando o processamento desnecessário de grandes volumes de credenciais.

A wordlist RockYou, embora disponível na distribuição Kali Linux, não será utilizada.

As contas administrativas do ambiente permanecerão fora do escopo dos testes automatizados.

Está prevista a utilização de contas dedicadas de laboratório, sem privilégios administrativos, organizadas de acordo com os mecanismos de autenticação de cada serviço-alvo.

A criação dessas contas será realizada separadamente durante a preparação dos experimentos.


#### Transferência e validação de integridade

As wordlists foram transferidas do Kali Linux para o repositório local no WSL utilizando SCP sobre SSH.

A integridade dos arquivos foi validada por meio da comparação dos hashes SHA-256 nos ambientes de origem e destino.

| Arquivo | SHA-256 |
|---|---|
| passwords.txt | `79193c453930a6f657e7c625c901d3293d4350f1322ff6fce2139ba57f9c8578` |
| users.txt | `ab5b6ef555560fef9671bb0f4cf82bc8719f002b2e1c74f8636de026e029353e` |

Os hashes apresentaram correspondência integral, confirmando a preservação do conteúdo durante a transferência.

As listas contêm exclusivamente dados sintéticos de laboratório, permitindo seu versionamento no repositório público.


## 3. Laboratório de Segurança (Lab)

### 3.1. Preparação do ambiente experimental

Antes da execução dos experimentos, foi realizada uma análise preliminar das configurações e identidades existentes no Metasploitable 2.

- Validação da ausência do grupo `labusers` e das contas fictícias propostas.
- Identificação da configuração FTP por meio do xinetd e do vsftpd.
- Validação da configuração do Samba por meio do `testparm`.
- Identificação das políticas de autenticação local e acesso anônimo.
- Preservação das contas administrativas e configurações originais.

### 3.2. Ponto de recuperação

| Parâmetro | Valor |
|---|---|
| Máquina virtual | Metasploitable 2 |
| Snapshot | `LAB-01-PRE-EXPERIMENTS` |
| Estado da máquina | Em execução |
| Topologia | Host-only |
| Criação de contas experimentais | Pendente |
| Snapshot criado | Confirmado |
| Restauração testada | Não |

### 3.3. Limitações e decisões técnicas

Foi identificada uma divergência entre o inventário de pacotes do sistema operacional e a configuração do serviço vsftpd, além da ausência do arquivo `/etc/pam.d/vsftpd`.

A investigação complementar foi encerrada por não representar, até o momento, um impedimento operacional comprovado.

Optou-se por preservar as características originais do ambiente vulnerável, sem realizar atualizações, reinstalações ou correções desnecessárias.

Os experimentos serão conduzidos exclusivamente no ambiente virtual controlado, utilizando dados sintéticos e mantendo o isolamento de rede.

### Experimento 1 — Autenticação FTP com Medusa

O Medusa testou a lista sintética contra a conta `labuser01` no serviço FTP
do Metasploitable 2. A autenticação foi bem-sucedida com a primeira entrada
da lista. A captura abaixo apresenta o comando e o resultado observado.

![Resultado do teste FTP com Medusa](images/01-ftp-medusa.png)


### Experimento 2 — Autenticação web com DVWA

Foi utilizada a aplicação DVWA 1.0.7, mantendo o nível de segurança High.

Uma conta sintética foi cadastrada exclusivamente para o laboratório, preservando os usuários originais da aplicação.

Foram realizados dois testes manuais de autenticação:

- Credencial válida: acesso concedido.
- Credencial inválida: acesso recusado.

**Autenticação bem-sucedida:**

![Autenticação válida no DVWA](images/02-dvwa-login-success.webp)

**Autenticação malsucedida:**

![Autenticação inválida no DVWA](images/03-dvwa-login-failure.webp)

A análise do código-fonte identificou a utilização de MD5 no tratamento das senhas.

Também foi validada a disponibilidade do módulo web-form 2.1 do Medusa. A execução automatizada permanece pendente.

Os resultados demonstram a diferença entre respostas de sucesso e falha no processo de autenticação web.


### Experimento 3 — Autenticação e enumeração SMB

Foi cadastrada uma conta sintética na base de autenticação do Samba, utilizando uma identidade previamente criada no sistema operacional.

A validação com o smbclient permitiu identificar os compartilhamentos disponibilizados pelo servidor, incluindo o diretório pessoal da conta experimental.

Também foi identificada a utilização do protocolo legado SMB1 durante a listagem do grupo de trabalho.

![Autenticação e enumeração SMB](images/04-smb-authentication.png)

O resultado demonstra a acessibilidade do serviço SMB e a listagem autenticada de compartilhamentos no ambiente controlado.


#### Validação das identidades e capacidade de auditoria

As três contas experimentais foram cadastradas na base de autenticação do Samba e validadas individualmente por meio do smbclient.

Durante a análise dos registros do servidor, foram identificados os arquivos `log.kali` e `log.192.168.56.101`, ambos sem conteúdo.

A consulta à configuração efetiva do Samba apresentou os seguintes parâmetros:

```text
log level = 0
syslog = 0
syslog only = No
log file = /var/log/samba/log.%m
max log size = 1000
```

O baixo nível de detalhamento dos logs representa uma limitação de observabilidade, dificultando a auditoria das autenticações e a identificação de possíveis comportamentos suspeitos.

Recomenda-se revisar o nível de logging, centralizar os registros e estabelecer mecanismos de detecção de tentativas de autenticação anômalas.

A configuração original foi preservada para manter as características do ambiente experimental.