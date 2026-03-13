# Resumo -- Arquitetura e História

**Instituto Federal Fluminense -- Campus Itaperuna**\
Disciplina: Arquitetura de Software\
Professor: Leonardo Solar

------------------------------------------------------------------------

# Introdução

A arquitetura de software define a **estrutura fundamental de um
sistema**, determinando como seus componentes são organizados, como se
comunicam e quais regras guiam seu desenvolvimento e evolução.

Um dos principais desafios da arquitetura é **dividir o sistema em
módulos menores**, cada um com responsabilidades bem definidas. Isso
torna o software mais fácil de entender, testar, manter e evoluir.

------------------------------------------------------------------------

# Arquitetura em Camadas

Uma forma comum de organizar sistemas é por **camadas**, separando
responsabilidades.

Principais camadas:

-   **Apresentação** -- interface com o usuário\
-   **Negócios** -- regras da aplicação\
-   **Persistência** -- acesso aos dados\
-   **Banco de Dados** -- armazenamento das informações

Fluxo correto:

Usuário → Apresentação → Negócios → Persistência → Banco de Dados

Quando a interface acessa diretamente o banco ocorre o **anti‑padrão
Architecture Sinkhole**, gerando alto acoplamento e dificultando testes
e manutenção.

------------------------------------------------------------------------

# Evolução da Arquitetura de Software

## Era do Mainframe

No início da computação, os sistemas eram centralizados em
**mainframes**.\
Todos os programas, dados e processamento estavam em uma única máquina.

Características:

-   Arquitetura monolítica
-   Forte dependência de hardware
-   Usuários acessavam por terminais simples

------------------------------------------------------------------------

## Modelo Cliente‑Servidor

Com o avanço das redes surgiu o modelo **Cliente‑Servidor**.

-   O cliente envia requisições
-   O servidor processa e responde

Esse modelo trouxe **maior flexibilidade e escalabilidade**.

------------------------------------------------------------------------

## Arquitetura em 2 Camadas (2‑Tier)

Estrutura:

Cliente (UI + Regras) ⇄ Banco de Dados

Problema principal:

Atualizações exigiam **instalar novas versões do software em cada
computador**, tornando a manutenção lenta e cara.

------------------------------------------------------------------------

## Arquitetura em 3 Camadas (3‑Tier)

Estrutura:

Cliente (UI)\
Servidor de Aplicação\
Banco de Dados

As **regras de negócio passaram para o servidor**, permitindo
atualizações centralizadas.

Benefícios:

-   Manutenção mais simples
-   Atualizações para todos os usuários ao mesmo tempo
-   Melhor organização da aplicação

------------------------------------------------------------------------

## Arquitetura em 4 Camadas (Web)

Estrutura:

Browser\
Servidor Web\
Servidor de Aplicação\
Banco de Dados

Nesse modelo a interface passou a ser acessada via **navegador**,
eliminando a necessidade de instalação de software no cliente.

Benefícios:

-   Atualizações centralizadas
-   Redução de custos
-   Maior flexibilidade

------------------------------------------------------------------------

# Estilos Arquiteturais vs Padrões Arquiteturais

## Estilos Arquiteturais

Definem a **estrutura geral do sistema**.

Exemplos:

-   Monolítico
-   Cliente‑Servidor
-   Arquitetura em Camadas
-   Microsserviços
-   Event‑Driven
-   Peer‑to‑Peer

------------------------------------------------------------------------

## Padrões Arquiteturais

São **soluções reutilizáveis** para organizar responsabilidades dentro
de um estilo arquitetural.

Exemplos:

-   MVC
-   MVVM
-   Hexagonal Architecture
-   Onion Architecture
-   Clean Architecture

------------------------------------------------------------------------

# MVC (Model‑View‑Controller)

Divide a aplicação em três partes:

-   **Model** -- manipulação de dados\
-   **View** -- interface com o usuário\
-   **Controller** -- controle das requisições

Fluxo:

Usuário → Controller → Model → Banco de Dados\
Controller → View → Usuário

Apesar de popular, pode gerar problemas em sistemas grandes como alto
acoplamento e dificuldade de testes.

------------------------------------------------------------------------

# Problemas em Arquiteturas Tradicionais

Com o crescimento dos sistemas surgem dificuldades:

-   Baixo reuso de código
-   Controle transacional complexo
-   Dificuldade de testes automatizados
-   Escalabilidade limitada
-   Conflitos entre equipes

Para resolver isso surgem conceitos importantes:

**Alta coesão** -- cada componente tem uma responsabilidade clara.\
**Baixo acoplamento** -- componentes são independentes.

------------------------------------------------------------------------

# Arquitetura em 4 Camadas Lógicas

Nova organização:

-   Apresentação
-   Aplicação
-   Domínio
-   Infraestrutura

Fluxo:

Usuário → Interface → Aplicação → Domínio → Infraestrutura

Essa separação melhora manutenção, organização e testes.

------------------------------------------------------------------------

# Princípios SOLID

Os princípios SOLID ajudam a criar sistemas mais flexíveis.

Exemplo:

**Single Responsibility Principle** -- cada classe deve ter apenas uma
responsabilidade.

Outro conceito importante é a **Inversão de Dependência**, onde o
domínio não depende da infraestrutura.

------------------------------------------------------------------------

# Arquitetura Hexagonal

Organiza o sistema em:

-   Núcleo (Domínio + Casos de Uso)
-   Portas (interfaces)
-   Adaptadores (implementações externas)

O objetivo é **proteger o núcleo da aplicação de mudanças
tecnológicas**.

------------------------------------------------------------------------

# Clean Architecture

Organiza o sistema em camadas concêntricas:

-   Entidades
-   Casos de Uso
-   Adaptadores
-   Frameworks e Infraestrutura

Regra principal:

**As dependências devem sempre apontar para o centro.**

Benefícios:

-   Maior testabilidade
-   Independência de frameworks
-   Melhor organização

------------------------------------------------------------------------

# Arquitetura de Produção

Para rodar um sistema real são usados componentes como:

-   Load Balancer
-   API Gateway
-   Backend Services
-   Cache
-   Fila de Mensagens
-   Banco de Dados
-   Object Storage

Esses componentes ajudam a garantir **desempenho, disponibilidade e
escalabilidade**.

------------------------------------------------------------------------

# Microserviços

Divide a aplicação em **serviços independentes**, cada um responsável
por um domínio específico.

Vantagens:

-   Escalabilidade independente
-   Deploy separado
-   Resiliência

Desafios:

-   Infraestrutura mais complexa
-   Comunicação entre serviços

------------------------------------------------------------------------

# Comunicação entre Serviços

## REST

Comunicação síncrona via HTTP.

## GraphQL

Permite solicitar apenas os dados necessários.

## Mensageria

Comunicação assíncrona com ferramentas como:

-   RabbitMQ
-   Kafka

Benefícios:

-   Desacoplamento
-   Resiliência
-   Escalabilidade

------------------------------------------------------------------------

# SOA (Service‑Oriented Architecture)

Arquitetura baseada em **serviços reutilizáveis**.

Usada principalmente em grandes empresas para integrar sistemas
diferentes.

------------------------------------------------------------------------

# CQRS

O padrão **Command Query Responsibility Segregation** separa:

-   **Commands** -- escrita de dados
-   **Queries** -- leitura de dados

Benefícios:

-   Melhor desempenho
-   Escalabilidade
-   Separação clara de responsabilidades

------------------------------------------------------------------------

# Conclusão

A arquitetura de software evoluiu para lidar com sistemas cada vez mais
complexos.

Boas arquiteturas buscam:

-   Alta coesão
-   Baixo acoplamento
-   Separação de responsabilidades
-   Escalabilidade
-   Testabilidade

A principal lição é que **arquitetura não depende apenas de
tecnologia**, mas de boas decisões de design que permitem que o software
evolua ao longo do tempo.
