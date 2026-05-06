# 🏗️ Arquitetura do Projeto (Order Service)

A estrutura de pacotes destes microserviços segue uma abordagem pragmática baseada em **Domain-Driven Design (DDD)** e princípios de **Clean Architecture**. O objetivo principal é isolar a regra de negócio das tecnologias de infraestrutura (como RabbitMQ e Spring Web).

## 📂 Árvore de Diretórios
```text
atividades.kaik.order
├── api                 # 🌐 Porta de Entrada Síncrona (REST)
│   ├── controller      # Recebe as requisições HTTP da sua CLI/Frontend
│   └── dto             # Classes apenas para trafegar dados (Request/Response)
│
├── application         # ⚙️ Orquestração (Use Cases)
│   └── service         # Contém a lógica de negócio principal. Chama o banco e os eventos.
│
├── domain              # ❤️ O Coração do Negócio (Isolado)
│   ├── model           # Entidades (ex: Pedido, ItemPedido)
│   ├── enums           # Enumeradores (ex: StatusPedido)
│   ├── exception       # Exceções de negócio (ex: PedidoNaoEncontradoException)
│   └── repository      # Apenas as INTERFACES que ditam os contratos do banco
│
└── infrastructure      # 🔌 O Mundo Externo (Adapters)
    ├── persistence     # Implementações dos repositórios (Spring Data JPA)
    ├── messaging       # Comunicação assíncrona (RabbitMQ)
    │   ├── publisher   # Classes que enviam os eventos para as exchanges
    │   └── listener    # Classes que escutam as filas
    └── config          # Configurações gerais (Beans, Swagger, RabbitMQ Config, etc.)