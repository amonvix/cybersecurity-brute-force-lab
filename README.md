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