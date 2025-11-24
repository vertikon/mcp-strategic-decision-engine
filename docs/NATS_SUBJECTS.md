# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-strategic-decision-engine.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-strategic-decision-engine.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-strategic-decision-engine.state.mcp.create` - Criação de novo MCP
- `mcp-strategic-decision-engine.state.mcp.update` - Atualização de MCP existente
- `mcp-strategic-decision-engine.state.mcp.delete` - Exclusão de MCP
- `mcp-strategic-decision-engine.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-strategic-decision-engine.state.events.>` - Todos os eventos de estado
- `mcp-strategic-decision-engine.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-strategic-decision-engine.state.events.template` - Eventos relacionados a templates
- `mcp-strategic-decision-engine.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-strategic-decision-engine.state.cache.invalidate` - Invalidação de cache
- `mcp-strategic-decision-engine.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-strategic-decision-engine.mcp.generate` - Geração de projeto MCP
- `mcp-strategic-decision-engine.mcp.validate` - Validação de projeto MCP
- `mcp-strategic-decision-engine.mcp.deploy` - Deploy de projeto MCP
- `mcp-strategic-decision-engine.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-strategic-decision-engine.mcp.handlers.>` - Todos os handlers MCP
- `mcp-strategic-decision-engine.mcp.handlers.tools` - Handlers de tools
- `mcp-strategic-decision-engine.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-strategic-decision-engine.ai.chat` - Requisições de chat
- `mcp-strategic-decision-engine.ai.rag` - Operações de RAG
- `mcp-strategic-decision-engine.ai.memory` - Operações de memória
- `mcp-strategic-decision-engine.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-strategic-decision-engine.ai.models.>` - Operações com modelos
- `mcp-strategic-decision-engine.ai.models.load` - Carregamento de modelo
- `mcp-strategic-decision-engine.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-strategic-decision-engine.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-strategic-decision-engine.infrastructure.storage.>` - Operações de storage
- `mcp-strategic-decision-engine.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-strategic-decision-engine.services.orchestration.>` - Operações de orquestração
- `mcp-strategic-decision-engine.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-strategic-decision-engine.monitoring.metrics.>` - Publicação de métricas
- `mcp-strategic-decision-engine.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-strategic-decision-engine.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-strategic-decision-engine.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-strategic-decision-engine.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-strategic-decision-engine.<componente>.<evento>` ou `mcp-strategic-decision-engine.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-strategic-decision-engine-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-strategic-decision-engine.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-strategic-decision-engine.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-strategic-decision-engine.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-strategic-decision-engine.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

