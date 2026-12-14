# Modelo de arquitetura — AlEx Grid em produção

> Atualizado em 14/12/2026. Este documento descreve **como o sistema está
> publicado e operando hoje**, não uma arquitetura futura. O AlEx Grid é um
> produto independente: sua documentação trata somente da plataforma, dos
> lojistas e das integrações de delivery.

## Visão geral

O AlEx Grid é uma plataforma **multi-delivery e multi-tenant**: um único
sistema atende vários comércios e filiais, unificando cardápio, pedidos e
atendimento das plataformas de delivery que cada lojista já possui.

- **Produção:** https://alex-grid.pages.dev
- **Demonstração pública (dados fictícios):**
  https://asizaguirre.github.io/alex-grid-demo/
- **Modelo de integração:** existe **uma aplicação central do AlEx Grid por
  plataforma parceira**, configurada uma única vez pelo administrador do
  sistema. O lojista **não cria aplicação, não vê credenciais técnicas e
  não digita IDs**: ele se autentica como já faz no aplicativo do parceiro
  e autoriza a própria loja. As contas e assinaturas nas plataformas de
  delivery continuam sendo do contratante.

## Diagrama da produção atual

```mermaid
flowchart TB
    subgraph Pessoas["Quem usa"]
        Lojista["Lojista / filial<br/>(painel)"]
        Cliente["Cliente final<br/>(cardápio público)"]
        Admin["Administrador AlEx Grid<br/>(aprova acessos e configura<br/>integrações centrais)"]
    end

    subgraph Borda["Borda — Cloudflare"]
        Pages["Cloudflare Pages<br/>Frontend React + Vite + TypeScript (PWA)<br/>alex-grid.pages.dev"]
        Edge["Cloudflare Worker — gateway de borda<br/>proxy /api e /actuator, cache do<br/>cardápio público, retry de webhooks,<br/>keep-alive em horário comercial"]
    end

    subgraph Backend["Backend — Render (Docker)"]
        API["API Spring Boot (Java)<br/>multi-tenant, JWT, Google Identity,<br/>PIN de filial, back-conf assinado"]
        N8N["n8n (serviço separado)<br/>comportamento dos agentes:<br/>atendimento, pedidos, vendas, operação"]
    end

    subgraph Dados["Dados e IA"]
        DB[("Neon PostgreSQL — São Paulo<br/>dados dos tenants + pgvector (RAG)<br/>migrations Flyway")]
        LLM["Groq API<br/>LLM online (atendente IA,<br/>ajuda AIia, agentes)"]
    end

    subgraph Parceiros["Plataformas de delivery (conta do lojista)"]
        IFood["iFood<br/>autorização por código<br/>no Portal do Parceiro"]
        Uber["Uber Eats<br/>autorização OAuth da loja<br/>(produção aguardando aprovação Uber)"]
        Outros["Rappi · 99Food · Keeta<br/>autorização da loja conforme<br/>credenciamento oficial de cada uma"]
    end

    Lojista --> Pages
    Cliente --> Pages
    Admin --> Pages
    Pages --> Edge
    Edge --> API
    API --> DB
    API --> LLM
    API <--> N8N
    API <-->|"aplicação central AlEx Grid"| IFood
    API <-->|"aplicação central AlEx Grid"| Uber
    API <-->|"aplicação central AlEx Grid"| Outros
    Parceiros -->|"webhooks de pedidos"| Edge
```

## Componentes em produção

| Camada | Onde roda hoje | Papel |
|---|---|---|
| Frontend | Cloudflare Pages | Painel do lojista, cardápio público, menu com atendente IA, administração. Build estático React/Vite/TypeScript, publicado a cada push na `main`. |
| Gateway de borda | Cloudflare Worker | Ponto único de entrada da API: proxy com retry enquanto o backend acorda, cache de 60s do cardápio público, recebimento de webhooks com nova tentativa e keep-alive em horário comercial. |
| API | Render (container Docker) | Spring Boot multi-tenant: autenticação Google + JWT, aprovação de negócios pelo admin, cardápio unificado, pedidos (Kanban), produção/estoque, agentes, integrações centrais e webhooks dos parceiros. |
| Banco de dados | Neon PostgreSQL (São Paulo) | Dados de todos os tenants e filiais, credenciais de integração cifradas, e vetores do RAG via **pgvector**. Schema versionado com Flyway. |
| IA | Groq API | LLM online do atendente do cardápio público, da ajuda AIia e dos agentes. Na instalação dedicada, o mesmo papel pode ser feito por LLM local (Ollama). |
| Agentes/automação | n8n (serviço separado no Render, banco próprio no Neon) | O comportamento dos agentes que interagem com pessoas vive em workflows do n8n, sincronizados a partir da configuração feita no AlEx Grid. |
| Demonstração | GitHub Pages | Mesmo frontend em modo demo, com dados fictícios e sem backend — é a vitrine comercial, separada da produção. |

## Fluxos principais

### 1. Acesso e aprovação
1. O lojista entra com Google e solicita acesso informando o negócio e um PIN.
2. O administrador aprova a solicitação no painel Admin.
3. O sistema emite o arquivo **back-conf** assinado (Ed25519); o lojista o
   importa com a chave de ativação e o painel da loja é liberado.

### 2. Conectar uma plataforma de delivery
1. O administrador configura **uma vez** a aplicação central do AlEx Grid de
   cada parceiro (Admin → Integrações centrais; segredos cifrados, nunca
   exibidos de volta).
2. O lojista abre “Conectar {parceiro}” e segue o passo a passo daquele
   parceiro: no iFood, digita no Portal do Parceiro o código de ativação
   gerado pelo AlEx; no Uber Eats, autentica a loja em janela própria
   (login forçado, sem reaproveitar quem está logado no navegador).
3. A loja é localizada e vinculada automaticamente — o lojista não digita
   ID de loja nem credencial de desenvolvedor.
4. Se o lojista ainda não tem conta naquele parceiro, o sistema informa e
   oferece abrir a página oficial de cadastro do parceiro; depois do
   cadastro, ele volta e só autoriza.

### 3. Pedidos
Os parceiros enviam eventos por **webhook** para o gateway de borda, que
entrega à API com nova tentativa em caso de indisponibilidade momentânea.
A API valida a assinatura do parceiro, deduplica o evento, grava o pedido
do tenant correspondente e o pedido aparece no Kanban do lojista.

### 4. Cardápio público e atendente IA
Cada loja publicada tem um link público próprio. O cliente navega no
cardápio e conversa com o atendente IA, que responde com base no catálogo
real da loja (RAG sobre pgvector + LLM). Respostas públicas são servidas
com cache na borda.

### 5. Agentes
Agentes configurados no painel (atendimento, pedidos, vendas, operação)
têm seu comportamento salvo nos workflows do n8n. Editar um agente no
AlEx Grid sincroniza o workflow correspondente; o n8n executa as
automações e responde pelos webhooks dos agentes.

## Segurança

- Credenciais das aplicações centrais e dos tenants ficam **cifradas no
  banco** (AES-256-GCM) e nunca são exibidas de volta na interface — o
  Admin mostra apenas identificador mascarado e ambiente
  (produção/desenvolvimento).
- Back-conf assinado com **Ed25519** e verificado no navegador antes da
  importação; PIN protege a entrega das credenciais ao lojista aprovado.
- Webhooks de parceiros têm assinatura verificada (HMAC) antes de
  qualquer processamento.
- O lojista só enxerga as próprias lojas: a lista de lojas de um parceiro
  contém apenas as que autorizaram a aplicação central do AlEx Grid.

## Estado das integrações

| Parceiro | Estado em produção |
|---|---|
| iFood | Integração ativa pela aplicação central; loja de teste vinculada automaticamente e Online. |
| Uber Eats | Aplicação central e webhooks configurados; conexão de loja real aguarda a Uber conceder o acesso de produção. |
| Rappi, 99Food, Keeta | Telas de conexão, cadastro oficial e passo a passo prontos; sincronização automática depende do credenciamento oficial de integrador de cada plataforma. |

## Evolução sem reescrever

A mesma base roda em três formatos, trocando só configuração
(ver [`ARQUITETURA_PUBLICACAO.md`](./ARQUITETURA_PUBLICACAO.md)):

1. **Demonstração estática** — vitrine pública com dados fictícios.
2. **Produção leve** — o modelo descrito acima, em operação hoje.
3. **Produção dedicada** — stack completa em servidor próprio
   (Docker Compose: frontend, API, PostgreSQL, Elasticsearch, Ollama
   local, n8n e HTTPS automático), para clientes com volume ou IA local.

O crescimento é feito por provedor e por arquitetura (borda, filas,
servidor dedicado quando um cliente pagante justificar), nunca
multiplicando contas gratuitas.
