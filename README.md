# Stack de Monitoramento e Gestão (GLPI + Zabbix)

Este projeto fornece uma stack Docker para rodar **GLPI** (Gestão de Ativos e Helpdesk) e **Zabbix** (Monitoramento de Infraestrutura) integrados.

## 🚀 Serviços Incluídos

- **GLPI**: Sistema de Gerenciamento de Ativos de TI e Helpdesk.
  - Banco de Dados: MariaDB 10.11
- **Zabbix**: Solução de Monitoramento de Redes e Aplicações.
  - Servidor: Zabbix Server 7.0
  - Interface Web: Zabbix Web (Nginx + PHP)
  - Banco de Dados: PostgreSQL 15

## 📋 Pré-requisitos

- Docker e Docker Compose instalados.
- Uma rede Docker externa chamada `stack_network` (geralmente usada para compartilhar um Proxy Reverso como Traefik).

## 🛠️ Configuração

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/seu-usuario/seu-repositorio.git
   cd Zabbix-GLPI
   ```

2. **Configure as variáveis de ambiente:**
   Copie o arquivo de exemplo e edite com suas configurações:
   ```bash
   cp .env.example .env
   ```
   > **Importante:** Altere as senhas padrão (`change_me`) no arquivo `.env` para garantir a segurança do ambiente.

3. **Crie a rede externa (se não existir):**
   ```bash
   docker network create stack_network
   ```

## 🌐 Domínios

A stack está configurada para usar o Traefik como Proxy Reverso com os seguintes domínios (ajuste no `.env` e nos arquivos YAML se necessário):

- **Zabbix**: `zabbix.projetoravenna.cloud`
- **GLPI**: `glpi.projetoravenna.cloud`

## ▶️ Como Rodar

Para iniciar todos os serviços:

```bash
docker compose up -d
```

Para verificar os logs:

```bash
docker compose logs -f
```

## 📁 Estrutura de Pastas

- `/GLPI`: Configurações específicas do serviço GLPI.
- `/Zabbix`: Configurações específicas do serviço Zabbix.
- `compose.yaml`: Orquestrador principal que carrega os serviços.
