# 🗄️ Modelagem de Dados Distribuída (Database per Service)

A arquitetura de dados deste projeto segue o padrão **Database per Service**, onde cada microserviço é dono exclusivo do seu próprio banco de dados (ou schema). 

Para manter a consistência e o desacoplamento, não existem Chaves Estrangeiras (Foreign Keys) físicas entre tabelas de serviços diferentes. A comunicação e o relacionamento entre os domínios ocorrem através de **Referências Lógicas (IDs)** trafegadas de forma assíncrona via mensageria (RabbitMQ).

## 🗺️ Diagrama de Entidade-Relacionamento (Contextos Delimitados)
```mermaid
classDiagram
    direction TB

    namespace Customer_Service {
        class Cliente {
            +String id_cliente [PK]
            +String nome
            +String email
            +String telefone
            +Date data_cadastro
        }
    }

    namespace Inventory_Service {
        class Produto {
            +String sku [PK]
            +String nome
            +String categoria
            +Double preco_base
            +Int quantidade_estoque
        }
        class Reserva_Estoque {
            +String id_reserva [PK]
            +String id_pedido [Ref Lógica]
            +String sku [FK]
            +Int quantidade_reservada
            +String status_reserva
        }
    }

    namespace Order_Service {
        class Pedido {
            +String id_pedido [PK]
            +String id_cliente [Ref Lógica]
            +String status_pedido
            +Double valor_total
            +Date data_criacao
        }
        class Item_Pedido {
            +String id_item_pedido [PK]
            +String id_pedido [FK]
            +String sku [Ref Lógica]
            +Int quantidade
            +Double preco_unitario
        }
    }

    namespace AntiFraud_Service {
        class Analise_Risco {
            +String id_analise [PK]
            +String id_pedido [Ref Lógica]
            +Double score_risco
            +String parecer_ia
            +String status_analise
        }
    }

    namespace Payment_Service {
        class Transacao_Pagamento {
            +String id_transacao [PK]
            +String id_pedido [Ref Lógica]
            +String metodo_pagamento
            +Double valor_processado
            +String status_pagamento
        }
    }

    namespace Notification_Service {
        class Registro_Notificacao {
            +String id_notificacao [PK]
            +String id_cliente [Ref Lógica]
            +String id_pedido [Ref Lógica]
            +String tipo_mensagem
            +String status_envio
        }
    }

    %% Relacionamentos Físicos (Mesmo Banco)
    Pedido "1" -- "*" Item_Pedido : possui
    Produto "1" -- "*" Reserva_Estoque : possui

    %% Relacionamentos Lógicos (Via Mensageria)
    Cliente "1" .. "*" Pedido : id_cliente
    Produto "1" .. "*" Item_Pedido : sku
    Pedido "1" .. "1" Analise_Risco : id_pedido
    Pedido "1" .. "1" Transacao_Pagamento : id_pedido
    Pedido "1" .. "1" Registro_Notificacao : id_pedido
    Pedido "1" .. "*" Reserva_Estoque : id_pedido