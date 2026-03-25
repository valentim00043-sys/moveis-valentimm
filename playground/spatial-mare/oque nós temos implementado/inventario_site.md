# Inventário Completo: Móveis Valentim

Este documento detalha todas as funcionalidades, páginas e sistemas implementados no projeto Móveis Valentim.

## 📱 Área do Cliente (Site Público)

### 1. Sistema de Onboarding e Login
- **Identificação Personalizada**: Coleta de nome, e-mail (opcional), cidade (opcional) e foto de perfil.
- **Compressão de Imagem**: Fotos de perfil são comprimidas automaticamente antes de serem salvas.
- **Acesso como Visitante**: Permite navegar sem identificação prévia.
- **Sessão Persistente**: Mantém o usuário logado entre visitas usando `localStorage`.

### 2. Catálogo de Produtos
- **Vitrine Dinâmica**: Listagem de móveis com suporte a imagens e vídeos.
- **Destaques (Mais Vendidos)**: Seção automática para produtos marcados como "Best Seller".
- **Filtros por Categoria**: Navegação intuitiva com botões de filtro.
- **Suporte a Mídia**: Integração com vídeos do YouTube (Embed) e vídeos diretos (MP4).

### 3. Detalhes do Produto (Modal)
- **Informações Completas**: Descrição técnica, preços e tags.
- **Desconto Adicional**: Cálculo automático de 5% de desconto para pagamentos via PIX.
- **Configuração Sob Medida**: Campos para largura e altura/profundidade personalizadas.
- **Seleção de Pagamento**: Escolha da forma de pagamento antes de finalizar o pedido (PIX, Cartão, PayPal, etc.).
- **Sugestões Inteligentes**: Exibição de produtos relacionados da mesma categoria.

### 4. Sistema de Pedidos
- **Pedido via WhatsApp**: Gera um link direto com texto formatado contendo detalhes do produto, medidas e forma de pagamento.
- **Pedido via Site (Chat Interno)**: Envia o pedido diretamente para o chat da plataforma.

### 5. Chat Estilo WhatsApp
- **Widget Flutuante**: Widget arrastável na tela com memória de posição.
- **Histórico Persistente**: Armazena todas as mensagens no navegador do cliente.
- **Múltiplas Mídias**: Envio e recebimento de Texto, Imagens, Vídeos e Áudios.
- **Gravador de Áudio**: Interface para gravação de voz (Push-to-Talk).
- **Menu de Contexto**: Opções de copiar, encaminhar para WhatsApp e excluir mensagens.

### 6. Outros Componentes
- **Avaliações**: Seção de depoimentos de clientes reais.
- **Galeria "Na Casa do Cliente"**: Fotos reais enviadas por compradores.
- **Mapa e Localização**: Integração com Google Maps e endereço configurável.
- **Barra de Promoções**: Banner no topo para avisos e frete grátis.

---

## 🔐 Painel Administrativo (`admin.html`)

### 1. Segurança e Acesso
- **Senha Mestra**: Proteção por senha ("sacodejujubas").
- **Barra de Admin no Site**: Atalho rápido visível apenas para o administrador logado.

### 2. Gestão de Inventário
- **Controle Total**: Adição, edição e exclusão de produtos do catálogo.
- **Upload de Mídia**: Suporte para upload de arquivos locais ou inserção via URL.
- **Destaques**: Marcar produtos para aparecerem na seção de "Mais Vendidos".

### 3. Gestão de Conteúdo
- **Gerenciador de Avaliações**: Criar depoimentos fakes ou reais para prova social.
- **Gerenciador de Galeria**: Adicionar fotos reais de entregas com legendas.

### 4. Central de Mensagens (SAC)
- **Painel de Conversas**: Lista de todos os clientes que iniciaram contato.
- **Chat em Tempo Real**: Respostas instantâneas com suporte a anexos e áudio.
- **Notificações**: Emblemas (badges) de mensagens não lidas.

### 5. Configurações Globais
- **WhatsApp**: Alteração do número de contato oficial.
- **Identidade**: Alteração da frase do banner promocional.
- **Localização**: Atualização do endereço físico e do mapa no site.
- **Filtros de Visibilidade**: Ativar ou desativar categorias inteiras do catálogo.

---

## ⚙️ Tecnologias e Armazenamento
- **Frontend**: HTML5, CSS3 (Vanilla), JavaScript (ES6+).
- **Ícones**: Font Awesome 6.
- **Banco de Dados**: `localStorage` do navegador (sem necessidade de backend externo para dados básicos).
- **Mídia**: Base64 para imagens/áudios locais e URLs externas para vídeos pesados.
