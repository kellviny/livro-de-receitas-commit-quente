# Visão do Produto – Livro de Receitas Commit Quente

## Declaração de visão

**Para** estudantes e famílias que cozinham em casa e consultam receitas pelo celular,
**que** precisam achar rápido um prato fácil de preparar e com instruções claras,
**o** Livro de Receitas Commit Quente **é** uma coleção colaborativa de receitas em Markdown, navegável direto no GitHub,
**que** organiza os pratos por categoria e deixa qualquer receita a dois cliques do menu principal.
**Diferente de** sites de receitas cheios de anúncios e textos longos antes do modo de preparo,
**nosso produto** usa um modelo único para todas as receitas (ingredientes, modo de preparo e navegação) e aceita contribuições de outras equipes por Pull Request com revisão.

## Público-alvo

As personas estão descritas em [PERSONAS.md](PERSONAS.md):

- **Luiz Mario**, estudante que mora sozinho e quer refeições rápidas (saladas, massas e carnes de frigideira).
- **Isabele Maria**, professora e mãe que cozinha para a família e procura sopas, carnes de panela e sobremesas com rendimento claro.

## Problemas que o produto resolve

- Receitas espalhadas e sem padrão de escrita.
- Dificuldade de achar um prato pela categoria.
- Links e páginas que levam a lugar nenhum.

## Objetivos da versão 1.0.0

1. Oferecer receitas nas cinco categorias: saladas, carnes, sopas, massas e sobremesas.
2. Manter o [menu.md](../menu.md) como índice único, com todos os links funcionando.
3. Garantir que toda receita tenha os botões **Voltar à Categoria** e **Voltar ao Menu Principal**.
4. Receber pelo menos duas receitas de equipes externas, revisadas e registradas em [revisao-externa.md](revisao-externa.md).

## Fora do escopo

- Site próprio, aplicativo ou banco de dados: o livro é lido no próprio GitHub.
- Busca por ingrediente, avaliações e comentários de leitores.
- Informações nutricionais.

## Como medimos o sucesso

- Nenhum link quebrado no menu e nas receitas.
- Todas as receitas seguem o modelo definido em [CONTRIBUTING.md](../CONTRIBUTING.md).
- Todo Pull Request mesclado na `main` teve no mínimo 3 aprovações, conforme o [DOD_DOR.md](DOD_DOR.md).
