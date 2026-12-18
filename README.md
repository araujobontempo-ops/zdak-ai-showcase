# ZDAK.AI

**Uma IA em desenvolvimento, criada para conectar contexto, memória, pesquisa e apoio técnico em um único ambiente.**

A **ZDAK.AI** é um projeto independente de pesquisa e desenvolvimento idealizado por Bruno Bontempo, dentro da **NEXVERION**, laboratório pessoal de tecnologia e desenvolvimento.

O projeto nasceu da ideia de construir uma IA que não apenas responda a perguntas, mas consiga preservar contexto, acompanhar a evolução de uma conversa e apoiar atividades de pesquisa e engenharia. A implementação está em evolução: este repositório apresenta a visão, a arquitetura atual e os próximos passos, sem confundir funcionalidades existentes com planos futuros.

> Projeto experimental e educacional. Não é um produto comercial nem um sistema pronto para produção.

## Visão geral

A ZDAK.AI está sendo desenvolvida com dois objetivos complementares:

- **Modo IA:** interação conversacional, memória local, continuidade de contexto, pesquisa e apoio técnico.
- **Modo Assistente:** camada futura para organizar informações e executar rotinas autorizadas, como briefings, lembretes e integrações com serviços externos.

O núcleo da aplicação deverá coordenar modelos, contexto e ferramentas. O modelo de linguagem é um componente da arquitetura, não a identidade nem o criador do projeto.

## Estado atual

| Área | Situação |
|---|---|
| API com FastAPI | Implementada no protótipo |
| Interface web em HTML, CSS e JavaScript | Implementada no protótipo |
| Modelo local via Ollama | Integrado |
| Qwen 2.5 1.5B | Modelo utilizado nos testes locais |
| Persistência de memória com SQLite | Implementada em versão inicial |
| Recuperação de contexto e percepção temporal | Em desenvolvimento |
| Pesquisa web e consulta à Wikipedia | Implementação experimental |
| Orquestração de agentes especializados | Planejada |
| Integrações com e-mail, calendário e contatos | Planejadas |
| Voz e automações do modo Assistente | Planejadas |

O status acima descreve o protótipo de desenvolvimento. Não representa certificação, disponibilidade pública ou prontidão para produção.

## Tecnologias

- **Python** para a lógica da aplicação.
- **FastAPI** para a API HTTP.
- **Ollama** para execução local do modelo de linguagem.
- **Qwen 2.5 1.5B** como modelo utilizado no ambiente de desenvolvimento.
- **SQLite** para persistência local.
- **HTML, CSS e JavaScript** para a interface web.

## Arquitetura em evolução

A direção arquitetural é manter um núcleo central responsável por coordenar a interação entre interface, modelo, memória e ferramentas.

```mermaid
flowchart TD
    U[Usuário] --> UI[Interface Web]
    UI --> API[API FastAPI]
    API --> CORE[ZDAK Core]
    CORE --> CTX[Contexto e Memória]
    CORE --> LLM[Ollama / Qwen]
    CORE --> TOOLS[Serviços e Ferramentas]
    CTX --> DB[(SQLite)]
    TOOLS --> WEB[Pesquisa e fontes externas]
    LLM --> CORE
    CTX --> CORE
    WEB --> CORE
    CORE --> API
    API --> UI
```

O diagrama representa a organização conceitual do protótipo e a direção de evolução. A separação completa em agentes e serviços especializados ainda não está implementada.

Mais detalhes: [documentação da arquitetura](docs/ARCHITECTURE.md).

## Princípios de desenvolvimento

1. **Continuidade:** preservar informações relevantes entre interações.
2. **Transparência:** diferenciar fatos, hipóteses, limitações e dados ausentes.
3. **Modularidade:** evoluir componentes sem acoplar toda a aplicação a um único módulo.
4. **Execução local quando possível:** manter o modelo e os dados de desenvolvimento sob controle do ambiente local.
5. **Ação responsável:** integrações futuras que alterem dados ou executem ações externas deverão exigir autorização adequada.

## Limitações conhecidas

- A memória atual é baseada em SQLite e recuperação simples; não equivale a memória semântica avançada.
- A continuidade de perguntas curtas e referências entre mensagens ainda precisa evoluir.
- A pesquisa experimental precisa de melhorias em relevância, deduplicação e avaliação de fontes.
- O protótipo não deve ser tratado como sistema de produção.
- A arquitetura multiagente e as integrações externas descritas no planejamento ainda não estão disponíveis.

## Roadmap

Consulte [ROADMAP.md](ROADMAP.md) para acompanhar as etapas de evolução.

## Repositório de apresentação

Este repositório é a vitrine pública e documental do projeto. Ele não contém, neste momento, todo o código-fonte da aplicação nem oferece uma instalação executável independente.

- [Arquitetura](docs/ARCHITECTURE.md)
- [Roadmap](ROADMAP.md)
- [Política de segurança](SECURITY.md)

## Autoria

**Idealização e desenvolvimento:** Bruno Bontempo  
**Laboratório:** NEXVERION  
**Localização:** Indaiatuba, São Paulo, Brasil

- GitHub: [@araujobontempo-ops](https://github.com/araujobontempo-ops)
- LinkedIn: [Bruno Bontempo](https://linkedin.com/in/araujobontempo/)

---

*ZDAK.AI — um projeto em construção, documentado com transparência sobre o que existe hoje e o que ainda precisa ser desenvolvido.*
