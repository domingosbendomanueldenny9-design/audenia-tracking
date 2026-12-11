# Audenia Tracking — registo e associação de equipamentos GPS

## Objectivo

Definir o procedimento seguro para a equipa Audenia associar um rastreador GPS a um veículo e à empresa correcta.

Este documento é uma especificação operacional. **Não significa que o formulário administrativo ou o servidor Traccar já estejam activos.**

## Regras de segurança

- Apenas um administrador autorizado da plataforma pode registar, alterar ou desactivar um equipamento.
- O cliente não pode escolher livremente o `company_id`, `vehicle_id` ou IMEI na base de dados.
- Não criar políticas RLS de INSERT/UPDATE para clientes em `gps_devices`.
- A chave `service_role` nunca pode aparecer no HTML, JavaScript do navegador ou repositório.
- Toda a operação administrativa deve validar a sessão autenticada e confirmar a presença do utilizador em `platform_admins` no servidor.
- O IMEI deve ser único e validado antes de gravar.
- Não registar equipamentos reais sem confirmação do proprietário e do veículo.

## Dados necessários

1. Empresa proprietária (seleccionada de empresas existentes).
2. Veículo pertencente à empresa seleccionada.
3. IMEI do equipamento (15 dígitos, quando aplicável; validar formatos específicos do fabricante).
4. Marca/modelo do equipamento, se conhecido.
5. Protocolo confirmado (por exemplo, GT06 apenas quando confirmado pelo fabricante).
6. Estado activo/inactivo.

## Fluxo administrativo pretendido

1. O administrador inicia sessão no painel.
2. O servidor valida a sessão e a autorização em `platform_admins`.
3. O administrador selecciona a empresa.
4. A aplicação carrega apenas veículos dessa empresa.
5. O administrador introduz o IMEI e os dados do equipamento.
6. A função de servidor valida:
   - utilizador autenticado e administrador autorizado;
   - empresa existente;
   - veículo existente e pertencente à empresa indicada;
   - IMEI com formato válido e sem associação duplicada;
   - protocolo dentro dos valores permitidos.
7. Só depois das validações, a função grava em `gps_devices`.
8. O painel apresenta confirmação e o estado inicial “A aguardar primeiro sinal”.

## Validações adicionais

- Bloquear associação do mesmo IMEI a dois veículos.
- Não aceitar um veículo de outra empresa.
- Não permitir que um utilizador normal invoque a operação administrativa.
- Registar quem efectuou a operação e quando, numa auditoria administrativa.
- Desactivar um equipamento sem apagar o histórico de posições.
- Não marcar um equipamento como “Online” apenas por ter sido registado; só actualizar esse estado após comunicação real.

## Estado técnico conhecido

- A tabela `gps_devices` existe e contém `company_id`, `vehicle_id`, `imei`, `model`, `protocol`, `is_active` e `last_seen_at`.
- Não existe política de INSERT para clientes em `gps_devices`; esta restrição deve ser mantida.
- A função `traccar-sync` está publicada, versão 2, mas depende de um servidor Traccar e de segredos configurados.
- Não há servidor Traccar activo nem equipamento GPS funcional confirmado para um teste ponta-a-ponta.
- O GPS C32 usado no teste foi declarado avariado.
- Não foi contratado alojamento e nenhum custo deve ser assumido sem autorização expressa.

## Critérios para considerar o registo pronto

- Endpoint administrativo implementado e protegido no servidor.
- Testes negativos comprovam que clientes comuns recebem acesso negado.
- Testes comprovam que não é possível associar veículo a empresa diferente.
- Testes comprovam que IMEI duplicado é rejeitado.
- Auditoria administrativa regista autor e data.
- Teste de integração com Traccar e um GPS funcional concluído.
