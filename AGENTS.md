# AGENTS.md

## Projeto

CondoHub é um SaaS de gestão de condomínios focado na tomada de decisão entre moradores e síndicos.

O sistema deve ser extremamente simples, mobile-first e otimizado para dispositivos de baixo desempenho.

O objetivo principal é permitir que moradores participem da gestão do condomínio através de:

* Votações
* Sugestões
* Reclamações
* Transparência financeira (fase futura)

---

# Objetivos do Produto

## Morador

O morador deve conseguir:

* Participar de votações
* Acompanhar resultados em tempo real
* Enviar sugestões
* Enviar reclamações
* Consultar respostas do síndico

## Síndico

O síndico deve conseguir:

* Gerenciar moradores
* Criar votações
* Encerrar votações
* Responder sugestões
* Responder reclamações
* Gerenciar permissões

---

# Stack Tecnológica

## Backend

* PHP 8.4
* Laravel 11
* PostgreSQL (Supabase)

## Frontend

* Vue 3
* Vite
* Pinia
* Vue Router
* Tailwind CSS

## Infraestrutura

* Docker
* Vercel
* Supabase

---

# Arquitetura

O projeto utiliza arquitetura monorepo.

```text
/
├── apps
│   ├── api
│   │   ├── app
│   │   ├── routes
│   │   ├── database
│   │   └── tests
│   │
│   └── web
│       ├── src
│       ├── public
│       └── tests
│
├── infra
│   ├── docker
│   └── supabase
│
├── docs
│   ├── flows
│   ├── database
│   └── decisions
│
└── AGENTS.md
```

---

# Princípios de Desenvolvimento

## Regra 1

Sempre priorizar simplicidade.

Se houver duas soluções possíveis, escolher a mais simples.

## Regra 2

Não adicionar dependências sem necessidade real.

Evitar bibliotecas pesadas.

## Regra 3

O sistema deve funcionar bem em celulares antigos.

## Regra 4

Toda regra de negócio deve existir no backend.

Nunca confiar em validações do frontend.

---

# Multi-Tenancy

Cada condomínio é um tenant.

Todas as tabelas de negócio devem possuir:

```sql
condominium_id
```

Toda consulta deve respeitar:

```sql
where condominium_id = current_user_condominium
```

Nenhum usuário pode acessar dados de outro condomínio.

---

# Papéis

## MORADOR

Permissões:

* Visualizar votações
* Votar quando elegível
* Criar sugestões
* Criar reclamações
* Visualizar respostas

## SINDICO

Permissões:

* Todas as permissões do morador
* Criar votações
* Encerrar votações
* Responder sugestões
* Responder reclamações
* Gerenciar moradores

---

# Módulos

## Auth

Status: MVP

Responsabilidades:

* Login
* Logout
* Recuperação de senha
* Controle de sessão
* Controle de papéis

---

## Votações

Status: MVP

Fluxo:

1. Síndico cria pauta
2. Síndico define prazo
3. Sistema publica votação
4. Morador vota
5. Sistema contabiliza
6. Resultado atualizado em tempo real

Regras:

* Apenas moradores aptos podem votar
* Um voto por morador
* Não permitir alteração após envio
* Registrar data e hora do voto

---

## Sugestões

Status: MVP

Fluxo:

1. Morador envia sugestão
2. Síndico visualiza
3. Síndico responde
4. Morador acompanha status

Status possíveis:

```text
PENDING
IN_REVIEW
ANSWERED
ARCHIVED
```

---

## Reclamações

Status: MVP

Fluxo:

1. Morador envia reclamação
2. Todos visualizam o conteúdo
3. Apenas o síndico visualiza o autor
4. Síndico responde

Regras:

* O autor nunca deve ser exposto para outros moradores
* O backend deve ocultar os dados do autor

---

## Financeiro

Status: FUTURO

Não implementar nesta fase.

Criar apenas estrutura básica para expansão futura.

---

# Banco de Dados

Tabelas iniciais:

```text
condominiums
profiles
polls
poll_options
poll_votes
suggestions
complaints
```

Futuras:

```text
financial_status
transactions
announcements
```

---

# Convenções Backend

## Controllers

Controllers devem ser finos.

Toda lógica de negócio deve ficar em:

```text
app/Services
```

Exemplo:

```text
PollService
ComplaintService
SuggestionService
```

---

## Requests

Toda validação deve usar:

```text
Form Requests
```

Nunca validar diretamente em Controllers.

---

## Responses

Todas as respostas devem utilizar Resource Classes.

Exemplo:

```text
PollResource
SuggestionResource
ComplaintResource
```

---

# Convenções Frontend

## Componentes

Criar componentes pequenos.

Evitar arquivos com mais de 300 linhas.

---

## Estado Global

Utilizar Pinia.

Criar stores por domínio:

```text
authStore
pollStore
complaintStore
suggestionStore
```

---

## Rotas

Organização:

```text
/auth
/dashboard
/polls
/suggestions
/complaints
/profile
```

---

# UI e UX

Objetivo:

Mobile-first.

Prioridades:

1. Simplicidade
2. Legibilidade
3. Performance

Não utilizar:

* Carrosséis
* Animações pesadas
* Bibliotecas de UI grandes

Preferir:

* Tailwind puro
* Componentes próprios
* Layouts simples

---

# PWA

Obrigatório.

Requisitos:

* Instalável
* Offline parcial
* Cache de assets
* Manifest configurado
* Service Worker

---

# Performance

Metas:

* Lighthouse Mobile > 90
* First Load JS mínimo
* Lazy Loading por rota
* Imagens otimizadas

---

# Testes

Backend:

* PestPHP

Frontend:

* Vitest

Todo fluxo crítico deve possuir testes.

Fluxos críticos:

* Login
* Votação
* Sugestão
* Reclamação

---

# Definition of Done

Uma tarefa só pode ser considerada concluída quando:

* Código implementado
* Testes passando
* Tipagem correta
* Sem erros de lint
* Sem TODOs pendentes
* Documentação atualizada

---

# Diretrizes para IA (Codex)

Ao implementar qualquer funcionalidade:

1. Analisar AGENTS.md antes de gerar código.
2. Seguir a arquitetura definida.
3. Não criar dependências sem justificativa.
4. Priorizar simplicidade.
5. Gerar código limpo e legível.
6. Criar testes para fluxos críticos.
7. Respeitar separação entre Controller, Service e Resource.
8. Nunca colocar regra de negócio no frontend.
9. Nunca expor dados de outros condomínios.
10. Otimizar sempre para dispositivos móveis.
