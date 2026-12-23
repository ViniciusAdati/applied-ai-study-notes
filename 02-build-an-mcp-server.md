# Build an MCP server

**Curso de:** Anthropic · **Aulas:** 13 · **Tipo:** leitura técnica, com exemplos em Python

**Prática:** [spaced-repetition-mcp-server](https://github.com/ViniciusAdati/spaced-repetition-mcp-server)

[← Voltar ao índice](README.md)

## Em um parágrafo

MCP (Model Context Protocol) é um padrão aberto para conectar assistentes de IA a sistemas externos. Escrevo um servidor para o meu sistema, e qualquer cliente compatível pode usá-lo. O curso vai da decisão de usar ou não o MCP até desenhar, testar e hospedar um servidor.

```
Assistente de IA (cliente MCP)  ->  servidor MCP  ->  API, banco de dados ou arquivos
```

## 1. MCP é a escolha certa?

| Situação | Opção |
|---|---|
| Só um app que eu construo precisa do sistema | Chamar a API diretamente |
| Um assistente de código no meu computador, e já existe uma CLI | Usar a CLI |
| Assistentes usados na web ou no celular, ou vários clientes | Servidor MCP remoto |
| Só eu, no meu computador | Servidor MCP local |

## 2. Como desenhar as tools

- **Uma tool por tarefa, não por endpoint.** Se achar uma sala exige duas chamadas à API, ainda é uma tool só.
- **Separar leitura de escrita**, para liberar sempre as consultas e pedir confirmação nas alterações.
- **Devolver só o necessário.** Tudo o que uma tool devolve ocupa espaço no contexto do modelo.
- **O modelo nunca vê o código.** Ele vê o nome, a descrição e os tipos das entradas.

Uma boa descrição diz o que a tool faz, quando usá-la e o que ela **não** faz. A última parte é a mais fácil de esquecer, e é ela que evita que o modelo adivinhe.

## 3. Erros que o modelo consegue usar

Um erro deve dizer o que deu errado e o que fazer em seguida. O próximo passo depende de quem pode resolver:

| Quem pode resolver | O que a mensagem deve dizer |
|---|---|
| O modelo | Como corrigir a chamada |
| A pessoa | O que perguntar a ela |
| Nenhum dos dois | Parar e avisar sobre o problema |

No SDK de Python, é o `ToolError` que envia a mensagem e também marca a falha:

| Na tool | A mensagem chega? | Marcado como falha? |
|---|---|---|
| `raise ToolError("...")` | Sim | Sim |
| `return {"error": "..."}` | Sim | Não |
| `raise ValueError("...")` | Não | Sim |

**O caso perigoso:** uma gravação que estoura o tempo pode ter funcionado. A mensagem precisa dizer isso e pedir que o modelo não tente de novo, ou a ação pode acontecer duas vezes.

## 4. Tools, resources e prompts

| Tipo | Quem aciona | Usar para |
|---|---|---|
| **Tool** | O modelo | Ações e dados que ele consulta durante uma tarefa |
| **Resource** | A pessoa | Dados anexados a uma mensagem |
| **Prompt** | A pessoa | Uma mensagem enviada com frequência |

Alguns clientes também deixam o modelo ler resources sozinho, então dados confidenciais não devem ser expostos assim.

## 5. Testes

- Testar com o **MCP Inspector** antes de conectar um modelo. Se o resultado estiver errado ali, o bug está no servidor.
- As chamadas são reais, então use dados de teste nas tools que gravam.
- Quebrar coisas de propósito e ler as mensagens de erro.
- O Inspector não repassa as variáveis de ambiente do terminal. Elas precisam da opção `-e`.
- Em um servidor local, `print()` vai para o canal que o protocolo usa. Registre logs com `logging`.

## 6. Hospedar para outras pessoas

- **Transporte:** `stdio` para um servidor local, Streamable HTTP para um remoto.
- **Login:**

| Situação | Opção |
|---|---|
| Dados públicos, só leitura, barato de rodar | Sem login |
| Só preciso bloquear quem é de fora | Chave de API |
| Preciso saber quem é cada pessoa | OAuth |

- **Estado entre chamadas:** devolver um ID, chamado de *handle*, e pedi-lo na próxima tool. Supor "o mais recente" falha assim que alguém tem dois.
- **Tarefas longas:** enviar atualizações de progresso, porque cada uma reinicia o tempo limite do cliente.
- **Sempre:** validar entradas, controlar acesso, limitar a taxa de chamadas, sanitizar saídas e manter segredos fora do código, das URLs e dos logs.

## Da teoria à prática

O curso é só leitura, então apliquei o conteúdo em um [servidor local que gerencia uma fila de revisão espaçada](https://github.com/ViniciusAdati/spaced-repetition-mcp-server):

| Ideia do curso | Onde está no projeto |
|---|---|
| Separar leitura de escrita | `listar_revisoes` lê; `adicionar_conceito` e `registrar_resultado` gravam |
| Erros com próximo passo | Um conceito repetido aponta para a tool que registra resultados |
| Repetição segura | Uma revisão que ainda não venceu é recusada, então não conta duas vezes |
| Tool, resource e prompt | Os três estão lá |
| Testar sem um modelo | Testes automatizados com um cliente MCP, além do Inspector |

Ainda não cobertos pelo projeto: hospedagem remota, login, handles e atualizações de progresso.
