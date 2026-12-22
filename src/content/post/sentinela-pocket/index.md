---
title: "Sentinela Pocket: um segundo cérebro em mapa pixel"
description: "Assistente pessoal para trabalho, estudo e vida: captura em linguagem natural vira tarefas, projetos, ideias e notas em pins num mapa — HTML/CSS/JS puros, Supabase com RLS e gamificação, sem build e sem custo de IA."
publishDate: "22 Dec 2026"
tags: ["javascript", "supabase", "postgresql", "pwa", "fullstack", "produtividade"]
pinned: true
---

## O problema real

Eu precisava de um sítio único para despejar tudo o que anda na minha cabeça — tarefas do trabalho, coisas para estudar, ideias soltas, notas — sem fricção. As apps de tarefas tradicionais pedem formulários, categorias e cliques a mais; e uma lista longa e cinzenta não me faz voltar a ela.

**Sentinela Pocket resolve isso com captura em linguagem natural e um mapa:** escrevo `estudar sql amanhã às 10h #estudo` e aparece um pin no bairro do estudo, com prazo — e pontos quando concluo.

## A solução

Um assistente pessoal ("segundo cérebro") para trabalho, estudo e vida, desenhado primeiro para o telemóvel e instalável como PWA. Cada tarefa é um pin que posso arrastar num **mapa pixel com quatro bairros** — casa, estudo, projeto e grana — ou ver nas coordenadas reais num **mapa de rua** (Leaflet + mosaicos Esri).

## O que foi construído

### Captura e organização

- **Escrita rápida em linguagem natural:** `#casa`, `#estudo`, `#projeto` ou `#grana` escolhe a categoria; `hoje`, `amanhã`, `sexta`, `às 10h`, `em 2h` ou `daqui a 3 dias` define o prazo; `diário` ou `semanal` cria repetição
- **Classificadores por regras**, sem IA e sem custo: o texto é interpretado no próprio navegador e vira tarefa, projeto, ideia ou nota, com área (trabalho/estudo/vida), urgência e notas
- **Dois âmbitos separados:** Pessoal e Negócio — o negócio tem clientes, projetos e faturas com IVA, isolados dos dados pessoais

### Mapa e gamificação

- **Mapa pixel** com três temas (noite, dia e radar) e um mascote que reage ao que faço
- **Mapa real** com os mesmos pins nas suas coordenadas, para ver as tarefas no mapa da rua
- **Pontos e níveis:** concluir tarefas dá pontos e faz subir de nível (Novato → Explorador → Rastreador → Caçador → Mestre → Lenda), com sequências (streaks) nas tarefas repetidas
- **Avisos de prazo** e **backup** dos pins e do negócio em JSON ou CSV
- **Demo sem conta:** abrir com `?demo` mostra dados de exemplo sem gravar nada

## Stack técnica

| Categoria | Tecnologia | Função |
|---|---|---|
| Frontend | HTML + CSS + JavaScript (módulos ES) | Interface sem build, pasta `public/` |
| Backend/BaaS | Supabase | PostgreSQL + Auth + RLS |
| Mapas | Leaflet + Esri | Mapa real com pins georreferenciados |
| Classificação | Regras próprias (`pin-codec.js`, `parser.js`) | Linguagem natural sem IA |
| App | PWA | Instalável no telemóvel, ecrã inteiro |
| Bibliotecas | Supabase JS e Leaflet vendorizados | Sem dependência de CDNs para arrancar |
| Testes | `node:test` | Suite automatizada do classificador e das regras |
| Deploy | Vercel (estático) | Hospedagem com headers de segurança |

## Segurança

Os dados são pessoais, por isso a segurança foi desenhada desde o início:

| Camada | Implementação |
|---|---|
| Isolamento de dados | Row Level Security (RLS): cada utilizador só vê e mexe nas suas linhas |
| Chave pública | Só a chave *publishable* vai no site; a `secret`/`service_role` nunca entra no código |
| Sem registo público | Não há criar-conta na app; contas são criadas pelo administrador e o cadastro público fica desligado |
| Headers | CSP, HSTS, `X-Frame-Options: DENY` e `Referrer-Policy` no deploy |
| Erros de login | Mensagens genéricas, sem detalhes internos do Supabase |

## Demo ao vivo

A aplicação está no ar e pode ser explorada em modo demo, sem conta:

**[sentinela-pocket.vercel.app](https://sentinela-pocket.vercel.app)** — acrescenta `?demo` ao endereço para ver dados de exemplo sem gravar nada.

## O que aprendi

- Modelagem relacional com RLS a sério: itens, projetos, clientes, faturas e linhas de fatura com IVA calculado por linha
- Escrever um parser de linguagem natural por regras — datas relativas, repetições e categorias — e testá-lo a sério
- Gamificação como mecanismo de retenção: pontos, níveis e streaks ligados a ações reais
- PWA instalável e design mobile-first, incluindo layouts portrait e landscape no iPhone
- Segurança em app estática: CSP/HSTS, dependências vendorizadas e superfície de autenticação mínima

## Repositório

O código é privado — é a minha ferramenta pessoal de uso diário. A demo pública acima mostra o produto a funcionar.
