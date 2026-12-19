# Cybersecurity Brute Force Lab

![Kali Linux](https://img.shields.io/badge/Kali_Linux-2026.3-557C94?logo=kalilinux&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-Lab-183A61?logo=virtualbox&logoColor=white)
![Medusa](https://img.shields.io/badge/Medusa-2.3-555555)
![Security](https://img.shields.io/badge/Security-Controlled_Environment-2E7D32)

Laboratório de cibersegurança voltado ao estudo de mecanismos de autenticação, vulnerabilidades relacionadas a credenciais, observabilidade e recomendações de segurança.

Projeto desenvolvido como parte do bootcamp **Santander — Cibersegurança do Zero à Prática**, da DIO.

## Objetivos

- Construir um ambiente virtual controlado para experimentos de segurança.
- Compreender o funcionamento de ataques de força bruta e password spraying.
- Validar mecanismos de autenticação em serviços FTP, HTTP e SMB.
- Identificar riscos associados a credenciais previsíveis e protocolos legados.
- Relacionar os resultados obtidos às práticas de prevenção, detecção e resposta a incidentes.

## Arquitetura do laboratório

```mermaid
flowchart TD
    HOST["Windows 11 — Hospedeiro<br/>WSL2 / Git / VS Code"]
    NET["VirtualBox Host-only<br/>192.168.56.0/24"]
    KALI["Kali Linux 2026.3<br/>192.168.56.101"]
    META["Metasploitable 2<br/>192.168.56.102"]
    FTP["FTP — TCP 21"]
    HTTP["HTTP / DVWA — TCP 80"]
    SMB["SMB — TCP 139 / 445"]

    HOST --- NET
    NET --- KALI
    NET --- META
    META --- FTP
    META --- HTTP
    META --- SMB
```

O laboratório utiliza uma rede Host-only do VirtualBox, sem rota padrão para redes externas nas máquinas virtuais durante os experimentos.

A comunicação com o sistema hospedeiro foi preservada para administração via SSH, documentação e coleta de evidências.

## Tecnologias e ferramentas

| Tecnologia | Finalidade |
|---|---|
| Oracle VirtualBox | Virtualização e configuração da rede |
| Kali Linux | Plataforma de testes de segurança |
| Metasploitable 2 | Ambiente intencionalmente vulnerável |
| DVWA | Estudo de vulnerabilidades em aplicações web |
| Medusa | Testes automatizados de autenticação |
| Nmap | Validação da disponibilidade dos serviços |
| enum4linux | Estudo de enumeração SMB |
| smbclient | Validação de autenticação e compartilhamentos SMB |
| OpenSSH / SCP | Administração e transferência de evidências |
| Git / GitHub | Versionamento e documentação |

## Documentação

| Fase | Descrição |
|---|---|
| [01 — Ambiente](docs/environment.md) | Preparação das máquinas virtuais, integridade, conectividade, isolamento e snapshots |
| [02 — Ferramentas](docs/tools.md) | Inventário, validação funcional, serviços e wordlists |
| [03 — Experimentos](docs/experiments.md) | Testes de autenticação, resultados e evidências |
| [04 — Mitigações](docs/mitigation.md) | Análise de riscos, prevenção, monitoramento e resposta a incidentes |

## Resultados dos experimentos

| Experimento | Resultado |
|---|---|
| Autenticação FTP com Medusa | Validada — autenticação bem-sucedida na primeira entrada da lista sintética |
| Autenticação web no DVWA | Validada manualmente — credenciais válidas e inválidas |
| Autenticação SMB | Validada individualmente em três contas experimentais |
| Enumeração de compartilhamentos SMB | Validada com smbclient |
| Reutilização de credenciais | Confirmada entre duas contas experimentais |
| Automação de autenticação web | Não executada |
| Enumeração remota de usuários SMB | Estudada, sem execução prática |
| Password spraying automatizado | Estudado, sem execução prática |

Os testes utilizaram exclusivamente contas dedicadas e dados sintéticos. Não foram realizados testes contra sistemas externos ou contas administrativas.

## Evidências

### Autenticação FTP com Medusa

![Resultado do teste FTP com Medusa](images/01-ftp-medusa.png)

### Autenticação web e SMB

As demais evidências, incluindo os testes de autenticação válida e inválida no DVWA e a listagem autenticada de compartilhamentos SMB, estão disponíveis na [documentação dos experimentos](docs/experiments.md).

## Estrutura do repositório

```text
cybersecurity-brute-force-lab/
├── README.md
├── .gitignore
├── docs/
│   ├── environment.md
│   ├── tools.md
│   ├── experiments.md
│   └── mitigation.md
├── images/
│   ├── 01-ftp-medusa.png
│   ├── 02-dvwa-login-success.webp
│   ├── 03-dvwa-login-failure.webp
│   └── 04-smb-authentication.png
└── wordlists/
    ├── users.txt
    └── passwords.txt
```

## Versionamento

O desenvolvimento foi organizado em branches independentes, com commits descritivos e integração por Pull Requests.

| Branch | Responsabilidade |
|---|---|
| `env` | Preparação e validação do ambiente |
| `tools` | Configuração e validação das ferramentas |
| `lab` | Execução e documentação dos experimentos |
| `release` | Consolidação e revisão da documentação |
| `main` | Versão consolidada do projeto |

## Limitações do projeto

A execução prática foi concentrada nos experimentos de autenticação FTP, validação manual de autenticação web e autenticação SMB.

A automação de autenticação web, a enumeração remota de usuários SMB e o password spraying automatizado não foram executados, em razão das limitações encontradas durante o desenvolvimento.

A abordagem adotada considera a modalidade flexível de entrega prevista pelo desafio da DIO, combinando experimentação prática, estudo conceitual e documentação técnica.

As recomendações de mitigação não foram implementadas ou submetidas a testes de eficácia.

## Conclusão

O desenvolvimento deste laboratório permitiu relacionar conceitos de cibersegurança a situações práticas envolvendo autenticação, gerenciamento de identidades, protocolos legados e observabilidade.

Os resultados reforçam a importância de combinar controles preventivos com mecanismos de monitoramento, detecção e resposta a incidentes.

Além dos experimentos de segurança, o projeto incorporou práticas de documentação técnica, controle de mudanças, versionamento e planejamento de recuperação.

## Aviso de segurança

Este projeto possui finalidade exclusivamente educacional. Todos os experimentos foram realizados em um ambiente virtual controlado, utilizando sistemas intencionalmente vulneráveis e credenciais sintéticas.

Testes de segurança devem ser realizados somente em ambientes próprios ou mediante autorização expressa dos responsáveis.

---

**Autor:** [Daniel Alexandre Pedroso — amonvix](https://github.com/amonvix)