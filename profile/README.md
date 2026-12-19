<div align="center">

<img src="https://raw.githubusercontent.com/QuasarLang/.github/main/profile/logo.png" alt="Quasar" width="104" />

# Quasar

**Estudo de interpretadores para construir uma linguagem do zero.** Antes de escrever a própria linguagem, a Quasar reúne os interpretadores que melhor ensinam como uma linguagem funciona por dentro: do avaliador de expressões de poucas linhas ao primeiro motor de JavaScript da história.

[![Foco](https://img.shields.io/badge/Foco-interpretadores-161B22?style=for-the-badge)](#trilha-de-estudo)
[![Linguagem](https://img.shields.io/badge/Linguagem-JavaScript-F7DF1E?style=for-the-badge&labelColor=161B22)](#repositórios)
[![Ao vivo](https://img.shields.io/badge/Ao_vivo-Mocha_1995-3a6475?style=for-the-badge)](https://mocha1995.js.org)
[![Parente](https://img.shields.io/badge/Parente-DataForge-E0A800?style=for-the-badge&labelColor=1f2937)](https://github.com/dataforge-df)

[O que é a Quasar](#o-que-é-a-quasar) · [Como uma linguagem funciona](#como-uma-linguagem-funciona) · [Trilha de estudo](#trilha-de-estudo) · [Stack](#stack) · [Repositórios](#repositórios) · [Próximos passos](#próximos-passos)

</div>

---

### O que é a Quasar

A Quasar é um laboratório de linguagens de programação. Os repositórios daqui são forks escolhidos para estudo, com o
crédito ao autor original, e cobrem cada camada de um interpretador: análise léxica, análise sintática, árvore
sintática abstrata (AST), avaliação e ambiente de execução. O que se aprende aqui alimenta a construção de linguagens
próprias, como a [DataForge](https://github.com/dataforge-df).

### Como uma linguagem funciona

```mermaid
flowchart LR
  C["Código-fonte"] --> L["Lexer<br/>texto vira tokens"]
  L --> P["Parser<br/>tokens viram AST"]
  P --> A["AST<br/>árvore do programa"]
  A --> E["Avaliador<br/>percorre a árvore"]
  E --> R["Resultado"]
  A -.-> V["Visualização da AST<br/>no navegador"]
```

| Camada | Onde estudar |
|---|---|
| Lexer e tokens | `simple-js-interpreter`: tokens, precedência e expressões aritméticas |
| Parser e AST | `js-interpreter`: parser próprio e visualização da AST no navegador |
| Avaliação sobre um parser pronto | `evaljs`: interpretador de JavaScript sobre o parser Acorn |
| Um motor completo e histórico | `mocha1995`: o primeiro motor de JavaScript, de 1995, compilado para o navegador |

### Trilha de estudo

1. **Calculadora**: leia `simple-js-interpreter` e implemente um operador novo (potência, por exemplo).
2. **Árvore**: rode `js-interpreter`, escreva um programa curto e acompanhe a AST se formando.
3. **Escopo e funções**: em `evaljs`, siga como variáveis, closures e chamadas são resolvidas.
4. **História**: abra o [Mocha 1995](https://mocha1995.js.org) e compare as decisões de 1995 com as de hoje.

### Stack

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Acorn](https://img.shields.io/badge/Acorn-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Babel](https://img.shields.io/badge/Babel-F9DC3E?style=flat-square&logo=babel&logoColor=black)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Emscripten](https://img.shields.io/badge/Emscripten-2F5A8B?style=flat-square&logo=webassembly&logoColor=white)
![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white)

### Repositórios

#### Interpretadores de estudo

| Repositório | O que tem | Acesso |
|---|---|---|
| [simple-js-interpreter](https://github.com/QuasarLang/simple-js-interpreter) | Fork de um interpretador simples em Node.js: lexer, parser e avaliador de expressões matemáticas com tokens, precedência, constantes e renderização em MathJax. Referência de estudo para a Quasar. | público · fork de [dipeshpatil/simple-js-interpreter](https://github.com/dipeshpatil/simple-js-interpreter) |
| [js-interpreter](https://github.com/QuasarLang/js-interpreter) | Fork do js-interpreter: interpretador simples de JavaScript com parser próprio e visualização da AST no navegador, feito como projeto de graduação e usado como referência para a Quasar. | público · fork de [childrentime/js-interpreter](https://github.com/childrentime/js-interpreter) · [site](https://js-interpreter.vercel.app) |
| [evaljs](https://github.com/QuasarLang/evaljs) | Fork do eval.js: interpretador de JavaScript escrito em JavaScript sobre o parser Acorn, útil onde eval() é proibido e como referência para a linguagem Quasar. | público · fork de [marten-de-vries/evaljs](https://github.com/marten-de-vries/evaljs) |
| [mocha1995](https://github.com/QuasarLang/mocha1995) | Fork do Mocha 1995: o primeiro motor de JavaScript, escrito por Brendan Eich em 1995 no Netscape, portado e compilado de volta para JS e WebAssembly com Emscripten. | público · fork de [doodlewind/mocha1995](https://github.com/doodlewind/mocha1995) · [site](https://mocha1995.js.org) |

### Próximos passos

- Especificação da sintaxe da Quasar e um lexer próprio com testes.
- Parser recursivo descendente e visualizador de AST.
- Interpretador com escopo léxico e uma biblioteca padrão mínima.

As licenças e os créditos de cada fork continuam sendo os do projeto original.

### Contato

[DataForge](https://github.com/dataforge-df) · [estevamsouza.com.br](https://estevamsouza.com.br) · [GitHub @estevam5s](https://github.com/estevam5s) · [contato@estevamsouza.com.br](mailto:contato@estevamsouza.com.br)

<sub>© Estevam Souza · Quasar</sub>
