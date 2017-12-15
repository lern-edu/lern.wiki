- [Ferramentas](#Ferramentas)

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

Vamos entender melhor o fluxo de execução com a explicação dos boards que compões o board de tarefas
