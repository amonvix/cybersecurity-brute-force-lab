# Fase 01 — Preparação do ambiente

## Validação de integridade da imagem do Kali Linux

- **Data:** 17/12/2026
- **Algoritmo:** SHA-256
- **Ferramenta:** PowerShell — Get-FileHash
- **Hash:** `84863c4fa46b2f1b29b152348583c6fb20f68f91971617c0d684e0eb163aab6d`
- **Resultado:** O hash calculado localmente corresponde integralmente ao hash publicado pelo Kali Linux.
- **Conclusão:** Integridade da imagem validada em relação ao hash oficial.
- **Limitação:** A assinatura digital GPG não foi verificada.

## Preparação e validação da máquina virtual Kali Linux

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

## Configuração da rede Host-only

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

A validação complementar do isolamento externo está documentada na subseção seguinte.

### Validação complementar do isolamento de rede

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


## Validação operacional do Kali Linux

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


## Criação do snapshot inicial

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


### Hardening inicial

A senha padrão do usuário `kali` foi alterada com sucesso utilizando o comando `passwd`, reduzindo o risco associado à utilização de credenciais conhecidas publicamente.

A nova credencial não foi incluída na documentação ou no repositório.

## Preparação do Metasploitable 2

O Metasploitable 2 foi disponibilizado no VirtualBox utilizando o disco virtual VMDK original, sem necessidade de reinstalação do sistema operacional.

### Configuração da máquina virtual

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

### Validação operacional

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


## Validação da comunicação e do isolamento de rede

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


### Snapshot e recuperação do ambiente

Após a validação operacional e os testes de conectividade e isolamento, foi criado o snapshot `ENV-02-METASPLOITABLE-BASELINE`.

O laboratório possui dois pontos de recuperação:

| Snapshot | Finalidade |
|---|---|
| ENV-01-KALI-BASELINE | Baseline operacional do Kali Linux |
| ENV-02-METASPLOITABLE-BASELINE | Baseline operacional do Metasploitable 2 |

Os snapshots foram estabelecidos antes da execução dos experimentos de segurança, permitindo o retorno às condições iniciais do laboratório.

### Limitações e ressalvas

- A integridade criptográfica do Metasploitable 2 não foi validada mediante comparação com um hash oficial de referência.
- A assinatura GPG da imagem do Kali Linux não foi verificada.
- A restauração dos snapshots ainda não foi testada.
- O isolamento de rede foi validado por meio das configurações dos adaptadores, tabelas de roteamento e testes de conectividade. A comunicação com o hospedeiro permanece habilitada pela rede Host-only.

### Conclusão da preparação do ambiente

As duas máquinas virtuais foram configuradas, inicializadas e validadas operacionalmente. A comunicação bidirecional foi confirmada sem perda de pacotes, atendendo aos requisitos operacionais estabelecidos para o início da configuração das ferramentas de segurança.


---

[Voltar ao início](../README.md) | [Próxima fase: Ferramentas](tools.md)
