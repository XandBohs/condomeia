# docs/flows/voting.md

# Fluxo de Votações

## Objetivo

Permitir que moradores participem de decisões do condomínio através de votações seguras, auditáveis e transparentes.

O sistema deve garantir:

- Apenas moradores aptos podem votar
- Um voto por morador
- Resultado atualizado em tempo real
- Integridade dos votos
- Isolamento por condomínio

---

# Regras de Negócio

## RB-001

Apenas usuários autenticados podem acessar votações.

---

## RB-002

O usuário só pode visualizar votações do seu condomínio.

---

## RB-003

Somente usuários com papel SINDICO podem criar votações.

---

## RB-004

Somente usuários com papel SINDICO podem encerrar votações manualmente.

---

## RB-005

Moradores só podem votar uma única vez por votação.

---

## RB-006

Não é permitido alterar um voto após o envio.

---

## RB-007

Votações encerradas não aceitam novos votos.

---

## RB-008

O backend deve validar elegibilidade antes de registrar qualquer voto.

Nunca confiar no frontend.

---

## RB-009

O resultado deve refletir imediatamente após o voto.

---

## RB-010

Toda ação relevante deve ser registrada para auditoria.

---

# Elegibilidade para Votação

## Situação Atual

Durante o MVP será utilizado:

```text
profiles.is_defaulter
```

---

## Regra

Se:

```text
is_defaulter = true
```

Resultado:

```text
NÃO PODE VOTAR
```

---

Se:

```text
is_defaulter = false
```

Resultado:

```text
PODE VOTAR
```

---

## Evolução Futura

Substituir por:

```text
financial_status
```

permitindo histórico financeiro.

---

# Estados da Votação

## DRAFT

Votação criada mas ainda não publicada.

Permissões:

- Síndico pode editar
- Moradores não visualizam

---

## ACTIVE

Votação disponível.

Permissões:

- Moradores podem votar
- Resultado visível

---

## CLOSED

Votação encerrada.

Permissões:

- Não aceita votos
- Resultado somente leitura

---

# Fluxo Principal

## Criação

Síndico cria votação.

Informações obrigatórias:

```text
Título
Descrição
Data de encerramento
Opções de voto
```

Exemplo:

Título:

```text
Troca dos elevadores
```

Descrição:

```text
Aprovação para substituição dos elevadores do bloco A.
```

Opções:

```text
SIM
NÃO
ABSTENÇÃO
```

---

## Publicação

Síndico publica votação.

Estado:

```text
ACTIVE
```

---

## Participação

Morador acessa votação.

Backend executa:

1. Usuário autenticado?
2. Pertence ao condomínio?
3. Votação ativa?
4. Já votou?
5. Está apto?

Somente após todas as validações:

```text
Registrar voto
```

---

# Fluxo de Registro do Voto

## Passo 1

Usuário seleciona opção.

---

## Passo 2

Frontend envia:

```json
{
  "poll_id": "uuid",
  "option_id": "uuid"
}
```

---

## Passo 3

Backend valida:

```text
Usuário autenticado
Votação ativa
Condomínio correto
Elegível para votar
Não votou anteriormente
```

---

## Passo 4

Backend cria registro.

Tabela:

```text
poll_votes
```

Campos:

```text
id
poll_id
option_id
user_id
created_at
```

---

## Passo 5

Retorna sucesso.

```json
{
  "success": true
}
```

---

# Resultado em Tempo Real

## MVP

Atualização por polling.

Frontend consulta:

```text
a cada 15 segundos
```

---

## Futuro

Migrar para:

```text
Supabase Realtime
```

---

# Visibilidade dos Resultados

## Morador

Pode visualizar:

```text
Total de votos
Percentuais
Opção vencedora
```

Não pode visualizar:

```text
Quem votou em qual opção
```

---

## Síndico

Pode visualizar:

```text
Total de votos
Percentuais
Opção vencedora
Lista de participantes
```

---

# Auditoria

Toda votação deve possuir:

```text
created_by
created_at
updated_at
```

---

Toda votação encerrada deve registrar:

```text
closed_by
closed_at
```

---

# Casos de Erro

## Já votou

Mensagem:

```text
Você já participou desta votação.
```

---

## Inadimplente

Mensagem:

```text
Somente moradores adimplentes podem votar.
```

---

## Encerrada

Mensagem:

```text
Esta votação já foi encerrada.
```

---

## Sem permissão

Mensagem:

```text
Você não possui permissão para esta ação.
```

---

# Critérios de Aceitação

Uma votação está concluída quando:

- Pode ser criada pelo síndico
- Pode ser publicada
- Pode receber votos
- Impede votos duplicados
- Impede inadimplentes
- Exibe resultado atualizado
- Pode ser encerrada
- Mantém histórico completo

---

# Estrutura Esperada de Serviços

## PollService

Responsável por:

```text
Criar votação
Publicar votação
Encerrar votação
Consultar resultados
```

---

## VoteService

Responsável por:

```text
Validar elegibilidade
Registrar voto
Bloquear duplicidade
```

---

# Estrutura Esperada de Controllers

## PollController

```text
index
show
store
publish
close
results
```

---

## VoteController

```text
store
```

---

# Estrutura Esperada de Testes

## PollTest

Cobrir:

```text
Criação
Publicação
Encerramento
Resultados
```

---

## VoteTest

Cobrir:

```text
Morador apto vota
Morador inadimplente bloqueado
Voto duplicado bloqueado
Votação encerrada bloqueada
Condomínio incorreto bloqueado
```

---

# Observação Final

A regra mais importante deste módulo é:

"Nenhum usuário pode votar mais de uma vez e nenhum morador inadimplente pode participar da votação."

Qualquer implementação deve priorizar essas validações antes de qualquer outra operação.
