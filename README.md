# Excel nas Escolas Públicas

Projeto de extensão universitária em que ministrei uma formação de Excel para estudantes do ensino
técnico da rede estadual de São Paulo, com um glossário visual criado como material de apoio
permanente.

**Site usado na formação:** https://glossario-excel.vercel.app

![Glossário do Excel](docs/glossario.png)

---

## Contexto

O projeto faz parte das atividades de extensão do curso de **Análise e Desenvolvimento de Sistemas
da UNG**, em 2026, e foi realizado em grupo com colegas da graduação. Minha responsabilidade foi
ministrar a formação para os estudantes.

A proposta da extensão é levar o conhecimento da graduação para fora da universidade, atendendo a
uma necessidade real da comunidade. Escolhemos o Excel por ser uma competência transversal no
ensino técnico: planilhas aparecem em praticamente toda vaga de estágio e de primeiro emprego,
seja em desenvolvimento de sistemas, logística ou farmácia.

## A formação

| | |
|---|---|
| **Público** | Estudantes do curso técnico em Desenvolvimento de Sistemas de uma escola estadual de SP (SEDUC-SP) |
| **Participantes** | 23 estudantes |
| **Data** | 27 de novembro de 2026 |
| **Formato** | Encontro presencial, com duração de duas aulas |
| **Nível** | Do básico em diante: interface, fórmulas, funções e organização de dados |

Como a formação tinha um único encontro, o maior risco era o conteúdo se perder depois. Por isso o
projeto inclui um glossário: um material de consulta que continua disponível para os estudantes e
para os professores da escola depois da formação.

## O glossário

Uma página web de consulta rápida, pensada para ser usada ao lado do Excel aberto.

- **36 passo a passos ilustrados.** Cada tarefa (inserir linha, criar tabela, formatação
  condicional, congelar cabeçalho, entre outras) aparece como uma sequência de telas do Excel
  desenhadas em HTML e CSS, com o ponto do clique destacado.
- **Mais de 90 verbetes** organizados em categorias: cálculos básicos, funções de matemática,
  estatística, lógica, texto, data e pesquisa (como `SOMASE`, `CONT.SE`, `SE` e `PROCV`), conceitos,
  atalhos e mensagens de erro.
- **Exemplo visual nas funções principais**, mostrando a fórmula, as células usadas e o resultado.
- **Busca sem acento e filtro por categoria**, para encontrar "media" ou "procv" digitando do jeito
  que o estudante digitaria.
- **Tema claro e escuro** e layout responsivo, para consulta também pelo celular.

Todos os nomes de funções e atalhos seguem o **Excel em português**.

### Decisões técnicas

| Decisão | Motivo |
|---|---|
| Página única em HTML, CSS e JavaScript, sem dependências | Abre em qualquer computador da escola, sem instalação. |
| Telas do Excel desenhadas em HTML e CSS, não em imagem | O material fica leve, nítido em qualquer tela, e cada passo é descrito por dados, o que facilita incluir novos passo a passos. |
| Conteúdo descrito em estruturas de dados | Cada verbete e cada passo é um registro; a interface é gerada a partir deles. |
| Normalização Unicode na busca | Remove acentos antes de comparar, então "funcao" encontra "Função". |

## Resultados

- Formação realizada com **23 estudantes** do curso técnico em Desenvolvimento de Sistemas.
- Glossário publicado como material permanente, de acesso livre.
- Participação registrada por declaração da unidade escolar para a validação da extensão na UNG.

## Privacidade

Por envolver estudantes menores de idade, este repositório não contém fotos, nomes ou qualquer dado
pessoal dos participantes, em conformidade com a LGPD. Os nomes que aparecem nos exemplos do
glossário são fictícios.

## Estrutura

```
glossario/index.html   glossário (página única)
docs/                  imagens de documentação
```

## Autor

**João Victor Catanante**, estudante de Análise e Desenvolvimento de Sistemas na UNG e professor
de Desenvolvimento de Sistemas na rede estadual de São Paulo.

[GitHub](https://github.com/Jhon-catanante)
