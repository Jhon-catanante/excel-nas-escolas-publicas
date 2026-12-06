# Excel nas Escolas Públicas

Projeto de extensão universitária em que ministrei uma formação de Excel para estudantes do ensino
técnico da rede estadual de São Paulo, apoiada por um site com glossário visual, registro de
presença e prova online.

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
projeto inclui um site com três partes: o glossário, que continua disponível como material de
consulta depois da formação, o registro de presença e uma prova para medir o aprendizado no
mesmo dia.

## O site

### Glossário

Página de consulta rápida, pensada para ser usada ao lado do Excel aberto.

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

### Presença

Formulário em que cada estudante registra nome, turma, uma nota de 1 a 5 para a aula e um
comentário livre. Os registros comprovam a participação e trazem a avaliação da aula pelos próprios
estudantes.

### Prova

Avaliação com 30 questões de múltipla escolha sobre o que foi trabalhado no encontro: endereço de
células, ordem das operações, `MÉDIA`, `SOMA`, `SE`, alça de preenchimento, referência relativa,
formatação condicional e erros comuns. A ordem das questões e das alternativas é embaralhada para
cada estudante, e o resultado é enviado para o banco de dados para acompanhamento.

Parte das questões trata de erros comuns de quem está começando, como
dividir duas vezes com `=MÉDIA(B2:E2)/4`, digitar `6.5` com ponto no Excel em português ou criar
uma referência circular.

### Decisões técnicas

| Decisão | Motivo |
|---|---|
| Página única em HTML, CSS e JavaScript, sem dependências | Abre em qualquer computador da escola, sem instalação. |
| Telas do Excel desenhadas em HTML e CSS, não em imagem | O material fica leve, nítido em qualquer tela, e cada passo é descrito por dados, o que facilita incluir novos passo a passos. |
| Conteúdo descrito em estruturas de dados | Cada verbete e cada passo é um registro; a interface é gerada a partir deles. |
| Normalização Unicode na busca | Remove acentos antes de comparar, então "funcao" encontra "Função". |
| Presença e prova gravadas no Supabase pela API REST, só com permissão de inserção | Os estudantes enviam dados pelo navegador, mas as políticas de Row Level Security não permitem que ninguém leia, altere ou apague os registros pela API pública. |
| Questões e alternativas embaralhadas no navegador | Reduz a cola entre estudantes sentados lado a lado na mesma sala. |

## Resultados

- Formação realizada com **23 estudantes** do curso técnico em Desenvolvimento de Sistemas.
- Presença e prova registradas pelo próprio site, no dia da formação.
- Glossário publicado como material permanente, de acesso livre.
- Participação registrada por declaração da unidade escolar para a validação da extensão na UNG.

## Privacidade

Por envolver estudantes menores de idade, este repositório não contém fotos, nomes, respostas ou
qualquer dado pessoal dos participantes, em conformidade com a LGPD. Os registros de presença e de
prova ficam apenas no banco de dados, sem acesso público de leitura. Os nomes que aparecem nos
exemplos do glossário são fictícios.

## Estrutura

```
site/index.html      glossário
site/presenca.html   registro de presença
site/prova.html      prova online
docs/                imagens de documentação
```

## Autor

**João Victor Catanante**, estudante de Análise e Desenvolvimento de Sistemas na UNG e professor
de Desenvolvimento de Sistemas na rede estadual de São Paulo.

[GitHub](https://github.com/Jhon-catanante)
