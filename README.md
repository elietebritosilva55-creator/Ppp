Minha Marmitaria — Plataforma de Pedidos Online
Plataforma completa e funcional de pedidos online para marmitarias, construída em arquivo único (index.html com React + Tailwind CSS) integrada em tempo real ao Supabase (Banco de Dados PostgreSQL, Autenticação e Realtime) e ao PayPal (Pagamentos Online).
✨ Funcionalidades
Para o Cliente
Vitrine & Tamanhos: Escolha do tamanho da marmita (G, GG, EX GG) com limite dinâmico de proteínas.
Montador Passo a Passo: Seleção interativa de proteínas, acompanhamentos, sobremesas e bebidas.
Pagamento Online Real: Checkout integrado ao PayPal (com confirmação automática no painel da cozinha) e PIX (com QR Code e Copia e Cola).
Acompanhamento em Tempo Real: Barra de progresso atualizada instantaneamente (Aguardando pagamento → Em preparo → Saiu para entrega → Entregue).
Para o Administrador (Painel da Cozinha)
Visão Geral (KPIs): Faturamento confirmado, pedidos recebidos, entregas concluídas, ticket médio e gráfico dos últimos 7 dias.
Gestão de Pedidos & Pedido Manual: Confirmação de pagamento PIX, avanço de status, registro de pedidos de balcão/WhatsApp e impressão de notinha térmica (80mm).
Controle de Cardápio: Edição de preços, limite de proteínas por tamanho, adição/remoção de itens e botão rápido para marcar itens como Esgotado.
Configurações da Loja: Abrir/fechar loja, taxa de entrega, chave PIX, Client ID do PayPal e alteração de senha.
🚀 Como Configurar e Publicar
1. Configurar o Banco de Dados no Supabase
1. Crie uma conta gratuita no Supabase e crie um novo projeto.
2. No menu lateral, abra o SQL Editor, clique em New query, cole todo o script SQL de criação das tabelas (store_settings, marmita_sizes, menu_items, profiles, orders) e clique em Run.
3. Vá em Project Settings > API e copie:
Project URL
anon public key
2. Criar seu Usuário Administrador
