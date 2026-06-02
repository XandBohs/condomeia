# Condomeia

Condomeia e um SaaS mobile-first para gestao de condominios, focado em participacao dos moradores e apoio a tomada de decisao pelo sindico.

## Visao geral

O sistema foi pensado para ser simples, leve e facil de usar em celulares, inclusive em dispositivos de baixo desempenho.

O MVP cobre:

- Votacoes
- Sugestoes
- Reclamacoes
- Transparencia financeira em fase futura

## Stack

- Backend: PHP 8.4, Laravel 11, PostgreSQL via Supabase
- Frontend: Vue 3, Vite, Pinia, Vue Router, Tailwind CSS
- Infra: Docker, Vercel, Supabase

## Estrutura do monorepo

```text
/
├── apps
│   ├── api
│   │   ├── app
│   │   ├── routes
│   │   ├── database
│   │   └── tests
│   └── web
│       ├── src
│       ├── public
│       └── tests
├── infra
│   ├── docker
│   └── supabase
├── docs
│   ├── flows
│   ├── database
│   └── decisions
└── AGENTS.md
```

## Principios do projeto

- Simplicidade sempre vem primeiro
- Regras de negocio ficam no backend
- Cada condominio e um tenant
- Toda tabela de negocio deve conter `condominium_id`
- A experiencia deve ser mobile-first e performatica

## Modulos do MVP

### Morador

- Participar de votacoes
- Acompanhar resultados em tempo real
- Enviar sugestoes
- Enviar reclamacoes
- Consultar respostas do sindico

### Sindico

- Gerenciar moradores
- Criar votacoes
- Encerrar votacoes
- Responder sugestoes
- Responder reclamacoes
- Gerenciar permissoes

## Status atual

O repositorio esta na fase inicial de estruturacao. A aplicacao ainda nao foi implementada.

## Documentacao

- `AGENTS.md`: regras de arquitetura, negocio e convencoes do projeto
- `docs/flows/voting.md`: fluxo detalhado e regras de votacao

## Roadmap

- Auth
- Votacoes
- Sugestoes
- Reclamacoes
- Base para o modulo financeiro futuro
