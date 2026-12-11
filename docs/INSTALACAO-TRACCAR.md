# Audenia Tracking — preparação do servidor GPS

Este documento prepara a instalação futura do Traccar. **Não contém credenciais nem cria custos.**

## Arquitectura

1. O rastreador GPS comunica pela rede móvel com o servidor Traccar.
2. O Traccar recebe e interpreta o protocolo do equipamento.
3. A função Supabase `traccar-sync` consulta a API do Traccar e grava posições em `gps_positions`.
4. O painel Audenia Tracking apresenta apenas os dados autorizados da empresa.

## Compatibilidade do equipamento

A lista oficial do Traccar identifica o **Cantrack C32** como protocolo **GT06**, porta padrão **TCP 5023**. Esta indicação é uma referência para configuração futura; o equipamento de teste do projecto está avariado e não foi testado nesta instalação.

Antes de ligar qualquer novo GPS, confirmar o protocolo e a porta exactos no manual/fornecedor. Não presumir que todos os clones GT06 usam a mesma configuração.

## Requisitos previstos

- VPS Ubuntu LTS com endereço IP público estável.
- Docker Engine e Docker Compose.
- Traccar com base de dados persistente (MySQL para uma instalação pequena).
- Domínio ou subdomínio e HTTPS para a interface/API.
- Firewall: abrir apenas as portas realmente necessárias. Para um equipamento confirmado GT06, avaliar TCP 5023; não abrir intervalos inteiros sem necessidade.
- Porta administrativa 8082 não deve ficar exposta publicamente sem HTTPS e controlos de acesso.

## Instalação oficial de referência

A documentação oficial do Traccar recomenda Docker Compose e disponibiliza um ficheiro Compose com Traccar + MySQL. Quando existir VPS, seguir a versão actual da documentação:

- https://www.traccar.org/install-vps/
- https://www.traccar.org/docker/
- https://www.traccar.org/secure-connection/

Comandos-base indicados pela documentação oficial (executar apenas no VPS Ubuntu, depois de contratado e preparado):

```bash
curl -fsSL https://get.docker.com | sh
mkdir -p /opt/traccar/data /opt/traccar/logs
curl -o /opt/traccar/compose.yaml https://raw.githubusercontent.com/traccar/traccar/master/docker/compose/traccar-mysql.yaml
cd /opt/traccar
docker compose up -d
```

A instalação inicial acima ainda precisa de firewall, HTTPS, passwords fortes, cópias de segurança e validação de acesso antes de produção. Não usar a configuração inicial HTTP como serviço público final.

## Segredos — nunca colocar no GitHub nem no navegador

Configurar apenas no ambiente seguro da função Supabase, quando o servidor existir:

- `TRACCAR_URL`: URL HTTPS da API Traccar.
- `TRACCAR_TOKEN`: token de API dedicado, com acesso mínimo necessário.
- `SUPABASE_URL` e chave de serviço: manter exclusivamente no ambiente da função Edge.

Nunca publicar tokens, passwords, chaves Supabase ou ficheiros `.env`. Não colocar a chave service_role em `index.html`.

## Testes obrigatórios antes de clientes reais

1. Confirmar que o Traccar está activo e que a base de dados persiste após reinício.
2. Confirmar HTTPS e firewall.
3. Adicionar um GPS de teste compatível e confirmar que aparece no Traccar.
4. Confirmar que a função `traccar-sync` autentica e importa posições sem duplicar registos.
5. Confirmar que cada empresa só vê os seus próprios veículos e posições.
6. Testar perda de rede, dados antigos, velocidade inválida e reinício do servidor.
7. Só depois activar o serviço para clientes.

## Estado actual

- Painel e tabelas GPS preparados no Supabase.
- Função `traccar-sync` publicada (versão 2), mas integração ponta-a-ponta ainda não comprovada.
- Não existe VPS Traccar contratado/configurado neste momento.
- Não há GPS funcional disponível para teste físico.
- Nenhum custo foi assumido.
