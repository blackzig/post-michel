---
title: "Construtores em Java: this, super e objetos válidos na prática"
seo_title: "Construtores em Java: this, super e validação"
slug: "construtores-em-java-this-super-validacao"
meta_description: "Aprenda construtores em Java com this, super, sobrecarga, encapsulamento e validação. Veja exemplos práticos e evite objetos inválidos."
focus_keyphrase: "construtores em Java"
related_keywords:
  - "construtor Java"
  - "this em Java"
  - "super em Java"
  - "sobrecarga de construtores"
  - "orientação a objetos em Java"
  - "encapsulamento em Java"
  - "validação de objetos Java"
category: "Java"
tags:
  - "Java"
  - "Orientação a Objetos"
  - "Construtores"
  - "This"
  - "Super"
  - "Encapsulamento"
  - "Herança"
  - "Sobrecarga"
  - "Boas Práticas"
excerpt: "Aprenda a inicializar objetos corretamente com construtores, this, super, sobrecarga e validação, usando exemplos de Funcionario e Gerente."
featured_image_alt: "Diagrama didático de construtores em Java mostrando criação de objetos, this e super"
featured_image_title: "Construtores em Java: this, super e validação"
---

# Construtores em Java: como inicializar objetos com this e super

**Construtores em Java** são fundamentais para criar objetos com seus dados iniciais definidos. Depois de estudar classes, objetos, encapsulamento, herança e polimorfismo, o próximo passo é aprender a controlar a criação das instâncias. Afinal, um objeto pode existir na memória e, mesmo assim, representar um estado inválido.

Neste tutorial, você aprenderá como funcionam os **construtores em Java**, quando utilizar `this` e `super`, como aplicar sobrecarga e por que validar dados logo na criação dos objetos. Além disso, construiremos um pequeno exemplo de funcionários e gerentes, conectando o assunto aos fundamentos da orientação a objetos em Java.

## 1. O que são construtores em Java?

Um construtor é uma declaração especial de uma classe, chamada durante a criação de um objeto com `new`. Seu nome precisa ser exatamente igual ao nome da classe e ele não declara tipo de retorno, nem mesmo `void`. Assim, podemos inicializar atributos e rejeitar dados inadequados antes que a referência ao objeto seja disponibilizada ao código que o criou.

Considere uma classe simples:

```java
public class Produto {
    private final String nome;
    private final double preco;

    public Produto(String nome, double preco) {
        this.nome = nome;
        this.preco = preco;
    }

    public String getNome() {
        return nome;
    }

    public double getPreco() {
        return preco;
    }
}
```

Ao executar `new Produto("Caderno", 18.50)`, o Java reserva espaço para a instância, realiza a inicialização prevista pela linguagem e executa o construtor. Portanto, `nome` e `preco` recebem os valores informados. Observe, porém, que essa primeira versão ainda permite um nome vazio ou um preço negativo; mais adiante vamos corrigir isso.

### 1.1. Construtor não é um método comum

Embora receba parâmetros e contenha instruções, o construtor não é um método que devolve um objeto. A expressão `new` produz a referência para a instância criada. Além disso, não se pode invocar um construtor como se fosse `produto.Produto(...)`.

### 1.2. Quando existe construtor padrão?

Se uma classe não declarar nenhum construtor, o compilador fornece um construtor padrão sem argumentos. Entretanto, assim que você declara um construtor, essa geração automática deixa de acontecer.

```java
class Livro {
    private final String titulo;

    Livro(String titulo) {
        this.titulo = titulo;
    }
}

// Correto: new Livro("Dom Casmurro")
// Erro de compilação: new Livro()
```

Portanto, se quiser oferecer ambas as formas de criação, será necessário declarar um construtor sem argumentos explicitamente. Vale lembrar que classes com atributos obrigatórios geralmente não deveriam permitir uma inicialização incompleta.

## 2. Como usar this em Java?

A palavra-chave `this` referencia o objeto atual em um contexto de instância. Por isso, ela é especialmente útil quando parâmetros têm os mesmos nomes dos atributos.

```java
public class Cliente {
    private String nome;

    public Cliente(String nome) {
        this.nome = nome;
    }
}
```

Nesse exemplo, `this.nome` representa o atributo do objeto, enquanto `nome` sozinho representa o parâmetro. Sem essa distinção, a atribuição `nome = nome` alteraria apenas o parâmetro local, deixando o atributo inalterado.

### 2.1. Encadeamento de construtores com this(...)

Além de referenciar atributos, `this(...)` permite chamar outro construtor da **mesma classe**. Dessa forma, evitamos duplicar regras de inicialização.

```java
public class Conta {
    private final String titular;
    private final int agencia;

    public Conta(String titular) {
        this(titular, 1);
    }

    public Conta(String titular, int agencia) {
        if (titular == null || titular.isBlank()) {
            throw new IllegalArgumentException("Titular obrigatório");
        }
        if (agencia <= 0) {
            throw new IllegalArgumentException("Agência inválida");
        }
        this.titular = titular;
        this.agencia = agencia;
    }
}
```

No primeiro construtor, `this(titular, 1)` encaminha a inicialização ao segundo. Entretanto, a chamada explícita a `this(...)` precisa obedecer às regras de posicionamento da versão de Java utilizada; escrever essa chamada como primeira instrução é a forma tradicional e compatível com versões amplamente utilizadas.

## 3. Sobrecarga de construtores em Java

A sobrecarga ocorre quando uma classe oferece construtores com listas de parâmetros diferentes. Assim, o código cliente pode escolher a forma de criação adequada sem precisar de nomes alternativos.

```java
public class Endereco {
    private final String cidade;
    private final String estado;

    public Endereco(String cidade) {
        this(cidade, "SP");
    }

    public Endereco(String cidade, String estado) {
        this.cidade = cidade;
        this.estado = estado;
    }
}
```

Por exemplo, `new Endereco("Rio Claro")` utiliza o estado padrão do exemplo, enquanto `new Endereco("Curitiba", "PR")` informa ambos os valores. Contudo, uma sobrecarga não deve criar ambiguidades nem esconder escolhas importantes para o domínio.

## 4. Herança e super nos construtores em Java

Na herança, a subclasse precisa inicializar sua parte do objeto e respeitar a inicialização da superclasse. Para isso, `super(...)` chama um construtor da classe pai. Além disso, quando a superclasse não possui construtor acessível sem argumentos, a subclasse precisa encaminhar explicitamente os parâmetros necessários.

Vamos retomar o exemplo de `Funcionario` e `Gerente` da lição anterior.

**Funcionario.java**

```java
public class Funcionario {
    private final String nome;
    private final double salario;

    public Funcionario(String nome, double salario) {
        if (nome == null || nome.isBlank()) {
            throw new IllegalArgumentException("Nome obrigatório");
        }
        if (!Double.isFinite(salario) || salario < 0) {
            throw new IllegalArgumentException("Salário inválido");
        }
        this.nome = nome;
        this.salario = salario;
    }

    public String getNome() {
        return nome;
    }

    public double getSalario() {
        return salario;
    }

    public String exibirDados() {
        return nome + " recebe R$ " + salario;
    }
}
```

**Gerente.java**

```java
public class Gerente extends Funcionario {
    private final String departamento;

    public Gerente(String nome, double salario, String departamento) {
        super(nome, salario);
        if (departamento == null || departamento.isBlank()) {
            throw new IllegalArgumentException("Departamento obrigatório");
        }
        this.departamento = departamento;
    }

    @Override
    public String exibirDados() {
        return super.exibirDados() + " | Departamento: " + departamento;
    }
}
```

**Principal.java**

```java
public class Principal {
    public static void main(String[] args) {
        Funcionario ana = new Funcionario("Ana", 3000);
        Funcionario carlos = new Gerente("Carlos", 8000, "TI");

        System.out.println(ana.exibirDados());
        System.out.println(carlos.exibirDados());
    }
}
```

Nesse código, `super(nome, salario)` inicializa os atributos definidos por `Funcionario`. Em seguida, o construtor de `Gerente` valida e inicializa o departamento. Observe também que `super.exibirDados()` invoca a implementação da superclasse, enquanto `carlos.exibirDados()` executa a versão sobrescrita em `Gerente` por despacho dinâmico: esse é o polimorfismo em ação.

### 4.1. this(...) e super(...): qual a diferença?

| Expressão | Destino | Uso típico |
| --- | --- | --- |
| `this.campo` | Atributo do objeto atual | Distinguir campo de parâmetro |
| `this(...)` | Outro construtor da mesma classe | Reutilizar inicialização |
| `super(...)` | Construtor da superclasse | Inicializar a parte herdada |
| `super.metodo()` | Implementação de método na superclasse | Reaproveitar comportamento |

Em particular, um mesmo construtor não pode delegar explicitamente a `this(...)` e a `super(...)` ao mesmo tempo como duas chamadas de construtor. A cadeia iniciada por `this(...)` acabará alcançando a inicialização da superclasse.

## 5. Validação e encapsulamento ao criar objetos

Uma vantagem dos construtores em Java é poder estabelecer invariantes: condições que devem permanecer verdadeiras para um objeto válido. Por exemplo, uma conta bancária não deveria começar com titular vazio. Da mesma forma, um produto comercial não deveria aceitar preço negativo se a regra do sistema proibir isso.

Entretanto, validação no construtor não resolve tudo. Se você oferecer setters públicos que alteram os mesmos atributos, também precisará preservar as regras nesses métodos. Por isso, sempre que possível, restrinja modificações desnecessárias e exponha operações que expressem intenções de negócio.

O modificador `final` nos campos dos exemplos impede uma segunda atribuição a esses campos após a inicialização. No entanto, ele **não torna automaticamente imutável** qualquer objeto referenciado pelo campo. Além disso, para cálculos monetários reais, normalmente é melhor utilizar `BigDecimal` ou uma representação de centavos inteiros do que `double`, evitando surpresas de precisão decimal.

## 6. Erros comuns ao trabalhar com construtores em Java

**Confundir construtor com método:** `public void Produto(...)` declara um método, não um construtor, justamente porque possui `void`.

**Imaginar que o construtor vazio sempre existe:** quando você declara um construtor próprio, o compilador não fornece outro automaticamente.

**Esquecer a inicialização da superclasse:** se a classe pai exige argumentos, a subclasse precisa chamá-la corretamente.

**Criar sobrecargas inconsistentes:** oferecer diversas formas de criação não justifica permitir combinações inválidas de dados.

**Expor todos os campos publicamente:** apesar de facilitar exemplos rápidos, isso permite mudanças sem controle e pode violar regras do domínio.

## 7. Exercício prático: biblioteca com objetos válidos

Para consolidar os conceitos de orientação a objetos em Java, crie uma classe `Livro` com `titulo`, `autor` e `numeroPaginas`. Em seguida, implemente um construtor que rejeite títulos e autores em branco, assim como números de páginas menores ou iguais a zero.

Depois, crie uma classe `LivroDigital` que herde de `Livro`, inclua `tamanhoMB` e utilize `super(...)` para inicializar os dados comuns. Além disso, sobrescreva um método `descrever()` para apresentar as informações digitais. Por fim, escreva um `main` que demonstre um livro comum, um digital e uma tentativa inválida tratada com `try/catch`.

**Desafio adicional:** adicione um segundo construtor a `LivroDigital` que atribua um tamanho padrão por meio de `this(...)`. Portanto, você deverá praticar os dois tipos de delegação sem duplicar a validação.

### Checklist de verificação

- O projeto compila com cada classe pública em seu próprio arquivo?
- Os construtores rejeitam dados inválidos?
- A subclasse utiliza `super(...)`?
- A sobrecarga reutiliza a inicialização via `this(...)`?
- O método sobrescrito produz uma descrição diferente?
- O programa trata uma exceção de teste sem esconder o erro?

## 8. Próximos passos na orientação a objetos em Java

Agora que você conhece os construtores em Java, o próximo assunto natural é entender **classes abstratas e interfaces**. Esses recursos permitem definir contratos e especializações sem depender de uma única implementação concreta. Além disso, serão essenciais para estudar princípios SOLID, testes unitários e arquitetura de aplicações.

## Conclusão

Em resumo, **construtores em Java** não servem apenas para preencher atributos. Eles também ajudam a estabelecer regras claras para a existência de um objeto, colaborando com o encapsulamento e com a manutenção do sistema. Com `this(...)`, você reutiliza inicializações na mesma classe; com `super(...)`, coordena a criação de objetos em hierarquias de herança. Portanto, pratique os exemplos, experimente dados inválidos e observe como pequenas decisões de modelagem tornam o código mais confiável.

### Referências

- [Oracle Java Tutorials — Providing Constructors for Your Classes](https://docs.oracle.com/javase/tutorial/java/javaOO/constructors.html).
- [Java Language Specification — Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html).
- [Java Language Specification — Class Instance Creation](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html).
