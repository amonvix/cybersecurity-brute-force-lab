# Fase 04 — Análise de riscos e recomendações de segurança

## Objetivo

Apresentar recomendações de segurança com base nas vulnerabilidades, características dos serviços e limitações de observabilidade identificadas durante os experimentos realizados no laboratório.

## Análise dos riscos

| Evidência observada | Risco associado |
|---|---|
| Autenticação FTP automatizada bem-sucedida | Comprometimento de contas com senhas previsíveis |
| Utilização de FTP e HTTP | Exposição de credenciais durante a comunicação |
| Utilização de MD5 no DVWA | Fragilidade no armazenamento de senhas |
| Reutilização de senha entre contas SMB | Comprometimento de múltiplas identidades |
| Utilização de SMB1 na listagem do grupo de trabalho | Exposição a riscos associados a protocolos legados |
| Baixo detalhamento dos logs do Samba | Dificuldade de detecção e investigação de incidentes |

## Gerenciamento de identidades e credenciais

- Estabelecer políticas de senhas resistentes a tentativas de adivinhação.
- Evitar a reutilização de credenciais entre contas e serviços.
- Adotar autenticação multifator nos serviços compatíveis.
- Aplicar o princípio do menor privilégio.
- Implementar mecanismos de limitação progressiva de tentativas de autenticação.
- Utilizar algoritmos apropriados para armazenamento de senhas, como Argon2id, bcrypt ou scrypt, em substituição ao MD5.

## Proteção dos serviços e protocolos

- Substituir FTP por alternativas seguras, como SFTP.
- Utilizar HTTPS nas aplicações web.
- Desabilitar protocolos legados, incluindo SMB1.
- Restringir o acesso aos serviços por meio de segmentação de rede e regras de firewall.
- Manter sistemas operacionais, aplicações e serviços atualizados.
- Desabilitar serviços desnecessários.

## Monitoramento e detecção de incidentes

A configuração original do Samba apresentou baixo detalhamento dos registros, limitando a capacidade de auditoria das autenticações realizadas.

Recomenda-se:

- Registrar eventos de autenticação bem-sucedidos e malsucedidos.
- Centralizar os registros em uma plataforma de gerenciamento de logs ou SIEM.
- Correlacionar eventos por origem, identidade, serviço e intervalo de tempo.
- Identificar padrões de tentativas repetidas contra uma mesma conta.
- Identificar tentativas distribuídas entre diferentes contas, características de password spraying.
- Estabelecer baselines de comportamento para facilitar a identificação de anomalias.

## Resposta a incidentes

Diante da identificação de atividades suspeitas de autenticação, recomenda-se:

1. Validar o alerta e identificar as contas e serviços envolvidos.
2. Determinar o alcance e o impacto potencial do incidente.
3. Preservar registros e evidências relevantes.
4. Aplicar medidas de contenção proporcionais ao risco.
5. Investigar possíveis acessos indevidos.
6. Recuperar os serviços e as identidades afetadas.
7. Documentar as causas, ações realizadas e oportunidades de melhoria.

## Limitações

As recomendações apresentadas possuem caráter preventivo, corretivo e orientativo.

Nenhuma dessas medidas foi implementada ou submetida a testes de eficácia durante os experimentos. As características originais do ambiente intencionalmente vulnerável foram preservadas.

## Conclusão

Os experimentos demonstraram a importância de combinar políticas de autenticação, proteção dos serviços, gerenciamento de identidades e mecanismos de observabilidade.

A prevenção de incidentes relacionados à autenticação depende tanto da redução das vulnerabilidades quanto da capacidade de identificar, investigar e responder a comportamentos anômalos.

---

[Fase anterior: Experimentos](experiments.md) | [Voltar ao início](../README.md)