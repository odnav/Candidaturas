# Instalação e Configuração do Bot de Candidaturas

Este guia descreve todos os passos necessários para instalar, configurar e operar o bot responsável por gerir o fluxo de candidaturas descrito no documento funcional. As instruções assumem que está a preparar um novo servidor para executar o bot.

## 1. Pré-requisitos

1. **Conta Discord com privilégios administrativos**
   - Necessária para criar uma aplicação/bot e gerir cargos no servidor.
2. **Ambiente de execução**
   - Recomenda-se um sistema Linux x64 com Docker ou Node.js/Python (dependendo da stack do bot).
   - Acesso shell com permissões sudo.
3. **Base de dados PostgreSQL**
   - Instância acessível pelo bot com permissões para criar tabelas e inserir dados.
4. **Credenciais e configurações necessárias**
   - Token do bot Discord.
   - ID do servidor principal e (se aplicável) do servidor de entrevistas.
   - IDs dos cargos: `Candidato`, `Entrevista`, `Reprovado`, `Citizen`.
   - Parâmetros de negócios (dias de bloqueio após reprovação, limites, etc.).

## 2. Configurar a Aplicação Discord

1. Aceda a [Discord Developer Portal](https://discord.com/developers/applications).
2. Crie uma nova aplicação e registe um bot.
3. Copie o **Bot Token** e armazene-o em local seguro.
4. Defina as **Intents** necessárias: `Server Members Intent`, `Message Content Intent`, `Direct Messages`.
5. Adicione o bot ao servidor através do URL OAuth2 com scopes `bot` e `applications.commands` e as permissões adequadas (gerir cargos, enviar mensagens, etc.).

## 3. Preparar o Ambiente de Execução

### 3.1 Utilizando Docker (recomendado)

1. Instale Docker e Docker Compose.
2. Crie um ficheiro `docker-compose.yml` com serviços para o bot e PostgreSQL (se não existir base de dados dedicada).
3. Configure volumes para persistência (logs, dados).
4. Construa e inicie os serviços: `docker compose up -d`.

### 3.2 Instalação direta (sem Docker)

1. Instale o runtime necessário (Node.js LTS ou Python 3.11 conforme o projeto).
2. Clone este repositório e instale dependências (`npm install` ou `pip install -r requirements.txt`).
3. Configure um gestor de processos (PM2, systemd) para manter o bot ativo.

## 4. Configuração da Base de Dados

1. Certifique-se de que a instância PostgreSQL está acessível.
2. Crie uma base de dados dedicada ao bot (ex.: `candidaturas`).
3. Execute as migrações ou scripts SQL fornecidos no projeto para criar as tabelas de candidatura.
4. Crie um utilizador com permissões de leitura/escrita e configure as credenciais no ficheiro `.cfg` do bot.

## 5. Configuração do Ficheiro `.cfg`

Crie/edite o ficheiro de configuração (ex.: `config/default.cfg`) com as seguintes chaves:

- `bot_token`: token do bot Discord.
- `guild_id_main`: ID do servidor principal.
- `guild_id_interview`: ID do servidor de entrevistas (se existir).
- `role_candidate`, `role_interview`, `role_rejected`, `role_citizen`: IDs dos cargos.
- `rejection_cooldown_days`: número de dias de bloqueio após reprovação.
- `questionnaire_channel_id`: canal para logs ou apoio.
- Credenciais PostgreSQL (`host`, `port`, `database`, `user`, `password`).
- Parâmetros adicionais (timeouts, limites de tentativas, etc.).

## 6. Fluxo Operacional do Bot

1. **Receção de nova candidatura**: o bot valida se já existe candidatura ativa ou se o utilizador está dentro do período de bloqueio.
2. **Questionário**: envia as perguntas por mensagem privada; recolhe e armazena respostas temporariamente.
3. **Resumo e edição**: permite ao candidato rever e editar antes de submeter.
4. **Submissão**:
   - Grava os dados na base de dados PostgreSQL.
   - Atribui o cargo `Candidato` no Discord.
5. **Aprovação/Reprovação da escrita**:
   - Recebe instruções do backoffice via API/Webhook.
   - Atribui `Entrevista` ou `Reprovado`, enviando mensagens personalizadas.
6. **Entrevista**:
   - Gere convites para o servidor principal quando aprovado.
   - Atualiza cargos (`Citizen` ou `Reprovado`) consoante o resultado.

## 7. Integração com o Backoffice

1. Configure endpoints/API para comunicação entre o bot e o backoffice.
2. Autentique pedidos através de tokens partilhados ou OAuth interno.
3. Garante que as ações do backoffice (aprovar/reprovar) são refletidas no bot.
4. Configure logs para auditoria e debugging (ex.: canal Discord ou sistema de logging).

## 8. Testes e Validação

1. Utilize um servidor de testes para validar fluxos sem afetar utilizadores reais.
2. Teste cenários principais: nova candidatura, reprovação recente, aprovação escrita, reprovação escrita, aprovação entrevista, reprovação entrevista.
3. Verifique a correta atribuição de cargos e mensagens enviadas.
4. Confirme inserções na base de dados.

## 9. Monitorização e Manutenção

1. Configure alertas para falhas (PM2 logs, alertas Docker, etc.).
2. Revise periodicamente o ficheiro `.cfg` para atualizar parâmetros.
3. Atualize dependências e aplique patches de segurança.
4. Faça backups regulares da base de dados.

## 10. Troubleshooting

- **Bot offline**: verifique token e intents, logs do processo.
- **Falha na atribuição de cargos**: confirme permissões do bot e hierarquia dos cargos.
- **Mensagens privadas bloqueadas**: oriente utilizadores a permitir DMs de membros do servidor.
- **Erros na base de dados**: valide credenciais e migrações.

## 11. Próximos Passos

- Documentar endpoints API do backoffice.
- Definir formato exato do questionário e perguntas da entrevista.
- Integrar sistema de whitelist (se aplicável).

