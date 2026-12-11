# Auditoria da integração GPS — Audenia Tracking

Verificação técnica realizada em 11 de Dezembro de 2026. Esta auditoria foi apenas de leitura; não alterou dados, permissões ou credenciais.

## Resultado

- Edge Function `traccar-sync`: ACTIVE, versão 2.
- A função exige `AUDENIA_SYNC_SECRET` no cabeçalho Bearer para autorizar a sincronização.
- Também exige `TRACCAR_URL` e `TRACCAR_TOKEN`.
- Usa `SUPABASE_URL` e a chave de serviço apenas no ambiente da Edge Function; nunca no navegador.
- Consulta os dispositivos Traccar e as posições, relaciona o `uniqueId` do Traccar ao IMEI registado em `gps_devices`, e só importa veículos com dispositivo activo e subscrição activa/não expirada.
- Detecta posições já importadas pelo `traccar_position_id`, com alternativa por IMEI e data.
- Converte velocidade de nós para km/h (factor 1,852), valida latitude/longitude e grava em `gps_positions`.

## Verificações da base de dados

As tabelas `gps_devices`, `gps_positions`, `gps_events` e `vehicle_subscriptions` têm Row Level Security (RLS) activado.

As políticas consultadas limitam a leitura de dispositivos e posições aos membros da empresa correspondente e a veículos com subscrição activa e dentro da validade. A tabela de subscrições permite leitura a membros da empresa e administradores da plataforma; a gestão está limitada a administradores da plataforma.

Restrições verificadas:
- IMEI único em `gps_devices`.
- Um dispositivo por veículo em `gps_devices`.
- Relações de dispositivo/posição com empresa e veículo.
- Limites válidos de latitude, longitude e velocidade não negativa.

## Estado dos dados na verificação

| Tabela | Registos |
|---|---:|
| gps_devices | 0 |
| gps_positions | 0 |
| gps_events | 0 |
| vehicle_subscriptions | 0 |

## O que ainda impede o teste ponta-a-ponta

1. Não foi confirmado um servidor Traccar instalado e acessível.
2. Não foi possível confirmar que os segredos `AUDENIA_SYNC_SECRET`, `TRACCAR_URL` e `TRACCAR_TOKEN` estão configurados no projecto. Não os inventar nem colocar no GitHub.
3. Não há dispositivo GPS funcional registado para o teste.
4. Não há subscrições activas registadas neste momento.
5. Portanto, a função está publicada, mas a importação real de posições ainda não foi demonstrada.

## Plano de validação quando houver servidor e GPS

1. Criar o utilizador técnico dedicado no Traccar e gerar um token com permissões mínimas.
2. Guardar os três segredos necessários no gestor de segredos das Edge Functions.
3. Criar o dispositivo no Traccar com o IMEI exacto do equipamento.
4. Registar o mesmo IMEI em `gps_devices`, associado ao veículo e empresa correctos.
5. Confirmar subscrição activa e dentro da validade.
6. Executar sincronização autenticada e confirmar contagens de importação.
7. Repetir a sincronização e confirmar que não duplica posições.
8. Testar isolamento entre empresas e expiração de subscrição.

## Conclusão

A estrutura da função e as protecções RLS estão alinhadas com o fluxo previsto. Não se deve declarar o rastreamento operacional até concluir o teste ponta-a-ponta com servidor Traccar, segredos configurados, subscrição válida e GPS funcional.
