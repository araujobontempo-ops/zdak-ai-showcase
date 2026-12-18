# Arquitetura da ZDAK.AI

## Objetivo

Este documento separa a estrutura observada no protótipo da arquitetura desejada. Essa distinção evita documentar planos como se já fossem componentes operacionais.

## Visão do protótipo

A aplicação de desenvolvimento utiliza uma interface web, uma API Python, um modelo local servido pelo Ollama e persistência SQLite.

```mermaid
flowchart TD
    USER[Usuário] --> FRONT[Frontend HTML / CSS / JavaScript]
    FRONT --> API[FastAPI]
    API --> ZDAK[ZdakAI]
    ZDAK --> MEM[models / memoria.py]
    ZDAK --> CTX[models / contexto.py]
    ZDAK --> SPEC[services / especialidades.py]
    ZDAK --> ANALYSIS[services / analise.py]
    ZDAK --> SEARCH[services / buscador.py]
    ZDAK --> OLLAMA[Ollama API]
    OLLAMA --> QWEN[Qwen 2.5 1.5B]
    MEM --> SQLITE[(SQLite)]
```

O desenho é uma visão lógica baseada nos módulos já analisados. A implementação pode conter detalhes adicionais e dependências que ainda precisam ser auditados.

## Componentes identificados

| Componente | Responsabilidade observada |
|---|---|
| FastAPI | Expor a aplicação por meio de uma API HTTP |
| `ZdakAI` | Coordenar a conversa, identidade, especialidade, memória e pesquisa |
| `Memoria` | Persistir e consultar registros no SQLite |
| `Contexto` | Recuperar informações contextuais e temporais |
| `Especialidades` | Fornecer instruções por domínio, como geral, software e mecânica |
| `Analise` | Estruturar problemas, dados ausentes, hipóteses e investigação |
| `Buscador` | Consultar fontes externas em caráter experimental |
| Ollama / Qwen | Gerar respostas usando um modelo executado localmente |

## Direção arquitetural

A evolução proposta é um núcleo central com responsabilidades bem delimitadas:

```mermaid
flowchart TD
    USER[Usuário] --> UI[Interface]
    UI --> API[Camada HTTP]
    API --> CORE[ZDAK Core]
    CORE --> ROUTER[Roteador de intenção]
    ROUTER --> CONTEXT[Gerenciador de contexto]
    ROUTER --> SPECIALIST[Especialização / agentes]
    ROUTER --> TOOLS[Catálogo de ferramentas]
    CONTEXT --> MEMORY[(Memória)]
    SPECIALIST --> MODEL[Camada de modelo]
    TOOLS --> VALIDATOR[Validação de resultados]
    MODEL --> CORE
    MEMORY --> CORE
    VALIDATOR --> CORE
    CORE --> API
```

Este segundo diagrama é uma proposta. Roteador dedicado, catálogo de ferramentas, agentes autônomos e validador ainda precisam ser projetados e implementados.

## Decisões e cuidados

- **Modelo não é identidade:** Qwen é o modelo utilizado no protótipo; ZDAK.AI é o projeto e a aplicação.
- **Agentes não precisam ser modelos diferentes:** especializações podem compartilhar o mesmo modelo, com instruções, ferramentas e contratos próprios.
- **Memória não é histórico completo:** persistência de dados e recuperação contextual são responsabilidades distintas.
- **Pesquisa não é validação:** encontrar um resultado externo não torna automaticamente sua informação correta.
- **Ações externas exigem controle:** operações futuras em e-mail, calendário ou contatos devem aplicar autorização e confirmação conforme o risco.

## Próximas decisões técnicas

1. Concluir o inventário dos módulos e mapear quem chama quem.
2. Definir contratos de entrada e saída dos serviços.
3. Criar testes para os fluxos atuais antes de refatorar.
4. Melhorar contexto e recuperação de memória.
5. Só então extrair roteador, ferramentas e especializações em módulos independentes.
