# Audenia Tracking

Plataforma independente de rastreamento e gestão de frotas da Audenia.

## Repositório e páginas
- Aplicação principal: `index.html`
- Administração: `admin.html`
- Página de teste GPS: `teste-gps.html`
- Painel anterior (arquivo histórico): `painel-anterior.html`

## Base de dados
- Projeto Supabase: **Audenia Tracking**
- Referência: `ykseorzdpqvivnlgydeh`
- Este projeto contém dados de empresas, veículos, equipamentos GPS, posições, planos, mensalidades, pagamentos e manutenção.

## Limites do projeto
Este repositório não contém o site institucional, a formação, a área comercial ou a gestão financeira das inscrições da Audenia Soluções Auto.

Não copiar chaves, URLs, tabelas ou ficheiros do projeto Audenia Soluções Auto para este repositório. A chave publicável existente no frontend é apenas uma chave de cliente; a segurança depende das políticas RLS e das funções protegidas no servidor.

## Verificações antes de publicar
1. Confirmar que a aplicação e o painel usam o Supabase **Audenia Tracking**.
2. Testar login e permissões administrativas.
3. Testar com um veículo e equipamento reais autorizados.
4. Não criar posições GPS, clientes, pagamentos ou avarias fictícias em produção.
5. Confirmar que o rastreamento em tempo real só é anunciado como funcional quando o servidor receber posições reais.
