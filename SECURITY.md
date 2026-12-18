# Política de segurança

A ZDAK.AI é um projeto experimental em desenvolvimento. Esta política descreve práticas básicas para o repositório público de apresentação e orientações para a evolução do protótipo.

## Escopo

Este repositório contém documentação pública do projeto. Ele não contém o backend completo nem deve ser usado como prova de que o protótipo está pronto para produção.

## Não publique

- Chaves de API, tokens, senhas ou cookies.
- Arquivos `.env` com valores reais.
- Bancos de dados locais ou históricos de conversas.
- Dados pessoais de terceiros.
- Logs que contenham credenciais, conteúdo privado ou identificadores sensíveis.
- Endereços internos, configurações privadas ou informações que facilitem acesso não autorizado.

## Configuração e segredos

Credenciais devem ser fornecidas localmente por variáveis de ambiente ou mecanismo apropriado de configuração. Nunca inclua valores secretos em código, documentação, capturas de tela ou commits.

Se um segredo for publicado acidentalmente, removê-lo do arquivo não é suficiente: revogue ou rotacione a credencial imediatamente e avalie o histórico do repositório.

## Uso responsável

- Execute o protótipo apenas em ambientes e sistemas para os quais você tenha autorização.
- Avalie entradas externas antes de utilizá-las em operações sensíveis.
- Não trate respostas de modelos ou resultados de pesquisa como fatos verificados sem validação.
- Integrações futuras que alterem dados ou executem ações em serviços externos devem aplicar autenticação, autorização, confirmação e registro apropriados.

## Comunicação de problemas

Não inclua detalhes de vulnerabilidades, credenciais ou dados privados em issues públicas. Até que exista um canal formal de segurança para o projeto, mantenha qualquer relato sensível privado e sem dados exploráveis.

## Status

Esta é uma política inicial para um projeto em desenvolvimento. Ela não constitui auditoria, certificação ou garantia de segurança do software.
