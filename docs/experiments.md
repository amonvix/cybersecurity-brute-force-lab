# Fase 03 — Laboratório de segurança

## 3.1. Preparação do ambiente experimental

Antes da execução dos experimentos, foi realizada uma análise preliminar das configurações e identidades existentes no Metasploitable 2.

- Validação da ausência do grupo `labusers` e das contas fictícias propostas.
- Identificação da configuração FTP por meio do xinetd e do vsftpd.
- Validação da configuração do Samba por meio do `testparm`.
- Identificação das políticas de autenticação local e acesso anônimo.
- Preservação das contas administrativas e configurações originais.

## 3.2. Ponto de recuperação

| Parâmetro | Valor |
|---|---|
| Máquina virtual | Metasploitable 2 |
| Snapshot | `LAB-01-PRE-EXPERIMENTS` |
| Estado da máquina | Em execução |
| Topologia | Host-only |
| Criação de contas experimentais | Pendente no momento do snapshot; concluída posteriormente |
| Snapshot criado | Confirmado |
| Restauração testada | Não |

## 3.3. Limitações e decisões técnicas

Foi identificada uma divergência entre o inventário de pacotes do sistema operacional e a configuração do serviço vsftpd, além da ausência do arquivo `/etc/pam.d/vsftpd`.

A investigação complementar foi encerrada por não representar um impedimento operacional comprovado durante os experimentos.

Optou-se por preservar as características originais do ambiente vulnerável, sem realizar atualizações, reinstalações ou correções desnecessárias.

Os experimentos foram conduzidos exclusivamente no ambiente virtual controlado, utilizando dados sintéticos e mantendo o isolamento de rede.

## Experimento 1 — Autenticação FTP com Medusa

O Medusa testou a lista sintética contra a conta `labuser01` no serviço FTP
do Metasploitable 2. A autenticação foi bem-sucedida com a primeira entrada
da lista. A captura abaixo apresenta o comando e o resultado observado.

![Resultado do teste FTP com Medusa](../images/01-ftp-medusa.png)


## Experimento 2 — Autenticação web com DVWA

Foi utilizada a aplicação DVWA 1.0.7, mantendo o nível de segurança High.

Uma conta sintética foi cadastrada exclusivamente para o laboratório, preservando os usuários originais da aplicação.

Foram realizados dois testes manuais de autenticação:

- Credencial válida: acesso concedido.
- Credencial inválida: acesso recusado.

**Autenticação bem-sucedida:**

![Autenticação válida no DVWA](../images/02-dvwa-login-success.webp)

**Autenticação malsucedida:**

![Autenticação inválida no DVWA](../images/03-dvwa-login-failure.webp)

A análise do código-fonte identificou a utilização de MD5 no tratamento das senhas.

Também foi validada a disponibilidade do módulo web-form 2.1 do Medusa. A execução automatizada não foi realizada no escopo final do projeto.

Os resultados demonstram a diferença entre respostas de sucesso e falha no processo de autenticação web.


## Experimento 3 — Autenticação e enumeração SMB

Foi cadastrada uma conta sintética na base de autenticação do Samba, utilizando uma identidade previamente criada no sistema operacional.

A validação com o smbclient permitiu identificar os compartilhamentos disponibilizados pelo servidor, incluindo o diretório pessoal da conta experimental.

Também foi identificada a utilização do protocolo legado SMB1 durante a listagem do grupo de trabalho.

![Autenticação e enumeração SMB](../images/04-smb-authentication.png)

O resultado demonstra a acessibilidade do serviço SMB e a listagem autenticada de compartilhamentos no ambiente controlado.


### Validação das identidades e capacidade de auditoria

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

---

[Fase anterior: Ferramentas](tools.md) | [Voltar ao início](../README.md) | [Mitigações](mitigation.md)
