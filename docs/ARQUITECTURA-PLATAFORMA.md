# AUDENIA TRACKING — Arquitectura da Plataforma

**Estado:** plano técnico de evolução  
**Objectivo:** construir uma plataforma profissional de gestão de frotas e rastreamento GPS, segura, escalável e adequada à realidade operacional em Angola.

## 1. Princípios do produto

1. Segurança por função: cada utilizador só acede às empresas, veículos e operações que lhe pertencem.
2. Histórico preservado: substituir ou desactivar um GPS nunca apaga posições nem eventos históricos.
3. Sem dados fictícios: demonstrações e testes usam ambiente/dados claramente identificados.
4. Custos controlados: não contratar VPS, serviços pagos ou subscrições sem autorização expressa.
5. Estado honesto: a plataforma só anuncia rastreamento operacional depois de existir servidor Traccar, integração configurada e teste com equipamento real.

## 2. Módulos da plataforma

### A. Painel geral
- Resumo de veículos, dispositivos, alertas e estado das subscrições.
- Actividade recente e avisos operacionais.
- Indicadores calculados apenas a partir de dados reais.

### B. Empresas e utilizadores
- Empresas, membros, convites e funções.
- Funções previstas: administrador da plataforma, proprietário da empresa, administrador da empresa, operador e consulta.
- Isolamento de dados entre empresas (multi-tenant).

### C. Gestão de frota
- Veículos, matrícula, marca/modelo e dados administrativos.
- Associação à empresa e estado operacional.
- Histórico de alterações relevantes.

### D. Equipamentos GPS
- Inventário de dispositivos, IMEI, modelo, protocolo e estado.
- Estados propostos: em preparação, activo, sem comunicação, desactivado e substituído.
- Um veículo pode ter vários dispositivos ao longo do tempo, mas no máximo um vínculo activo de rastreamento de cada vez.
- Substituição fecha o vínculo anterior e cria outro; não elimina o dispositivo nem o histórico.
- IMEI deve ser mascarado nas vistas de utilizadores que não necessitem do valor completo.

### E. Mapa e histórico
- Última posição válida por veículo, com hora da última comunicação.
- Histórico por período, trajectos, velocidade e eventos.
- Distinguir claramente “sem sinal”, “posição antiga” e “veículo parado”.
- Nunca inventar coordenadas ou apresentar uma posição antiga como actual.

### F. Alertas e eventos
- Ignição, movimento, excesso de velocidade, perda/retorno de comunicação e outros eventos suportados pelo equipamento.
- Regras configuráveis por empresa, com registo de origem e hora.
- Alertas só serão activados quando a fonte de dados os suportar e forem testados.

### G. Planos, pagamentos e suporte
- Planos, subscrições, pagamentos pendentes e revisão administrativa.
- Histórico de decisões administrativas.
- Não activar uma subscrição apenas porque o cliente submeteu um comprovativo.

### H. Administração e auditoria
- Gestão restrita a administradores autorizados.
- Registo de quem fez cada operação, quando, em que registo e qual foi o resultado.
- Operações sensíveis protegidas no servidor, nunca apenas por esconder botões no navegador.

## 3. Evolução recomendada do modelo de dados GPS

O modelo actual tem `gps_devices` com `vehicle_id` obrigatório e único. Isso limita cada veículo a um único registo de dispositivo ao longo do tempo. A evolução deve separar:

- **Dispositivo:** identidade física e técnica do GPS (IMEI único, modelo, protocolo e estado).
- **Vínculo dispositivo-veículo:** qual dispositivo esteve instalado em qual veículo, com início e fim de validade.
- **Posição:** registo imutável de localização associado ao dispositivo e ao veículo no momento da recepção.
- **Evento:** registo imutável de eventos recebidos.
- **Auditoria:** operações administrativas, substituições, activa/desactivações e respectivas justificações.

### Regras essenciais
- Não apagar nem reescrever posições antigas durante uma substituição.
- Não reutilizar o mesmo IMEI para dois dispositivos.
- Impedir dois vínculos activos simultâneos para o mesmo veículo.
- Guardar datas de início/fim dos vínculos e motivo da alteração.
- Definir cuidadosamente a política de retenção e acesso ao histórico.
- Fazer migração compatível com os dados existentes, com verificação antes e depois.

**Atenção:** esta secção é uma proposta. Ainda não altera o esquema da base de dados. A migração só deve ser aplicada depois de rever todas as funções, consultas, chaves estrangeiras e políticas RLS que usam `gps_devices.vehicle_id`.

## 4. Segurança

- RLS activa nas tabelas expostas.
- Verificação de pertença à empresa em todas as operações de cliente.
- Administração da plataforma validada no servidor através de `platform_admins`.
- Chaves secretas e service role apenas no ambiente seguro das Edge Functions.
- Não conceder INSERT/UPDATE directo de dispositivos GPS aos clientes.
- Validar entradas, limitar operações e manter registos de auditoria.
- Não colocar credenciais, tokens ou dados pessoais em commits/documentação pública.

## 5. Arquitectura de rastreamento

`Equipamento GPS → Servidor Traccar → Edge Function de sincronização → Supabase → API segura → Painel e mapa`

O site estático no GitHub Pages apresenta a aplicação, mas não substitui um servidor GPS sempre ligado. A integração real depende de um servidor Traccar acessível, segredos configurados e teste com equipamento compatível. O C32 anteriormente testado foi considerado avariado e não deve ser usado como dispositivo operacional.

## 6. Etapas de implementação

1. Confirmar a publicação e validar o painel actual.
2. Implementar inventário administrativo de GPS em modo de leitura.
3. Desenhar e rever a migração de dispositivos e vínculos históricos.
4. Implementar auditoria e operações seguras de desactivar/reactivar/substituir.
5. Melhorar painel de frota, mapa, histórico e alertas.
6. Preparar Traccar e integração quando houver infraestrutura e autorização de custos.
7. Testar com um equipamento funcional e dados reais autorizados.
8. Fazer revisão de segurança, desempenho, acessibilidade e experiência móvel antes de convidar clientes.

## 7. Critérios de qualidade

- Funciona em ecrãs móveis e desktop.
- Navegação clara e consistente em português.
- Estados vazios e erros explicados sem mensagens técnicas confusas.
- Indicadores com origem e hora actualizadas.
- Nenhum dado de uma empresa visível a outra.
- Nenhuma acção destrutiva sem confirmação e auditoria.
- Sem promessa de rastreamento em tempo real antes da validação ponta a ponta.

---
Documento de arquitectura. Não representa confirmação de que o rastreamento GPS já esteja operacional.
