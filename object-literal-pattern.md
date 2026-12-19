---
title: "Object Literal Pattern em JavaScript: como organizar módulos, métodos e estado"
seo_title: "Object Literal Pattern em JavaScript: guia prático"
slug: "object-literal-pattern"
meta_description: "Aprenda o Object Literal Pattern em JavaScript com exemplos, métodos, this, namespaces, encapsulamento, módulos ES e boas práticas."
focus_keyphrase: "Object Literal Pattern"
related_keywords:
  - "object literal JavaScript"
  - "padrões de projeto JavaScript"
  - "objetos JavaScript"
  - "namespace JavaScript"
  - "this JavaScript"
  - "Module Pattern JavaScript"
  - "ES Modules"
  - "encapsulamento JavaScript"
  - "closures JavaScript"
category: "JavaScript"
tags:
  - "JavaScript"
  - "Object Literal Pattern"
  - "Design Patterns"
  - "Programação"
  - "Encapsulamento"
  - "ES Modules"
  - "Namespace"
  - "Boas Práticas"
excerpt: "Entenda como organizar propriedades e métodos com objetos literais, conheça os limites desse padrão e aprenda a evoluir para módulos e estado privado em JavaScript."
featured_image_alt: "Ilustração de código JavaScript com objetos literais, propriedades, métodos e módulos organizados"
featured_image_title: "Object Literal Pattern em JavaScript"
---

# Object Literal Pattern em JavaScript: como organizar módulos, métodos e estado

O **Object Literal Pattern** é uma maneira simples de reunir dados e funções relacionados dentro de um objeto JavaScript. Em vez de espalhar variáveis e funções por diferentes partes do código, podemos expor uma interface organizada sob um único nome.

Essa técnica foi particularmente útil em aplicações desenvolvidas antes da introdução dos módulos nativos do ECMAScript, quando evitar conflitos entre variáveis globais era uma preocupação frequente. No entanto, ela continua relevante em projetos modernos: objetos literais são utilizados para representar configurações, agrupar operações, modelar dados e construir pequenas APIs.

Existe, porém, uma diferença importante entre organizar código e proteger sua implementação. Um objeto literal não torna automaticamente suas propriedades privadas. Assim, precisamos compreender onde o padrão é suficiente e quando devemos recorrer a closures, classes ou ES Modules.

Neste artigo, vamos estudar o padrão desde sua sintaxe até uma refatoração de um pequeno gerenciador de tarefas, mantendo os exemplos centrais do texto original e atualizando-os para o JavaScript moderno.

*Publicado originalmente em 27/06/2019 no Viciados em Aprender. Revisado em 19/12/2026.*

## 1. O que é o Object Literal Pattern?

Um objeto literal é uma expressão que cria um objeto diretamente, utilizando chaves e declarações de propriedades. Por exemplo:

```javascript
const produto = {
  nome: "Caderno",
  preco: 25,
  disponivel: true,

  descrever() {
    return this.nome + " custa R$ " + this.preco;
  },
};

console.log(produto.descrever());
// Caderno custa R$ 25
```

Nesse objeto, temos três propriedades que armazenam dados e um método responsável por descrever o produto. A chamada `produto.descrever()` utiliza a própria estrutura do objeto para acessar as informações associadas a ele.

A sintaxe de objeto literal faz parte da linguagem. Já a expressão **Object Literal Pattern** descreve uma técnica de organização que se vale dessa sintaxe para reunir responsabilidades relacionadas.

O padrão não exige jQuery, bibliotecas externas ou frameworks. Também não corresponde a um dos 23 padrões de projeto do catálogo clássico do Gang of Four. Trata-se de um modo idiomático de estruturar código JavaScript, historicamente associado à organização de namespaces e módulos.

## 2. Por que agrupar funções em um objeto?

Imagine um script responsável por gerar identificadores sequenciais:

```javascript
let contador = 1;

function inicializar() {
  contador = 1;
}

function incrementar() {
  contador += 1;
}

function obterProximo() {
  const atual = contador;
  incrementar();
  return atual;
}
```

Esse código funciona. Entretanto, em um script clássico, nomes declarados no escopo global podem competir com os nomes utilizados por outros scripts. Além disso, não fica evidente que todas as funções pertencem à mesma responsabilidade.

Podemos reorganizar o exemplo assim:

```javascript
const sequencia = {
  contador: 1,

  inicializar() {
    this.contador = 1;
  },

  incrementar() {
    this.contador += 1;
  },

  obterProximo() {
    const atual = this.contador;
    this.incrementar();
    return atual;
  },
};

console.log(sequencia.obterProximo()); // 1
console.log(sequencia.obterProximo()); // 2
console.log(sequencia.obterProximo()); // 3

sequencia.inicializar();

console.log(sequencia.obterProximo()); // 1
```

Agora, os dados e as operações estão reunidos em `sequencia`. Quem utiliza essa estrutura não precisa chamar três funções soltas; basta acessar os métodos por meio do objeto.

O exemplo revisita o gerador `simpleguid` do artigo de 2019. Contudo, é mais preciso chamá-lo de **contador sequencial**, porque ele não implementa um GUID ou UUID globalmente único.

O contador volta a produzir valores anteriores se for reiniciado. Instâncias separadas, abas diferentes, processos distintos e reinicializações também podem gerar números repetidos. Em uma aplicação que exige identificadores persistentes ou distribuídos, utilize uma estratégia apropriada, como identificadores do banco de dados ou UUIDs gerados por `crypto.randomUUID()` em ambientes compatíveis.

Não utilize um contador previsível para produzir tokens de autenticação, senhas ou segredos.

## 3. Como funciona a sintaxe moderna de objetos literais?

O ECMAScript 2015, também conhecido como ES6, consolidou recursos que tornaram a escrita de objetos mais concisa.

### 3.1. Sintaxe abreviada de propriedades

Quando o nome da variável coincide com o nome da propriedade, podemos omitir a repetição.

```javascript
const nome = "Ana";
const idade = 30;

const pessoa = { nome, idade };

console.log(pessoa.nome); // Ana
console.log(pessoa.idade); // 30
```

Nesse caso, `{ nome, idade }` produz as mesmas propriedades e valores que `{ nome: nome, idade: idade }`.

### 3.2. Definição abreviada de métodos

Em códigos antigos, é comum encontrar:

```javascript
const calculadoraAntiga = {
  somar: function (a, b) {
    return a + b;
  },
};
```

A sintaxe moderna permite escrever:

```javascript
const calculadora = {
  somar(a, b) {
    return a + b;
  },

  subtrair(a, b) {
    return a - b;
  },
};

console.log(calculadora.somar(10, 5)); // 15
console.log(calculadora.subtrair(10, 5)); // 5
```

Para chamadas como essas, as duas formas funcionam. A declaração abreviada evita repetição e deixa o objetivo do método mais evidente. Isso não significa que funções tradicionais e métodos abreviados sejam idênticos em todos os aspectos da linguagem.

### 3.3. Nomes calculados de propriedades

Quando o nome de uma propriedade depende de uma expressão, podemos utilizar colchetes:

```javascript
const campo = "email";

const usuario = {
  nome: "Carlos",
  [campo]: "carlos@example.com",
};

console.log(usuario.email); // carlos@example.com
console.log(usuario[campo]); // carlos@example.com
```

Observe a diferença: `usuario.campo` procuraria literalmente uma propriedade chamada `campo`, enquanto `usuario[campo]` utiliza o conteúdo da variável como chave.

### 3.4. Getters e setters

Também podemos definir propriedades acessoras.

```javascript
const termometro = {
  celsius: 25,

  get fahrenheit() {
    return this.celsius * 9 / 5 + 32;
  },

  set fahrenheit(valor) {
    if (!Number.isFinite(valor)) {
      throw new TypeError("Temperatura inválida");
    }

    this.celsius = (valor - 32) * 5 / 9;
  },
};

console.log(termometro.fahrenheit); // 77

termometro.fahrenheit = 68;

console.log(termometro.celsius); // 20
```

O getter calcula um valor quando a propriedade é consultada. O setter executa uma lógica quando ela recebe uma atribuição. Entretanto, nesse exemplo, `celsius` continua sendo uma propriedade pública que pode ser alterada diretamente.

Portanto, getters e setters não garantem encapsulamento se outras propriedades permitem contornar as mesmas regras.

### 3.5. Spread de objetos

O operador de espalhamento permite criar um novo objeto a partir de propriedades próprias e enumeráveis de outros objetos.

```javascript
const padrao = {
  tema: "claro",
  idioma: "pt-BR",
};

const preferencias = {
  ...padrao,
  tema: "escuro",
};

console.log(preferencias);
// { tema: "escuro", idioma: "pt-BR" }
```

Propriedades posteriores substituem as anteriores quando utilizam a mesma chave. A operação cria uma cópia superficial: objetos internos ainda podem ser compartilhados. Ela não copia automaticamente o protótipo nem descritores de propriedade.

## 4. Entendendo this no Object Literal Pattern

Um ponto fundamental é a palavra-chave `this`. Em um método comum chamado como `objeto.metodo()`, ela normalmente referencia o objeto utilizado naquela chamada.

```javascript
const relogio = {
  hora: 10,

  mostrarHora() {
    return this.hora;
  },
};

console.log(relogio.mostrarHora()); // 10

const outroRelogio = {
  hora: 18,
  mostrarHora: relogio.mostrarHora,
};

console.log(outroRelogio.mostrarHora()); // 18
```

O mesmo método foi utilizado em dois objetos. O valor de `this` mudou conforme a chamada.

Por isso, em JavaScript, não devemos presumir que `this` referencia permanentemente o objeto no qual uma função foi declarada.

### 4.1. O problema de separar um método do objeto

Considere este exemplo independente, executado em modo estrito:

```javascript
"use strict";

const painel = {
  titulo: "Relatórios",

  exibir() {
    return this.titulo;
  },
};

const exibir = painel.exibir;

try {
  exibir();
} catch (erro) {
  console.log(erro.name); // TypeError
}
```

A variável `exibir` contém uma referência à função, não uma chamada associada ao objeto `painel`. Nesse contexto, `this` é `undefined`.

Esse problema é frequente ao passar métodos para eventos, callbacks e funções assíncronas.

### 4.2. Como preservar o contexto?

Uma solução é utilizar `bind()`:

```javascript
const painel = {
  titulo: "Relatórios",

  exibir() {
    return this.titulo;
  },
};

const exibir = painel.exibir.bind(painel);

console.log(exibir()); // Relatórios
```

Outra possibilidade é criar uma função intermediária:

```javascript
const executar = () => painel.exibir();

console.log(executar()); // Relatórios
```

A segunda forma funciona porque a função intermediária realiza a chamada diretamente sobre `painel`.

### 4.3. Por que não usar arrow functions indiscriminadamente?

Arrow functions não definem seu próprio `this`. Elas utilizam o contexto léxico em que foram criadas.

Portanto, este código, em um módulo ES, não funciona como talvez um iniciante espere:

```javascript
const usuario = {
  nome: "Ana",
  apresentar: () => this.nome,
};

// Em um módulo ES, usuario.apresentar() lança TypeError.
```

No escopo superior de um módulo ES, `this` é `undefined`. Para métodos que dependem do receptor da chamada, prefira a sintaxe de método:

```javascript
const usuario = {
  nome: "Ana",

  apresentar() {
    return this.nome;
  },
};

console.log(usuario.apresentar()); // Ana
```

As arrow functions continuam úteis quando desejamos manter o contexto da função externa ou quando não precisamos de um receptor dinâmico.

## 5. Namespaces: como evitar a dispersão de nomes

Um namespace é uma maneira de agrupar nomes relacionados para distinguir funcionalidades de diferentes partes de uma aplicação.

Antes dos módulos nativos, era comum encontrar algo parecido com isto:

```javascript
const MinhaAplicacao = {
  configuracao: {
    idioma: "pt-BR",
  },

  usuarios: {
    formatar(nome) {
      return nome.trim();
    },
  },

  mensagens: {
    boasVindas(nome) {
      return "Olá, " + nome + "!";
    },
  },
};

const nome = MinhaAplicacao.usuarios.formatar(" Ana ");

console.log(MinhaAplicacao.mensagens.boasVindas(nome));
// Olá, Ana!
```

A estrutura torna a origem das operações facilmente identificável. Além disso, reduz a quantidade de declarações necessárias no escopo que contém o objeto.

É importante não confundir isso com isolamento completo. Em scripts clássicos de navegador, uma declaração global com `var` pode criar uma propriedade no objeto global. Declarações superiores com `let` e `const`, por sua vez, pertencem ao ambiente léxico global e não criam automaticamente propriedades em `window`, embora ainda possam gerar conflitos de nomes entre scripts.

Nos módulos ES, as declarações possuem escopo de módulo por padrão. Assim, não é preciso expor um grande objeto global apenas para organizar arquivos modernos.

## 6. As limitações do Object Literal Pattern

### 6.1. Propriedades públicas e estado modificável

Retomemos o contador:

```javascript
const sequencia = {
  contador: 1,

  obterProximo() {
    return this.contador++;
  },
};

sequencia.contador = -100;

console.log(sequencia.obterProximo()); // -100
```

A interface do objeto não impediu que um consumidor alterasse diretamente o valor interno. Da mesma forma, seria possível substituir o método por outra função.

Adotar um prefixo como `_contador` pode comunicar que determinado campo é considerado interno pela equipe, mas não cria uma restrição aplicada pela linguagem.

### 6.2. const não torna o objeto imutável

```javascript
const preferencias = {
  tema: "claro",
};

preferencias.tema = "escuro";

console.log(preferencias.tema); // escuro
```

O uso de `const` impede que a variável receba outra referência por uma atribuição posterior. Ele não impede a modificação das propriedades do objeto referenciado.

### 6.3. Object.freeze não fornece privacidade

```javascript
const config = Object.freeze({
  tema: "claro",
  interface: {
    tamanhoFonte: 16,
  },
});

config.interface.tamanhoFonte = 20;

console.log(config.interface.tamanhoFonte); // 20
```

`Object.freeze()` restringe alterações nas propriedades do próprio objeto congelado. Entretanto, não congela recursivamente os objetos internos e não esconde informação.

Além disso, congelar uma estrutura que guarda um contador como propriedade impediria sua atualização normal. Para proteger estado mutável, é melhor limitar o acesso ao estado do que simplesmente congelá-lo.

### 6.4. Uma única instância pode criar compartilhamento involuntário

O literal produz um objeto a cada avaliação da expressão. Se várias partes da aplicação utilizarem a mesma referência exportada, compartilharão as alterações daquele objeto.

Isso é interessante para configurações comuns, mas pode causar problemas em testes independentes ou quando diferentes usuários precisam manter estados distintos. Um objeto compartilhado também não equivale a um singleton universal entre processos, abas ou diferentes ambientes de execução.

### 6.5. Objetos gigantes são difíceis de manter

Agrupar todas as funcionalidades da aplicação em um único objeto pode produzir centenas de linhas com responsabilidades misturadas. O problema não está na quantidade de vírgulas em si, mas na dificuldade de entender, testar e modificar partes independentes.

Ferramentas como linters, formatadores e a vírgula final em literais ajudam a prevenir erros de edição. Mesmo assim, a separação por responsabilidade continua necessária.

## 7. Projeto prático: gerenciador de tarefas

O artigo original utilizava um módulo de tarefas com operações de cadastro, importação, exportação e compartilhamento. Vamos começar com uma versão funcional, sem dependências externas.

```javascript
const tarefas = {
  itens: [],
  proximoId: 1,

  adicionar(titulo) {
    if (typeof titulo !== "string" || !titulo.trim()) {
      throw new TypeError("Informe um título válido");
    }

    const tarefa = {
      id: this.proximoId++,
      titulo: titulo.trim(),
      concluida: false,
    };

    this.itens.push(tarefa);
    return { ...tarefa };
  },

  listar() {
    return this.itens.map((tarefa) => ({ ...tarefa }));
  },

  concluir(id) {
    const tarefa = this.itens.find((item) => item.id === id);

    if (!tarefa) {
      return false;
    }

    tarefa.concluida = true;
    return true;
  },

  remover(id) {
    const indice = this.itens.findIndex((item) => item.id === id);

    if (indice === -1) {
      return false;
    }

    this.itens.splice(indice, 1);
    return true;
  },
};

const primeira = tarefas.adicionar("Estudar JavaScript");
tarefas.adicionar("Revisar padrões de projeto");
tarefas.concluir(primeira.id);

console.log(tarefas.listar());
```

Resultado esperado:

```javascript
[
  { id: 1, titulo: "Estudar JavaScript", concluida: true },
  { id: 2, titulo: "Revisar padrões de projeto", concluida: false }
]
```

Observe que os métodos `adicionar()` e `listar()` devolvem cópias das tarefas. Como as propriedades desse exemplo armazenam apenas valores primitivos, isso evita que a alteração das cópias modifique os registros originais.

Entretanto, ainda é possível acessar `tarefas.itens` e `tarefas.proximoId` diretamente. A técnica reduz determinados acoplamentos, mas não resolve a exposição do estado.

## 8. Evoluindo para uma factory com estado privado

Uma factory é uma função que cria e devolve objetos. Podemos combinar essa abordagem com closures para manter o estado fora do objeto retornado.

```javascript
function criarGerenciadorTarefas() {
  const itens = [];
  let proximoId = 1;

  function copiar(tarefa) {
    return { ...tarefa };
  }

  return {
    adicionar(titulo) {
      if (typeof titulo !== "string" || !titulo.trim()) {
        throw new TypeError("Informe um título válido");
      }

      const tarefa = {
        id: proximoId++,
        titulo: titulo.trim(),
        concluida: false,
      };

      itens.push(tarefa);
      return copiar(tarefa);
    },

    listar() {
      return itens.map(copiar);
    },

    concluir(id) {
      const tarefa = itens.find((item) => item.id === id);

      if (!tarefa) {
        return false;
      }

      tarefa.concluida = true;
      return true;
    },

    remover(id) {
      const indice = itens.findIndex((item) => item.id === id);

      if (indice === -1) {
        return false;
      }

      itens.splice(indice, 1);
      return true;
    },
  };
}

const estudos = criarGerenciadorTarefas();
const trabalho = criarGerenciadorTarefas();

estudos.adicionar("Estudar módulos");
trabalho.adicionar("Revisar relatório");

console.log(estudos.listar());
console.log(trabalho.listar());
console.log(estudos.itens); // undefined
```

Agora, cada chamada da factory cria seu próprio conjunto de tarefas. Os métodos retornados conseguem acessar as variáveis da função externa devido às closures, mas essas variáveis não são propriedades do objeto público.

Também não há dependência de `this` nesses métodos. Assim, uma chamada como `const listar = estudos.listar; listar();` continua funcionando.

A privacidade descrita aqui é um mecanismo de organização e integridade interna do programa, não uma barreira contra quem controla o ambiente de execução.

## 9. Como dividir a aplicação em ES Modules?

O JavaScript moderno fornece módulos com `import` e `export`. Em vez de criar um objeto global e acrescentar namespaces em vários scripts, podemos manter os componentes em arquivos independentes.

Vamos utilizar a factory da seção anterior e separar a importação e a exportação das tarefas.

```text
projeto/
├── tarefas.mjs
├── intercambio.mjs
└── main.mjs
```

### 9.1. Arquivo tarefas.mjs

Copie a função completa `criarGerenciadorTarefas()` da seção 8 para esse arquivo, sem as demonstrações que aparecem depois de sua declaração. No final, acrescente:

```javascript
export { criarGerenciadorTarefas };
```

Assim, o consumidor pode criar gerenciadores sem depender de variáveis globais.

### 9.2. Arquivo intercambio.mjs

```javascript
export const intercambio = {
  exportar(gerenciador) {
    return JSON.stringify(gerenciador.listar());
  },

  importarTitulos(gerenciador, texto) {
    const dados = JSON.parse(texto);

    if (
      !Array.isArray(dados) ||
      !dados.every(
        (item) => typeof item === "string" && item.trim()
      )
    ) {
      throw new TypeError("Informe um array de títulos válidos");
    }

    return dados.map((titulo) => gerenciador.adicionar(titulo));
  },
};
```

A importação deste exemplo recebe deliberadamente uma lista de títulos, não o formato exportado. Isso evidencia dois contratos diferentes: criar tarefas a partir de títulos e gerar uma fotografia das tarefas existentes. Uma importação completa de backup exigiria regras explícitas para identificadores, estado de conclusão, duplicidades e restauração.

A validação ocorre antes de adicionar títulos, evitando uma importação parcial por entradas inválidas nesse gerenciador em memória.

### 9.3. Arquivo main.mjs

```javascript
import { criarGerenciadorTarefas } from "./tarefas.mjs";
import { intercambio } from "./intercambio.mjs";

const tarefas = criarGerenciadorTarefas();

intercambio.importarTitulos(
  tarefas,
  '["Aprender ES Modules", "Praticar JavaScript"]'
);

tarefas.concluir(1);

console.log(intercambio.exportar(tarefas));
```

Execute com uma instalação moderna do Node.js:

```bash
node main.mjs
```

Resultado esperado:

```json
[{"id":1,"titulo":"Aprender ES Modules","concluida":true},{"id":2,"titulo":"Praticar JavaScript","concluida":false}]
```

No navegador, um arquivo de entrada pode ser carregado com um elemento `script` cujo tipo seja `module`. Sirva os arquivos por HTTP com o tipo MIME adequado, em vez de depender da abertura direta por `file://`.

```html
<script type="module" src="./main.mjs"></script>
```

Observe que os módulos e objetos literais se complementam. O arquivo `intercambio.mjs` utiliza um objeto literal para agrupar duas operações relacionadas e o sistema de módulos para definir como elas serão disponibilizadas.

## 10. Object Literal Pattern, Module Pattern ou classes?

As três abordagens podem ser úteis, mas resolvem necessidades diferentes.

### 10.1. Module Pattern com IIFE

Historicamente, também era comum empregar uma função imediatamente invocada (*Immediately Invoked Function Expression*, ou IIFE) para manter variáveis privadas:

```javascript
const contador = (() => {
  let valor = 0;

  return {
    incrementar() {
      return ++valor;
    },

    consultar() {
      return valor;
    },
  };
})();

console.log(contador.incrementar()); // 1
console.log(contador.consultar()); // 1
```

O objeto retornado representa a interface disponível, enquanto `valor` fica no escopo da função. Diferentemente da factory, essa expressão produz uma instância no momento em que é avaliada.

Para novos projetos, os ES Modules podem eliminar a necessidade dessa IIFE apenas para obter escopo local. Ainda assim, compreender esse padrão ajuda a manter aplicações JavaScript antigas.

### 10.2. Classes com campos privados

Quando o domínio pede várias instâncias e operações associadas a cada uma, uma classe também pode ser uma boa alternativa.

```javascript
class Contador {
  #valor = 0;

  incrementar() {
    return ++this.#valor;
  }

  consultar() {
    return this.#valor;
  }
}

const a = new Contador();
const b = new Contador();

console.log(a.incrementar()); // 1
console.log(a.incrementar()); // 2
console.log(b.consultar()); // 0
```

A sintaxe `#valor` cria um campo privado de classe. Tentar acessá-lo diretamente a partir de código externo à classe, por exemplo com `a.#valor`, constitui erro de sintaxe.

Classes são uma escolha de modelagem, não uma exigência para criar objetos. A factory pode representar as mesmas responsabilidades com closures e uma interface funcional.

### 10.3. Comparação

| Abordagem | Estado privado | Múltiplas instâncias | Uso típico |
| --- | --- | --- | --- |
| Objeto literal simples | Não, por si só | Um objeto por avaliação | Configurações e funções agrupadas |
| IIFE / Module Pattern | Sim, por closure | Depende de novas avaliações ou factories | Isolamento em código legado |
| Factory com closure | Sim | Uma por chamada | Componentes com estados independentes |
| Classe com campos privados | Sim | Uma por chamada com new | Modelos com estado e comportamento |
| ES Modules | Declarações não exportadas têm escopo de módulo | Depende do que é exportado | Organização de arquivos e dependências |

Os ES Modules não substituem necessariamente nenhuma das demais abordagens. Podemos exportar objetos, factories, funções ou classes.

## 11. Objetos literais são iguais a JSON?

Não. Embora compartilhem uma aparência semelhante, são coisas diferentes.

Um objeto literal JavaScript é parte da linguagem e pode conter métodos, expressões e outros valores JavaScript. JSON é um formato textual de intercâmbio de dados.

```javascript
const produto = {
  nome: "Caderno",
  preco: 25,

  descrever() {
    return this.nome;
  },
};

const texto = JSON.stringify(produto);

console.log(texto);
// {"nome":"Caderno","preco":25}

const copia = JSON.parse(texto);

console.log(typeof copia.descrever); // undefined
```

O método não foi preservado na serialização. No JSON, os nomes das propriedades precisam de aspas duplas e funções não podem ser representadas diretamente.

Não utilize `JSON.parse(JSON.stringify(objeto))` como mecanismo genérico de clonagem: certos tipos e valores são perdidos ou transformados, e referências circulares causam erro.

## 12. Usando objetos como tabelas de operações

Objetos literais também podem servir como tabelas de despacho, uma alternativa a determinadas cadeias de condições:

```javascript
const operacoes = {
  somar: (a, b) => a + b,
  subtrair: (a, b) => a - b,
  multiplicar: (a, b) => a * b,
};

function calcular(operacao, a, b) {
  if (!Object.hasOwn(operacoes, operacao)) {
    throw new RangeError("Operação desconhecida");
  }

  return operacoes[operacao](a, b);
}

console.log(calcular("somar", 10, 5)); // 15
console.log(calcular("multiplicar", 10, 5)); // 50
```

`Object.hasOwn()` verifica se a chave pertence diretamente ao objeto. Isso evita tratar métodos herdados, como `toString`, como operações cadastradas.

Para chaves arbitrárias e coleções que crescem dinamicamente, considere `Map` ou um objeto com protótipo nulo criado com `Object.create(null)`. Não copie indiscriminadamente chaves controladas por entradas externas para objetos de configuração: valide os campos esperados, especialmente em operações de mesclagem de dados.

## 13. Como testar o gerenciador de tarefas?

A factory permite criar um objeto independente para cada teste. No Node.js, podemos utilizar `node:assert/strict` sem instalar bibliotecas.

Crie `tarefas.test.mjs` ao lado dos arquivos da seção 9:

```javascript
import assert from "node:assert/strict";
import test from "node:test";
import { criarGerenciadorTarefas } from "./tarefas.mjs";

test("adiciona e conclui uma tarefa", () => {
  const tarefas = criarGerenciadorTarefas();
  const tarefa = tarefas.adicionar("Estudar");

  assert.equal(tarefas.concluir(tarefa.id), true);
  assert.equal(tarefas.listar()[0].concluida, true);
});

test("rejeita títulos inválidos", () => {
  const tarefas = criarGerenciadorTarefas();

  assert.throws(() => tarefas.adicionar("   "), TypeError);
  assert.throws(() => tarefas.adicionar(null), TypeError);
  assert.equal(tarefas.listar().length, 0);
});

test("separa o estado de cada instância", () => {
  const a = criarGerenciadorTarefas();
  const b = criarGerenciadorTarefas();

  a.adicionar("Tarefa A");

  assert.equal(a.listar().length, 1);
  assert.equal(b.listar().length, 0);
});

test("não expõe registros internos pelas cópias", () => {
  const tarefas = criarGerenciadorTarefas();
  const tarefa = tarefas.adicionar("Original");

  tarefa.titulo = "Alterado";
  tarefas.listar()[0].titulo = "Outra alteração";

  assert.equal(tarefas.listar()[0].titulo, "Original");
});

test("trata identificadores ausentes e remoção", () => {
  const tarefas = criarGerenciadorTarefas();
  const tarefa = tarefas.adicionar("Remover");

  assert.equal(tarefas.concluir(999), false);
  assert.equal(tarefas.remover(tarefa.id), true);
  assert.equal(tarefas.remover(tarefa.id), false);
  assert.equal(tarefas.listar().length, 0);
});
```

Execute:

```bash
node --test tarefas.test.mjs
```

Os cinco testes foram executados com Node.js 24.24.0 durante a revisão do artigo e passaram. Eles verificam não apenas o funcionamento dos métodos, mas também o isolamento do estado e a proteção contra alterações indiretas.

## 14. Quando utilizar o Object Literal Pattern?

Prefira objetos literais quando:

- precisar representar dados ou configurações simples;
- desejar agrupar funções relacionadas a uma mesma responsabilidade;
- não houver necessidade de uma estrutura complexa de instâncias;
- o estado puder ser público ou estiver armazenado em um escopo privado separado;
- precisar oferecer uma pequena interface para um módulo.

Considere uma factory ou classe quando diferentes consumidores precisarem de estados independentes. Utilize closures, campos privados ou escopo de módulo para esconder detalhes internos que não devem fazer parte da interface pública.

Evite depositar toda a lógica de domínio, persistência, apresentação, autenticação e integração em um único objeto. Mesmo que o JavaScript permita essa estrutura, ela pode dificultar testes e manutenção.

O objetivo não é aplicar um padrão por obrigação, mas selecionar a estrutura mais simples que satisfaça as necessidades do projeto.

## 15. Erros comuns e boas práticas

| Erro comum | Como melhorar |
| --- | --- |
| Confundir literal com JSON | Diferencie código executável e formato de dados |
| Utilizar arrow function com this dinâmico | Prefira métodos comuns quando depender do receptor |
| Acreditar que const torna propriedades imutáveis | Proteja de acordo com a necessidade real |
| Considerar nomes iniciados por _ privados | Utilize closures ou elementos privados de classe |
| Expor referências mutáveis sem necessidade | Crie cópias adequadas ou exponha operações específicas |
| Criar namespaces excessivamente profundos | Separe arquivos por responsabilidade usando módulos |
| Compartilhar estado involuntariamente | Utilize factories e instâncias independentes |
| Aceitar qualquer chave em tabelas de despacho | Valide chaves e verifique propriedades próprias |

## 16. Exercício prático

Crie uma pequena biblioteca de livros utilizando o Object Literal Pattern.

Cada livro deve possuir:

- identificador;
- título;
- autor;
- situação de leitura.

Implemente os métodos `adicionar()`, `listar()`, `marcarComoLido()` e `remover()`.

Em seguida, execute três refatorações:

1. Mantenha os dados em um escopo privado utilizando uma factory.
2. Separe a exportação de dados em um módulo ES.
3. Crie testes para validar títulos em branco, livros inexistentes e independência entre duas bibliotecas.

Como desafio, adicione uma busca por autor sem expor a coleção interna diretamente.

## 17. Perguntas frequentes

### O Object Literal Pattern ainda é utilizado?

Sim. Objetos literais continuam sendo úteis no JavaScript moderno, especialmente para representar dados, agrupar funções e definir configurações. O uso de um grande namespace global, entretanto, deixou de ser necessário em muitos projetos que utilizam módulos nativos.

### Um objeto literal é um singleton?

Não necessariamente. Uma expressão literal cria um objeto sempre que é avaliada. Uma referência compartilhada pode ser utilizada como uma instância comum dentro de um contexto, mas isso não garante unicidade universal.

### Preciso de jQuery para utilizar esse padrão?

Não. O padrão utiliza recursos nativos do JavaScript e pode ser empregado em navegadores, no Node.js e em aplicações com ou sem frameworks.

### Posso declarar propriedades privadas em um objeto literal usando #?

Não dessa forma. A sintaxe de elementos privados com `#` é própria de classes. Em um objeto retornado por uma factory, utilize o escopo léxico da função para manter dados privados.

### Devo substituir todos os objetos literais por classes?

Não. Uma configuração simples ou um agrupamento de funções não precisa de uma classe. Escolha a abordagem conforme os requisitos de estado, instanciamento e manutenção.

## Conclusão

O **Object Literal Pattern** continua sendo uma forma útil de organizar JavaScript. Ao reunir propriedades e métodos, conseguimos reduzir a dispersão de nomes, tornar as responsabilidades mais explícitas e oferecer pequenas interfaces para outras partes do sistema.

Porém, organizar código não é a mesma coisa que garantir privacidade. Propriedades de um objeto literal podem ser acessíveis externamente, e o comportamento de `this` depende da forma de chamada. Por isso, quando a aplicação cresce ou exige proteção do estado, closures, factories, classes e módulos ES tornam-se ferramentas complementares.

O conhecimento mais importante não consiste em escolher sempre uma única abordagem. Consiste em reconhecer os limites de cada técnica e construir componentes claros, testáveis e adequados ao problema.

## Referências

- [Viciados em Aprender — Object Literal Pattern (artigo original de 27/06/2019)](https://micheladrianomedeiros.com.br/blog/object-literal-pattern/). O texto original apresenta o livro *jQuery Design Patterns* como fonte.
- [MDN — Inicializador de objeto](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Object_initializer).
- [MDN — Trabalhando com objetos](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Guide/Working_with_objects).
- [MDN — this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this).
- [MDN — Function.prototype.bind()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind).
- [MDN — Arrow functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions).
- [MDN — Closures](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Guide/Closures).
- [MDN — JavaScript modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules).
- [MDN — Object.freeze()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/freeze).
- [MDN — Object.hasOwn()](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Object/hasOwn).
- [MDN — Private elements](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/Private_elements).
- [MDN — Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object).
- [Node.js — Documentação do executor de testes](https://nodejs.org/api/test.html).
- [MDN — Crypto.randomUUID()](https://developer.mozilla.org/en-US/docs/Web/API/Crypto/randomUUID).

*Revisão editorial: 19/12/2026.*
