# APIs de LLM e agentes

**Fonte:** curso introdutório da plataforma de API da Anthropic · **Aulas:** 13 · **Tipo:** técnico, com exemplos em Python e TypeScript

[← Voltar ao índice](README.md)

## Em um parágrafo

Conversar com um modelo é uma coisa, colocá-lo dentro de um produto é outra. Pela API, meu código envia uma requisição estruturada e recebe uma resposta estruturada, com controle sobre o modelo, o tamanho, as instruções e as tools. Um **agente** é essa mesma chamada dentro de um loop: o modelo pede uma ação, meu código executa, e o resultado volta até a tarefa terminar.

## 1. Anatomia de uma requisição

| Parte | O que faz |
|---|---|
| Modelo | Define capacidade, velocidade e custo |
| Máximo de tokens | Limita o tamanho da resposta |
| System prompt | Define o papel, o tom e as regras |
| Mensagens | A conversa, com os papéis de usuário e assistente |

- A resposta é uma **lista de blocos** (texto, chamadas de tools, raciocínio), não uma string, então verifico o tipo de cada um.
- A chave da API funciona como uma senha que gasta o meu dinheiro. Ela fica em uma variável de ambiente, no servidor, e nunca no navegador nem no Git.

## 2. Como escolher o modelo

| Tarefa | Ponto de partida |
|---|---|
| Simples e em grande volume, como rotular mensagens | O modelo menor e mais rápido |
| Pequena e bem definida | Um modelo intermediário |
| Complexa, ou em caso de dúvida | Um modelo forte |

Depois, testar com **exemplos reais**. Se o resultado precisar mudar, ajusto primeiro o nível de esforço e só depois o modelo. Mais barato por chamada nem sempre é mais barato no total, porque uma resposta errada em uma tarefa complexa custa tempo para corrigir.

## 3. O loop do agente

```
enviar mensagens + tools
        |
        v
por que ele parou?
  - quer uma tool   ->  executar, devolver o resultado, repetir
  - terminou        ->  mostrar a resposta
  - outro motivo    ->  parar e tratar
```

- **O modelo decide, meu código executa.** Ele nunca roda a tool sozinho.
- **O último caso importa.** Se uma resposta é cortada pelo limite de tokens e o loop ignora isso, a mesma requisição é enviada e paga várias vezes.
- Os SDKs têm um recurso que roda esse loop. Escrevê-lo à mão uma vez deixa claro o que esse recurso faz.

## 4. Como ampliar o alcance do modelo

| Recurso | Usar para | Quem mantém |
|---|---|---|
| **Tool própria** | Meus sistemas e dados | Eu |
| **Tool pronta** | Necessidades comuns, como buscar na web ou rodar código | O provedor, na maioria dos casos |
| **Skill** | Ensinar um procedimento, como o formato de um relatório | Eu |
| **Servidor MCP** | Serviços de terceiros | O próprio serviço |

Em resumo: tools são para o que é meu, skills são para o meu jeito de trabalhar, e MCP é para o que é dos outros.

- Uma descrição vaga é o motivo mais comum para um agente escolher a tool errada.
- Com um servidor de terceiros, é mais seguro desligar tudo e liberar só as tools de que preciso.

## 5. Raciocínio estendido

O modelo pode raciocinar passo a passo antes de responder. Isso ajuda em lógica de várias etapas, depuração e decisões com prós e contras. Em classificação ou extração, só aumenta o tempo e o custo.

## 6. Como gerenciar o contexto

Tudo o que o modelo vê conta como contexto: instruções, histórico, tools, resultados e arquivos. Ele custa dinheiro a cada chamada e tem limite. O objetivo não é fazer caber tudo, e sim fazer caber o que importa.

| Técnica | Problema que resolve |
|---|---|
| Carregar dados só na hora, por meio de tools | Informação demais logo no início |
| Compactação, que resume as mensagens antigas | Conversas longas |
| Cache de prompt | Pagar de novo pelas partes que se repetem |
| Memória | Perder informação entre sessões |

## 7. Quem roda o loop?

| Opção | Quando faz sentido |
|---|---|
| Meu próprio loop | Quero controle total, ou a tarefa é curta |
| Recurso do SDK | A mesma ideia, com menos código |
| Agente gerenciado | Tarefas longas, que precisam de ambiente isolado, estado salvo e recuperação após uma falha |

Um agente gerenciado tem quatro partes: o **agente** (modelo, instruções e tools), o **ambiente** onde ele roda, a **sessão** (uma execução) e os **eventos** que entram e saem.

## Checklist rápido

- [ ] A chave está fora do código e do navegador?
- [ ] Testei o modelo com exemplos reais?
- [ ] O loop trata todos os motivos de parada?
- [ ] A descrição de cada tool diz quando usá-la?
- [ ] O agente tem só as permissões de que precisa?
- [ ] Há algo no contexto que não precisa estar lá?
