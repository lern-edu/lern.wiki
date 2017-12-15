# Index
- [Ferramentas](#ferramentas)
  - [GitHub e GitFlow](#github-e-gitflow)
  - [ZenHub](#zenhub)
    - [New Issues](#new-issues)
    - [Icebox](#icebox-snowman)
    - [Backlog](#backlog)
    - [Sprint Backlog](#sprint-backlog)
    - [Writing Tests](#writing-tests)
    - [In Development](#in-development)
    - [Review/Quality Assurance](#reviewquality-assurance)
    - [Done](#done)
- [Fluxo de trabalho](#fluxo-de-trabalho)
  - [Commits](#commits)
  - [Documetação](#documetação---jsdoc)
  - [Card marcado](#card-marcado-yellow_heart)
  - [Pegar tarefas](#pegar-tarefas)
    - [Ramificação existente](#ramificação-existente-evergreen_tree)
    - [Nova branch](#nova-branch-seedling)
    - [SUPER BUG](#super-bug-trollface)
  - [Finalizar trabalho](#finalizar-trabalho)
  - [Rever trabalho](#rever-trabalho)

# Ferramentas
As seguintes ferramentas serão utilizadas para composição do processo de desenvolvimento:
* [GitHub](https://github.com/) - Controle de versão
* [ZenHub](https://www.zenhub.com/) - Board de tarefas
* [GitFlow](https://danielkummer.github.io/git-flow-cheatsheet/index.pt_BR.html) - Auxiliar de controle de versão

## GitHub e GitFlow
Essas duas ferramentas vão compor o gerenciamento de versões. Teremos cinco tipos de ramificações no repo:
1. **master** - Contém o código do app que está em produção
2. **develop** - Ramificação intermediária que absorverá várias mudanças de novas implementações de features (equivale a uma _milestone_)
3. **feature/desc-issue-#nº** - Desenvolvimento de funcionalidade acontece sempre em um branch com essa denominação (equivale a uma _issue_ sem marcação de _bugfix_)
4. **hotfix/desc-issue-#nº** - Correção de bug que deve ir logo para produção! (equivale a uma _issue_ de _bugfix_)
5. **release/vX.X.X** - Preparativos para lançar uma nova versão em produção para verificação de bugs e pequenas melhorias

## ZenHub
Recomendo muito a leitura do artigo publicado pela equipe do Zenhub para compor o gerenciamento de projeto. Muita coisa aqui é fundamentada nesse artigo: [https://www.zenhub.com/guides/project-management-with-zenhub](https://www.zenhub.com/guides/project-management-with-zenhub).

Vamos entender melhor o fluxo de execução com a explicação dos boards que compões o board de tarefas:

### New Issues
Todas as tarefas criadas inicialmente são colocadas aqui para serem classificadas posteriormente

### Icebox :snowman:
Estão agrupadas aqui todas as tarefas de baixa prioridade ou/e alta complexidade que podem ser desenvolvidas em um futuro relativamente distante. É como um repositório de boas ideias de implementação.

### Backlog
São todas as Issues que não couberam no intervalo do Sprint atual, mas ela possuem uma prioridade maior de desenvolvimento

### Sprint Backlog
Daqui pra frente estarão todas as Issues que devem ser terminadas até o final do Sprint. Além de agrupadas nessa pipeline essas Issues devem estar agrupadas em uma milestone.

### Writing Tests
Antes de partir para o desenvolvinto, caso possua desenvolvimento de alguma lógica, deve ser desenvolvido o teste de unidade para tal.

### In Development
Aqui finalmente consiste no desenvolvimento da aplicação. Ao término será criado uma pull request para essa feature.

### Review/Quality Assurance
Por fim, alguém irá avaliar o código desenvolvido a fim de evitar bugs. Caso a pull request for reprovada a Issue será recolocada no **Sprint Backlog**. Importante ser cuidadoso pois além de rever o código alguém no futuro terá que avaliar novamente.

### Done
Aqui fica o histórico do nosso trabalho. :ok_hand:

# Fluxo de trabalho
Uma definição detalhada e clara do que fazer primeiro vai ajudar a todos a manter uma boa produtividade!

## Commits
**Todos os commits devem conter ao final o número da issue!**
`'commit inicial` **#1**`'`
**Todos os commits!**

## Documetação - [JSDoc](http://usejsdoc.org/)
**Muito importante comentar todo o código!**
Sempre será necessário adicionar a pasta com a documentação criada no arquivo `jsdoc.json`. Para gerar a documentação veja a opção `jsdoc` disponível via [package.json](https://github.com/lern-edu/lern#npm-run)

## Card marcado :yellow_heart:
Você pode ser a pedra no sapato de alguém :shoe:

Por isso fique atento se existe alguma tarefa designada para você com a marcação especial **block**:yellow_heart: de amarelo.
Se houver algum card assim para você, discuta com quem criou essa marcação para você qual o tamanho da necessidade de execução para saber se a prioridade é maior do que o que você está fazendo atualmente.

## Pegar tarefas

### Ramificação existente :evergreen_tree:
Certifique se o card já não possui um branch para o desenvolvimento daquela tarefa. Se o card estiver marcado com a tag **pull request deny**:purple_heart: com certeza já existe um branch para tal tarefa, logo use-o: `git flow feature pull desc-issue#nº`.

### Nova branch :seedling:
**Caso não exista um branch para tarefa** ela estará marcada como **bugfix**:broken_heart: ou **feature**:blue_heart:, logo deve criar uma feature para isso. Todas essas tarefas vão requerir um novo branch feature para resolução, mesmo que seja um bugfix `git flow feature start desc-issue-#nº`. Fique atento ao número da issue, ela sempre deve ser colocada ao **final do nome do branch**. Por exemplo o card é a issue 1, logo o nome da feature será primeira-issue-**#1**.

### SUPER BUG :trollface:
Sempre que houver uma tag **SUPER BUG**:tangerine: para você significa que é uma correção urgente que deve inclusive ser publicada no branch master para ir o mais rápido possível! Para isso crie uma hotfix via git flow: `git flow hotfix start vX.X.X+1`, se a versão atual é v0.0.1, no hotfix será v0.0.2.

## Finalizar trabalho
Por fim crie um pull request para o branch em que você produziu seu trabalho e atribua a alguém que não seja você para rever seu código. 
**Todas as pull requests devem ter o mesmo nome do branch** :bangbang:

Para ter certeza que terminou seu trabalho se faça as seguintes perguntas:
- Quais são os requisitos do meu card que eu deveria ter desenvolvido?
- O trabalho que realizei entrega todos eles?
- Rodei todos os testes do projeto e passou em todos?
- Meu código está claro? Qualquer pessoa que ler conseguirá entender facilmente?
- Fiz as documentações corretamente?
- Selecionei corretamente os arquivos para commit?
- Coloquei o código do card na mensagem do commit?
- Escrevi corretamente e de forma clara a mensagem do commit?
- Outra pessoa lendo a mensagem entenderia bem o que foi realizado?
- Eu realizei o commmit?

## Rever trabalho
Sempre ao avaliar o trabalho de alguém além de ser um tanto criterioso, fique atento a descrição da tarefa que irá possuir uma **definição de pronto**, esse é o objetivo a ser atingido.