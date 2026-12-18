# Roadmap da ZDAK.AI

Este documento registra a direção de desenvolvimento da ZDAK.AI. As etapas são objetivos de engenharia, não promessas de entrega ou funcionalidades já disponíveis.

## 1. Consolidar o protótipo

- [x] API inicial com FastAPI.
- [x] Interface web inicial com HTML, CSS e JavaScript.
- [x] Integração local com Ollama e modelo Qwen 2.5 1.5B.
- [x] Persistência inicial com SQLite.
- [ ] Mapear dependências e responsabilidades de todos os módulos.
- [ ] Padronizar tratamento de erros e logs.
- [ ] Criar testes automatizados para os fluxos centrais.

## 2. Contexto, memória e continuidade

- [ ] Melhorar a recuperação de memórias por relevância.
- [ ] Identificar assunto, entidades e intenção da conversa.
- [ ] Resolver referências curtas com base no contexto anterior.
- [ ] Registrar origem e grau de confiança das informações recuperadas.
- [ ] Definir regras claras de retenção, atualização e exclusão de memória.

## 3. Pesquisa e validação

- [ ] Melhorar a seleção e a deduplicação de resultados.
- [ ] Avaliar relevância e qualidade das fontes.
- [ ] Separar conteúdo encontrado, inferência e conclusão.
- [ ] Validar respostas que dependam de informação externa.
- [ ] Ampliar a cobertura de testes do mecanismo de pesquisa.

## 4. Núcleo e especializações

- [ ] Consolidar o ZDAK Core como orquestrador central.
- [ ] Separar roteamento de intenção da seleção de especialidade.
- [ ] Definir contratos claros para ferramentas e módulos.
- [ ] Projetar agentes especializados sem duplicar desnecessariamente o modelo.
- [ ] Implementar execução controlada e validação de resultados.

## 5. Modo Assistente

- [ ] Definir o fluxo de briefing diário.
- [ ] Integrar fontes de clima e notícias com indicação de origem.
- [ ] Planejar integração com calendário, e-mail e contatos.
- [ ] Adicionar comandos de voz e respostas faladas.
- [ ] Exigir confirmação antes de ações externas sensíveis.

## 6. Qualidade e distribuição

- [ ] Criar suíte de testes e verificações estáticas.
- [ ] Documentar configuração por variáveis de ambiente.
- [ ] Preparar execução reproduzível em ambiente limpo.
- [ ] Avaliar empacotamento e experiência móvel.
- [ ] Revisar privacidade, segurança e limites operacionais antes de qualquer distribuição.

## Critérios de progresso

Uma tarefa só deve ser marcada como concluída quando estiver implementada e verificada. Ideias, diagramas e protótipos não devem ser apresentados como funcionalidades prontas.
