# Prompt Engineering para Desenvolvedores

## O que é Prompt Engineering


- A engenharia de prompts é o processo em que você orienta as soluções de inteligência artificial generativa (IA 
generativa) para gerar os resultados desejados. 
- Embora a IA generativa tente imitar os humanos, ela requer instruções detalhadas para criar resultados relevantes e de 
alta qualidade. 
- Na engenharia de prompt, você escolhe os formatos, frases, palavras e símbolos mais adequados para orientar a IA a 
interagir com seus usuários de forma mais significativa

## Importância para Desenvolvedores

- Desenvolver e manter
- Explorar possibilidades
- Automatizar tarefas repetitivas
- Obter soluções rápidas
- Auxiliar em processos complexos de desenvolvimento
- Aprimorar a colaboração

# Utilização e possibilidades

- Documentação e Design Docs
- Implementação
- Code Review
- Mastermind e brainstorming


## Documentação e Design Docs

- Requisitos e Produto // TRD, PRD, FRD, User Stories
- Design e Arquitetura // System Design (HL), Low-Level Design (LLD), C4
- Decisões Técnicas // ADRs, RFCs
- Engineering Guidelines // Coding Standards, Code Review, - Testing, CI/CD, Security
- Ops e Infra // Runbook, Playbook, Infrastructure Design Document, Post-morten


## Implementação

- Exploração
- Contextualização
- Tarefas e Plano de Ação
- Workflow e Rules
- Testing
- Debugging
- Refactoring
- Análise de Performance
- Commit & Pull Requests

## Code Review

- Análise de Discrepâncias // Implementação reflete a documentação
- Verificações de implementação de features
- Testabilidade e cobertura  de código
- Verificação de bugs
- Documentação / Comentários Internos
- Coding Standards

## Tipos de Prompts e Variações

Existem diversas categorias e técnicas de prompts que podem ser utilizadas por desenvolvedores para otimizar suas 
interações com IAs. Cada tipo oferece vantagens específicas dependendo do contexto e caso de uso, desde tarefas simples 
sem exemplos prévios até raciocínios complexos e estruturados que melhoram significativamente a qualidade e precisão das 
respostas. 

## Exemplos

- Zero-Shot
- One-Shot / Few-Shot
- Chain of Thought (CoT)
- Skeleton of Thought (SoT)
- Tree of Thought (ToT)
- Self-Consistency
- Directional Stimulus
- ReActing

## Zero-Shot
Zero-Shot Prompting é uma técnica onde o modelo de linguagem recebe apenas a descrição da tarefa, sem nenhum 
exemplo anterior. O objetivo é avaliar a capacidade do modelo de generalizar e resolver o problema com base apenas na instrução textual.

### Estudo
Essa abordagem ganhou destaque com o paper "Language Models are Few-Shot Learners" de Brown et al. (2020), 
publicado pela OpenAI. Nesse estudo, os pesquisadores demonstraram que modelos como o GPT-3 conseguem realizar 
tarefas complexas apenas com uma boa descrição da tarefa no prompt, mesmo sem exemplos anteriores.

### Quando utilizar
- A tarefa é simples e bem conhecida pelo modelo (por exemplo, perguntas factuais).
- Não há tempo ou espaço para adicionar exemplos.
- Deseja-se testar a capacidade base do modelo de interpretar a tarefa.
- É preciso processar uma grande quantidade de tarefas distintas e breves com o menor custo de tokens.

### Link do paper
- https://arxiv.org/abs/2005.14165

### Vantagens
- Baixo custo de preparação do prompt.
- Alta escalabilidade.
- Rápido para experimentação

### Limitações
- Pode falhar em tarefas mais complexas ou menos frequentes para o modelo.
- Não oferece controle sobre o formato da resposta.
- Dependente da compreensão implícita do modelo sobre a tarefa.
- Alucinação de respostas: o modelo pode gerar conteúdo incorreto com alta confiança.
- Variação com pequenas mudanças na formatação: prompts semanticamente equivalentes podem gerar resultados diferentes.
- Dificuldade em tarefas de raciocínio lógico, análises comparativas ou inferência fora do contexto factual.

### Estratégias de Mitigação

Mesmo mantendo a proposta de não fornecer exemplos, algumas práticas ajudam a melhorar os resultados com Zero-Shot 
Prompting:

#### Especificidade:
Instruções claras, que detalham o que se espera, aumentam a precisão.
- Exemplo ruim: "Analise esse código"
- Melhorado: "Explique o que esse código Java faz e liste possíveis problemas de performance."
#### Linguagem declarativa e orientada à Tarefa:
- Preferência por comandos diretos a perguntas abertas.
- Exemplo: "Liste os principais motivos para erros de memória em da linguagem Java."
#### Sinalização do formato esperado:
Solicitação explícita de listas, tópicos, parágrafos curtos etc.
- Exemplo: "Responda em forma de tópicos." ou "Escreva uma explicação de 3 parágrafos."

#### In-Context Instruction Learning
Mesmo sem exemplos, prompts estruturados com clareza (persona, formato, objetivo) ajudam o modelo a responder melhor. 
Instruções mais detalhadas melhoram a performance zero-shot.

- Antes: "Explique o que é uma goroutine"
- Depois: "Você é um especialista em Go. Escreva dois parágrafos explicando o que é uma goroutine, como ela é usada e quais são suas limitações. Seja claro, técnico e direto."

#### Boas práticas da Microsoft
- Especificar o papel do modelo ("Você é um especialista em...")
- Especificar a saída desejada ("Responda em tópicos" ou "Formato JSON")
- Garantir que o modelo compreenda a meta ("Seu objetivo é...")

Exemplo: "Você é um consultor técnico. Seu trabalho é analisar este trecho de código e sugerir melhorias de performance. 
Responda em tópicos e justifique cada sugestão."

#### Importante:
Apesar desse exemplo fornecer instruções estruturadas, não apresenta nenhum exemplo anterior. O modelo precisa inferir a tarefa com base apenas na instrução natural.


## One-Shot / Few-Shot
Few-Shot Prompting é uma técnica onde fornecemos um pequeno número de exemplos (normalmente entre 1 e 5) para que o modelo entenda o padrão de entrada e saída antes de gerar uma nova resposta. O modelo "aprende" apenas com base nesses exemplos, dentro do próprio prompt, sem qualquer re-treinamento.

#### Estudo
A técnica foi formalizada no artigo seminal <Language Models are Few-Shot Learnersî de Brown et al. (2020), que apresentou o GPT-3 e sua capacidade de realizar tarefas complexas com apenas alguns exemplos embutidos na entrada textual.

#### Quando utilizar
- A tarefa tem múltiplas formas de execução válidas, e você deseja orientar o estilo da resposta.
- O modelo comete erros ou se comporta de forma inconsistente em Zero-Shot.
- A tarefa é relativamente complexa ou específica, e pode se beneficiar de demonstrações diretas.
- É necessário replicar padrões linguísticos, técnicos ou formais específicos.

#### Link do paper 
- https://arxiv.org/abs/2005.14165

#### Vantagens
- Precisão aumentada: exemplos ajudam o modelo a compreender nuances da tarefa.
- Consistência de estilo: útil para gerar código/documentação com padronização.
- Pouco custo de engenharia: mais simples do que treinar modelos.

#### Limitações
- Custo em tokens: exemplos ocupam espaço no prompt, reduzindo espaço para contexto.
- Dependência da qualidade dos exemplos: exemplos ambíguos ou mal formulados comprometem a resposta.
- Fragilidade à ordem: mudar a ordem dos exemplos pode afetar o desempenho.

#### Estrutura e exemplos
Exemplo 1: 
Entrada: <texto de entrada>
Saída: <resposta esperada>

Exemplo 2: 
Entrada: <texto de entrada>
Saída: <resposta esperada>


Prompt:
```
"Gere testes unitários para funções em Java"
Exemplo:
metodo:
public int soma(int a, int b) {
    return a + b;
}
Teste:
@Test
void testSoma() {
    int r = soma(2, 3);
    if (r != 5) {
        fail("esperado 5, obteve " + r);
    }
}
metodo:
public int multiplica(int a, int b) {
    return a * b;
}
Teste:
```

- Resultado esperado:
O modelo gera o teste para Multiplica seguindo o estilo e estrutura do exemplo anterior, com nomes de funções, variáveis e 
mensagens consistentes.

