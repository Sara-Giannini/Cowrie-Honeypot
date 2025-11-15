# Cowrie Honeypot — Projeto de Estudo e Implementação

Este repositório contém o ambiente desenvolvido para estudo, configuração e personalização de um Honeypot Cowrie executado em Docker. O objetivo geral é compreender o funcionamento de honeypots, criar ambiente para captura de ataques e preparar a integração com ferramentas como T-Pot, Suricata/Snort, Elastic Stack e Wazuh (SIEM).

### Objetivos do Projeto

O projeto ainda está em desenvolvimento e as próximas atualizações serão voltadas para as seguintes tarefas:

- [x] Aprender e documentar o funcionamento de honeypots.
- [x] Construir um ambiente Cowrie SSH/Telnet Honeypot personalizado.
- [x] Executar o Cowrie via Docker utilizando imagem construída manualmente.
- [ ] Preparar o ambiente para futuras integrações:
 - IDS/IPS (Suricata / Snort)
 - T-Pot (Stack completa de honeypots)
 - Logstash + Elasticsearch + Kibana
 - SIEM com Wazuh

## Tecnologias Utilizadas
- Cowrie
- Docker & Docker Compose
- Python 3.11 (no container)
- Ubuntu Server 24.04 (host)
- Volumes Docker para persistência de:
  - etc/ (configurações)
  - var/ (logs e runtime data)


## Personalizações Futuras
Este projeto ainda será estendido com:

🔸 Modificação do honeyfs/
- [ ] Adicionar arquivos falsos, simular usuários, diretórios e aplicações.

🔸 Edição do cowrie.cfg
- [ ] Banners personalizados
- [ ] Simulação de versão do sistema
- [ ] Ativação de outputs (jsonlog, syslog, mysql, ELK etc.)

🔸 Captura de malware
- [ ] Ativar download_enabled = true
- [ ] Configurar diretório de captura em var/lib/cowrie/downloads

## Próximos Passos do Projeto
1. Migrar para o T-Pot.
2. Integrar Cowrie com Suricata ou Snort para correlação de eventos.
3. Incluir a Elastic Stack (ELK) para ingestão e visualização dos logs.
4. Estudar e integrar o Wazuh (SIEM) para detecção, alertas e automação.
