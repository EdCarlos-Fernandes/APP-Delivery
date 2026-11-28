# BR Delivery

Plataforma de delivery para várias lojas ao mesmo tempo, desenvolvida como **trabalho freelance** em PHP e MySQL. Cada loja tem o próprio endereço (subdomínio), cardápio e painel. A plataforma tem ainda uma área de administração e outra para afiliados que revendem o sistema.

![Tela de login do painel](docs/login.png)

## O que o sistema faz

O sistema é dividido em cinco áreas, cada uma numa pasta.

### Loja do cliente (`app/estabelecimento`)
- Cardápio por categorias, página de produto e sacola de compras.
- Pedido por **entrega**, **retirada no balcão** ou outras modalidades, com páginas de pedidos em aberto e finalizados.
- Página de loja fechada ou desativada, de acordo com o horário de funcionamento.
- Instalável no celular como **PWA**, com manifest e service worker.

### Guia da cidade (`app/cidade`)
- Vitrine com as lojas de uma cidade, para explorar estabelecimentos e produtos.
- Sacola que funciona por AJAX, sem recarregar a página.

### Painel do lojista (`painel`)
- **Pedidos:** aceitar, editar, cancelar, concluir, marcar como disponível para retirada e imprimir.
- **Cardápio:** produtos, categorias e banners.
- **Vendas:** cupons de desconto, tabela de frete por região e horários de funcionamento.
- QR Code do cardápio, relatórios com versão para impressão e integração com impressora de pedidos.
- Contratação e troca de plano de assinatura.

### Administração (`administracao`)
- Cadastro de estabelecimentos, cidades, estados, segmentos e subdomínios.
- Planos, assinaturas e vouchers.
- Usuários, pedidos, produtos (com cópia de produtos entre lojas), banners e categorias.

### Afiliados (`afiliado`)
- O afiliado cadastra e gerencia as próprias lojas, com opções de ativar, bloquear e editar.
- Também gerencia os próprios planos, segmentos e vouchers.

### Rotinas do servidor
- `cron.php`: abre e fecha as lojas sozinho, de acordo com os agendamentos de cada uma.
- `api/`: ponto de integração usado por sistemas externos, protegido por token.
- `mp.php`: integração com a API do **Mercado Pago**. O sistema também aceita **PIX** e envia pedidos pelo **WhatsApp**.

## Tecnologias

| Camada | Tecnologias |
|---|---|
| Back-end | PHP, MySQL (mysqli) |
| Front-end | HTML, CSS, JavaScript, jQuery, Bootstrap |
| Pagamentos | Mercado Pago, PIX |
| Outros | PWA (manifest e service worker), cron, subdomínio por loja |

## Estrutura

```
administracao/   painel da administração da plataforma
afiliado/        painel dos afiliados
app/             loja do cliente (estabelecimento) e guia da cidade
app1/            variação do app do cliente
painel/          painel do lojista
painel1/         variação do painel do lojista
api/             integração externa
login/ esqueci/ novasenha/ comece/   acesso, recuperação de senha e cadastro de lojas
cron.php         agendamentos de abertura e fechamento
```

## Como rodar

Este repositório guarda o código das telas e das regras de negócio. O núcleo com a configuração e a conexão com o banco (`_core/_includes/config.php`) e o banco de dados **não estão aqui**, porque têm dados do servidor do cliente. Por isso o projeto não roda só clonando o repositório.

Para montar um ambiente próprio, você precisa de:
- PHP 7 ou mais novo, com as extensões mysqli e curl;
- MySQL ou MariaDB;
- Apache com subdomínio curinga (`*.seudominio`) apontando para a pasta do projeto;
- um `_core/_includes/config.php` que crie a conexão `$db_con` e defina as variáveis usadas pelo sistema, como o token do Mercado Pago e o token externo.

## Contexto

Projeto feito em 2023 como freelancer. Está também no meu portfólio: [devfernandes.com.br](https://devfernandes.com.br/#projetos).
