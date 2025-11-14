---
marp: true
theme: default
paginate: true
author: Abner Ugeda
backgroundColor: #141d38
color: white
---

# Introdução ao DDD
## Domain-Driven Design

---

## O que é DDD?

**Domain-Driven Design** é uma abordagem de desenvolvimento de software que:
- Foca no domínio de negócio principal
- Conecta a implementação técnica aos conceitos de negócio
- Cria um modelo baseado na realidade do domínio
- Promove comunicação ubíqua entre desenvolvedores e especialistas

---

## O Problema que o DDD Resolve

### Antes do DDD:
- Desenvolvedores não entendem o negócio
- Especialistas não entendem a tecnologia
- Software não reflete a realidade do negócio
- Comunicação ineficiente

### Com DDD:
- Linguagem comum entre todos
- Software alinhado com as necessidades reais
- Manutenção e evolução mais simples

---

## Linguagem Ubíqua

### O que é?
- **Linguagem compartilhada** entre desenvolvedores e especialistas do domínio
- Usada em discussões, documentação e código
- Elimina ambiguidades e traduções

### Exemplo:
❌ "O paciente está com doenças coexistentes"
✅ "O paciente está com comorbidade"

---

## Contextos Delimitados

### Conceito Fundamental:
- **Boundaries** claros entre diferentes partes do sistema
- Cada contexto tem sua própria linguagem ubíqua
- Evita que conceitos se misturem indevidamente

---

## Exemplo: Contextos Delimitados

### E-commerce:
- **Contexto de Vendas**: Cliente, Pedido, Carrinho
- **Contexto de Catálogo**: Produto, Categoria, Estoque
- **Contexto de Entrega**: Rota, Entregador, Tracking

Cada contexto tem definições específicas para "Cliente" ou "Produto"

---

## Mapa de contexto
![width:900](https://martinfowler.com/bliki/images/boundedContext/sketch.png)

---

## Componentes Principais do DDD

### Estratégicos:
- Linguagem Ubíqua
- Contextos Delimitados  
- Mapa de Contextos

### Táticos:
- Entidades
- Objetos de Valor
- Agregados
- Serviços de Domínio
- Repositórios

---

## Entidades vs Objetos de Valor

### Entidades:
- Identidade única (ID)
- Mutáveis ao longo do tempo
- Ex: Cliente, Pedido, Produto

### Objetos de Valor:
- Imutáveis
- Definidos por seus atributos
- Ex: Endereço, Dinheiro, Período

---

## Agregados

### Conceito Importante:
- Cluster de objetos relacionados
- Raiz de Agregado controla acesso
- Consistency boundaries
- Transações dentro do agregado

---

## Agregados

### Exemplo:

![](agregados.png)

---
## Benefícios do DDD

- ✅ Melhor comunicação entre times
- ✅ Software mais alinhado ao negócio
- ✅ Código mais expressivo e mantível
- ✅ Arquitetura mais resiliente
- ✅ Evolução mais previsível

---

## Quando Usar DDD?

### Ideal para:
- Sistemas complexos de negócio
- Projetos de longo prazo
- Domínios ricos em regras
- Necessidade de alinhamento técnico-negócio

### Menos adequado para:
- CRUDs simples
- Protótipos rápidos
- Domínios técnicos sem complexidade de negócio

---

# Obrigado!

### Perguntas?