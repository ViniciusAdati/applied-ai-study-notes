# AI Fluency: Framework and foundations

**Curso de:** Anthropic · **Aulas:** 14 · **Tipo:** conceitos e reflexão

[← Voltar ao índice](README.md)

## Em um parágrafo

Fluência em IA é a capacidade de trabalhar com IA de forma eficaz, eficiente, ética e segura. Não se trata de colecionar prompts. O curso a organiza em quatro competências, os **4Ds**, que não dependem de uma ferramenta específica e por isso continuam úteis conforme os modelos mudam.

## Três formas de trabalhar com IA

| Modo | Quem faz o quê | Bom para |
|---|---|---|
| **Automation** (automação) | Eu defino a tarefa e a IA executa | Resultados claros, como um resumo ou rascunho |
| **Augmentation** (colaboração) | Trabalhamos juntos | Problemas abertos, como uma decisão de arquitetura |
| **Agency** (autonomia) | Eu configuro a IA para agir sozinha, dentro do comportamento que defini | Trabalho contínuo, como organizar mensagens recebidas |

Nenhum é melhor que os outros, e um mesmo projeto pode usar os três.

## Como a IA generativa funciona, em resumo

- Ela **cria** conteúdo, enquanto a IA tradicional, em geral, classifica ou prevê.
- Três fatores a tornaram possível: a arquitetura transformer, uma quantidade enorme de dados e poder computacional.
- O **pré-treinamento** ensina padrões ao modelo, que aprende a prever o que vem a seguir. O **fine-tuning** o ensina a seguir instruções.
- A **janela de contexto** é a memória de trabalho. O que não está nela não existe para o modelo, a menos que ele tenha uma ferramenta para buscar.
- Principais limites: data de corte do conhecimento, alucinações, tamanho do contexto e raciocínio complexo.

## Os 4Ds

### 1. Delegation (delegação): o que a IA deve fazer?

- **Consciência do problema:** conhecer o objetivo e o trabalho envolvido antes de abrir um chat.
- **Consciência da plataforma:** saber o que cada sistema de IA faz bem e mal.
- **Delegação de tarefas:** dividir o trabalho para que cada lado faça o que faz melhor.

O objetivo não é automatizar tudo, e sim encontrar a melhor divisão.

### 2. Description (descrição): como eu peço?

- **Produto:** o que eu quero, com formato, público e nível de detalhe.
- **Processo:** como a IA deve abordar a tarefa.
- **Performance:** como ela deve se comportar comigo, por exemplo, breve ou detalhada, apoiadora ou crítica.

Seis técnicas de prompt ajudam nisso:

1. Dar contexto.
2. Mostrar exemplos.
3. Definir restrições.
4. Dividir trabalhos complexos em etapas.
5. Pedir que pense antes de responder.
6. Definir um papel ou tom.

Um extra: pedir que a própria IA melhore o prompt.

### 3. Discernment (discernimento): o resultado é bom?

- **Produto:** está correto, coerente e relevante?
- **Processo:** o raciocínio se sustenta ou pulou alguma coisa?
- **Performance:** a forma como ela trabalha comigo está ajudando?

O discernimento depende de conhecer o assunto. Quanto menos eu sei sobre um tema, mais preciso de fontes externas para conferir a resposta.

### 4. Diligence (diligência): eu assumo a responsabilidade por isso?

- **Criação:** escolher o sistema com cuidado e pensar em quais dados compartilho com ele.
- **Transparência:** ser honesto sobre o papel da IA com quem precisa saber.
- **Entrega:** verificar o que publico e me responsabilizar por isso.

## O ciclo que mais importa

```
descrever  ->  avaliar  ->  refinar  ->  descrever de novo
```

Description e Discernment são as duas metades do mesmo ciclo. Uma primeira resposta fraca costuma ser sinal de que preciso melhorar a descrição, não de desistir.

## Checklist rápido

- [ ] Eu sei como é um bom resultado?
- [ ] A IA deve fazer isto, ajudar nisto ou ficar de fora?
- [ ] Dei contexto, formato e restrições?
- [ ] Conferi os fatos e o raciocínio, e não só o texto?
- [ ] Há dados sensíveis no que compartilhei?
- [ ] Eu assinaria embaixo?
