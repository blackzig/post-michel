---
title: "Como criar uma API RESTful com Java e Spring Boot: guia prático"
seo_title: "API RESTful com Spring Boot: CRUD, validação e testes"
slug: "api-restful-java-spring-boot-crud-validacao-testes"
meta_description: "Aprenda a criar uma API RESTful com Java e Spring Boot: endpoints CRUD, DTOs, Bean Validation, erros HTTP, testes e boas práticas."
focus_keyphrase: "API RESTful com Spring Boot"
related_keywords:
  - "criar API REST com Java"
  - "Spring Boot REST Controller"
  - "CRUD Spring Boot"
  - "HTTP status codes"
  - "Bean Validation Spring Boot"
  - "ResponseEntity Java"
  - "testes de API Spring Boot"
category: "Rest"
tags:
  - "REST"
  - "API RESTful"
  - "Java"
  - "Spring Boot"
  - "HTTP"
  - "CRUD"
  - "Bean Validation"
  - "DTO"
  - "Testes de API"
  - "Backend"
excerpt: "Construa uma API de produtos com Java e Spring Boot, entendendo cada camada, rotas HTTP, respostas, validação, erros e testes automatizados."
featured_image_alt: "Diagrama ilustrando cliente HTTP, API RESTful em Java Spring Boot e armazenamento de produtos"
featured_image_title: "API RESTful com Java e Spring Boot"
---

# Como criar uma API RESTful com Java e Spring Boot: guia prático

No artigo anterior, [REST, APIs e Web Services: entenda REST vs RESTful e como uma API funciona](https://micheladrianomedeiros.com.br/blog/rest-apis-e-web-services-entenda-rest-vs-restful-e-como-uma-api-restful-funciona-na-pratica/), aprendemos a diferença entre API, serviço web, REST e RESTful. Agora, chegou o momento de transformar esses conceitos em uma aplicação executável. Nesta segunda etapa, vamos desenvolver uma **API RESTful com Spring Boot** para cadastrar, consultar, atualizar e excluir produtos.

A escolha de produtos é proposital: qualquer pessoa compreende o problema sem precisar aprender regras de um negócio complexo. Assim, podemos concentrar nossa atenção na arquitetura HTTP, nos contratos de entrada e saída, nas validações e nos testes. O projeto utiliza um repositório em memória, de forma que não precisamos instalar um banco de dados para entender o comportamento básico. Ao final, discutiremos como evoluir para persistência real, segurança e produção.

O objetivo não é apenas fazer um endpoint responder JSON. Uma API profissional precisa comunicar erros corretamente, impedir dados inválidos, preservar suas responsabilidades e oferecer um contrato previsível para quem a consome.

## O que você aprenderá

Ao concluir a prática, você poderá explicar como uma requisição percorre as camadas de uma aplicação Java, definir rotas e métodos HTTP adequados, criar DTOs, utilizar `ResponseEntity`, validar o corpo das requisições, diferenciar erros de cliente e servidor e testar endpoints. Também aprenderá a reconhecer limitações de exemplos simplificados, como a ausência de autenticação e de um banco persistente.

Este guia pressupõe conhecimento básico de Java, classes, interfaces, Maven e execução de comandos no terminal. Se algum conceito ainda for novo, acompanhe os exemplos e reproduza cada alteração antes de avançar.

## 1. Relembrando o fluxo de uma API RESTful

Imagine um aplicativo que precisa consultar o produto 15. O cliente envia `GET /api/produtos/15`. O servidor recebe a requisição, encontra a rota correspondente, consulta o serviço de negócio e devolve uma representação do produto, geralmente JSON. Se o produto não existir, a resposta deve sinalizar isso por meio de um status HTTP apropriado.

```text
Cliente (navegador, aplicativo ou curl)
             |
             | GET /api/produtos/15
             v
       ProdutoController
             |
             v
        ProdutoService
             |
             v
     ProdutoRepository (memória)
             |
             v
      ProdutoResponse + 200 OK
```

Essa separação não é uma exigência específica do REST, mas ajuda a manter o código. O controlador cuida da entrada HTTP, o serviço concentra decisões da aplicação e o repositório trata o acesso aos dados. Em projetos pequenos, camadas adicionais podem ser desnecessárias. Em sistemas reais, porém, evitar lógica de negócio no controlador costuma facilitar os testes e a manutenção.

## 2. Preparando o ambiente

Você precisará de um JDK compatível com a versão do Spring Boot escolhida, Maven ou Maven Wrapper, um editor e um terminal. Para este roteiro, use Java 21 e uma versão estável do Spring Boot compatível com ele, selecionada no [Spring Initializr](https://start.spring.io/). As versões e dependências disponíveis evoluem; prefira consultar o gerador oficial em vez de copiar números desatualizados de tutoriais.

Abra o Spring Initializr e configure um projeto Maven, linguagem Java, grupo `br.com.exemplo`, artefato `catalogo-api`, empacotamento JAR e Java 21. Adicione `Spring Web` e `Validation` (Bean Validation). Gere o projeto, extraia o arquivo e abra a pasta no editor. Não precisamos de JPA nem de driver de banco nesta primeira versão.

A estrutura que construiremos será aproximadamente esta:

```text
src/main/java/br/com/exemplo/catalogo/
  CatalogoApiApplication.java
  produto/
    Produto.java
    ProdutoRequest.java
    ProdutoResponse.java
    ProdutoRepository.java
    ProdutoService.java
    ProdutoController.java
    ProdutoNaoEncontradoException.java
  erro/
    ApiExceptionHandler.java
```

Os pacotes podem variar, mas devem ficar abaixo do pacote da classe anotada com `@SpringBootApplication` para que o mecanismo de varredura padrão encontre os componentes. Essa organização é suficiente para o exercício e não pretende impor um modelo universal de arquitetura.

## 3. Entenda o contrato HTTP antes de programar

Antes de escrever uma classe, defina quais operações o cliente poderá realizar. Isso evita criar caminhos arbitrários ou escolher métodos HTTP depois que a implementação estiver pronta.

| Operação | Método e rota | Resultado esperado |
|---|---|---|
| Listar produtos | `GET /api/produtos` | `200 OK` com uma lista |
| Consultar produto | `GET /api/produtos/{id}` | `200 OK` ou `404 Not Found` |
| Cadastrar produto | `POST /api/produtos` | `201 Created` e `Location` |
| Substituir produto | `PUT /api/produtos/{id}` | `200 OK` ou `404 Not Found` |
| Excluir produto | `DELETE /api/produtos/{id}` | `204 No Content` ou `404 Not Found` |

Usaremos `PUT` como substituição dos campos editáveis, exigindo todos os dados definidos no DTO de entrada. Para atualização parcial, um futuro endpoint `PATCH` exigiria regras próprias, inclusive como diferenciar um campo ausente de um campo intencionalmente enviado com valor nulo.

O nome plural `produtos` representa uma coleção; o identificador na URL representa um item. O método HTTP expressa a intenção. Dessa forma, evitamos caminhos como `/criarProduto` ou `/apagarProduto`, que misturam operações com nomes de recursos.

## 4. Criando a classe principal

O Spring Initializr já produz uma classe semelhante à seguinte:

```java
package br.com.exemplo.catalogo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class CatalogoApiApplication {
    public static void main(String[] args) {
        SpringApplication.run(CatalogoApiApplication.class, args);
    }
}
```

`@SpringBootApplication` reúne configurações importantes, incluindo detecção de componentes e configuração automática. Ao iniciar, o Spring Boot prepara o servidor HTTP embutido e registra as rotas definidas pelos controladores. Na configuração padrão, a aplicação pode ser acessada em `http://localhost:8080`.

Ainda não existe nenhuma rota de produtos. Vamos construí-las por etapas, começando com a estrutura interna dos dados.

## 5. Modelando o produto sem complicações

Nosso produto terá identificador, nome e preço. Usaremos `BigDecimal` para valores monetários, evitando a representação binária aproximada de números decimais usada por `double`.

```java
package br.com.exemplo.catalogo.produto;

import java.math.BigDecimal;

public record Produto(Long id, String nome, BigDecimal preco) {}
```

`record` é um recurso do Java adequado para transportar dados imutáveis por referência de objeto. Isso significa que não teremos setters para alterar diretamente os componentes do registro. Quando uma operação substituir um produto, criaremos outro `Produto` com o mesmo identificador e os novos valores.

É importante observar que `record` não torna automaticamente imutáveis os objetos referenciados pelos seus componentes. Neste exemplo, `String` e `BigDecimal` são apropriados porque possuem comportamento imutável.

## 6. Separando entrada e saída com DTOs

Uma boa prática é não obrigar o cliente a enviar o identificador ao cadastrar um produto. O servidor é responsável por gerá-lo. Por esse motivo, criaremos um DTO para entrada e outro para saída.

```java
package br.com.exemplo.catalogo.produto;

import jakarta.validation.constraints.DecimalMin;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import java.math.BigDecimal;

public record ProdutoRequest(
    @NotBlank String nome,
    @NotNull @DecimalMin("0.01") BigDecimal preco
) {}
```

As anotações indicam que o nome não pode ser vazio ou composto apenas por espaços e que o preço deve existir e ser pelo menos 0,01. O uso de `jakarta.validation` corresponde às APIs modernas de validação utilizadas pelo ecossistema Spring. Para que a validação seja executada ao receber o JSON, também precisaremos de `@Valid` no controlador.

O DTO de saída será:

```java
package br.com.exemplo.catalogo.produto;

import java.math.BigDecimal;

public record ProdutoResponse(Long id, String nome, BigDecimal preco) {
    public static ProdutoResponse from(Produto produto) {
        return new ProdutoResponse(
            produto.id(), produto.nome(), produto.preco()
        );
    }
}
```

Por que não usar diretamente o modelo interno em todas as respostas? Porque os dados de armazenamento e o contrato público podem evoluir de maneiras diferentes. Em um sistema maior, informações internas, como custo de aquisição ou auditoria, não precisam aparecer na API. A separação por DTOs ajuda a evitar exposição acidental e permite adaptar os formatos sem reorganizar toda a aplicação.

## 7. Criando o repositório em memória

Agora precisamos guardar os produtos enquanto o servidor estiver em execução. Para esse laboratório, uma estrutura `ConcurrentHashMap` e um contador atômico são suficientes. Eles permitem acessos concorrentes básicos sem introduzir um banco de dados.

```java
package br.com.exemplo.catalogo.produto;

import org.springframework.stereotype.Repository;
import java.util.List;
import java.util.Optional;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentMap;
import java.util.concurrent.atomic.AtomicLong;

@Repository
public class ProdutoRepository {
    private final ConcurrentMap<Long, Produto> dados =
        new ConcurrentHashMap<>();
    private final AtomicLong sequencia = new AtomicLong();

    public List<Produto> listar() {
        return dados.values().stream()
            .sorted((a, b) -> Long.compare(a.id(), b.id()))
            .toList();
    }

    public Optional<Produto> buscar(Long id) {
        return Optional.ofNullable(dados.get(id));
    }

    public Produto criar(ProdutoRequest entrada) {
        Long id = sequencia.incrementAndGet();
        Produto produto = new Produto(id, entrada.nome(), entrada.preco());
        dados.put(id, produto);
        return produto;
    }

    public Optional<Produto> substituir(Long id, ProdutoRequest entrada) {
        Produto novo = new Produto(id, entrada.nome(), entrada.preco());
        return Optional.ofNullable(dados.computeIfPresent(
            id, (chave, anterior) -> novo
        ));
    }

    public boolean excluir(Long id) {
        return dados.remove(id) != null;
    }
}
```

O método `computeIfPresent` impede que `PUT` crie silenciosamente um produto quando o identificador não existe. Essa é uma decisão do nosso contrato: algumas APIs permitem criação por `PUT`, mas não adotaremos esse comportamento aqui.

O mapa concorrente protege operações individuais, mas não substitui transações de banco de dados. Além disso, todo conteúdo desaparece quando a aplicação é reiniciada. Essa limitação é deliberada e deverá ser removida antes de qualquer uso real.

## 8. Implementando o serviço de aplicação

A camada de serviço reúne as operações e a decisão sobre o que acontece quando um produto não existe. Primeiro, crie uma exceção específica:

```java
package br.com.exemplo.catalogo.produto;

public class ProdutoNaoEncontradoException extends RuntimeException {
    public ProdutoNaoEncontradoException(Long id) {
        super("Produto não encontrado: " + id);
    }
}
```

Depois, crie o serviço:

```java
package br.com.exemplo.catalogo.produto;

import org.springframework.stereotype.Service;
import java.util.List;

@Service
public class ProdutoService {
    private final ProdutoRepository repository;

    public ProdutoService(ProdutoRepository repository) {
        this.repository = repository;
    }

    public List<ProdutoResponse> listar() {
        return repository.listar().stream()
            .map(ProdutoResponse::from)
            .toList();
    }

    public ProdutoResponse buscar(Long id) {
        return ProdutoResponse.from(repository.buscar(id)
            .orElseThrow(() -> new ProdutoNaoEncontradoException(id)));
    }

    public ProdutoResponse criar(ProdutoRequest request) {
        return ProdutoResponse.from(repository.criar(request));
    }

    public ProdutoResponse substituir(Long id, ProdutoRequest request) {
        return ProdutoResponse.from(repository.substituir(id, request)
            .orElseThrow(() -> new ProdutoNaoEncontradoException(id)));
    }

    public void excluir(Long id) {
        if (!repository.excluir(id)) {
            throw new ProdutoNaoEncontradoException(id);
        }
    }
}
```

A injeção por construtor torna explícita a dependência do serviço e facilita substituí-la por uma implementação de teste. Observe que o serviço não devolve `ResponseEntity` nem escolhe códigos HTTP: essas decisões ficam na borda web. Essa divisão não é obrigatória, mas evita espalhar detalhes do transporte por toda a aplicação.

## 9. Criando o controlador REST

O controlador será a porta de entrada para clientes HTTP. Ele mapeia caminhos, recebe JSON convertido em objetos Java e encaminha operações ao serviço.

```java
package br.com.exemplo.catalogo.produto;

import jakarta.validation.Valid;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.servlet.support.ServletUriComponentsBuilder;
import java.net.URI;
import java.util.List;

@RestController
@RequestMapping("/api/produtos")
public class ProdutoController {
    private final ProdutoService service;

    public ProdutoController(ProdutoService service) {
        this.service = service;
    }

    @GetMapping
    public List<ProdutoResponse> listar() {
        return service.listar();
    }

    @GetMapping("/{id}")
    public ProdutoResponse buscar(@PathVariable Long id) {
        return service.buscar(id);
    }

    @PostMapping
    public ResponseEntity<ProdutoResponse> criar(
        @Valid @RequestBody ProdutoRequest request
    ) {
        ProdutoResponse criado = service.criar(request);
        URI location = ServletUriComponentsBuilder
            .fromCurrentRequest().path("/{id}")
            .buildAndExpand(criado.id()).toUri();
        return ResponseEntity.created(location).body(criado);
    }

    @PutMapping("/{id}")
    public ProdutoResponse substituir(
        @PathVariable Long id,
        @Valid @RequestBody ProdutoRequest request
    ) {
        return service.substituir(id, request);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> excluir(@PathVariable Long id) {
        service.excluir(id);
        return ResponseEntity.noContent().build();
    }
}
```

`@RestController` indica que os resultados devem ser tratados como corpos de resposta, em vez de nomes de páginas HTML. `@RequestMapping` define o prefixo comum. As anotações `@GetMapping`, `@PostMapping`, `@PutMapping` e `@DeleteMapping` conectam métodos Java às operações HTTP.

`@RequestBody` instrui o Spring a desserializar o JSON enviado pelo cliente, enquanto `@PathVariable` extrai o identificador do caminho. O `@Valid` dispara a validação definida no DTO. Se o conteúdo for inválido, a requisição deverá ser rejeitada antes de chegar ao serviço.

Na criação, `ResponseEntity.created(location)` produz `201 Created` e um cabeçalho `Location` apontando para o recurso recém-criado. Em ambientes com proxy reverso, a construção de URLs absolutas requer configuração correta de cabeçalhos encaminhados e uma origem confiável. O exemplo local não cobre esse cenário de implantação.

## 10. Tratando erros de maneira consistente

Sem tratamento, uma exceção personalizada pode produzir uma resposta genérica e confusa. Para o cliente, é importante distinguir pelo menos recurso inexistente e dados inválidos. Vamos usar `ProblemDetail`, estrutura oferecida pelo Spring para representar problemas HTTP.

```java
package br.com.exemplo.catalogo.erro;

import br.com.exemplo.catalogo.produto.ProdutoNaoEncontradoException;
import org.springframework.http.HttpStatus;
import org.springframework.http.ProblemDetail;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@RestControllerAdvice
public class ApiExceptionHandler {
    @ExceptionHandler(ProdutoNaoEncontradoException.class)
    public ProblemDetail naoEncontrado(ProdutoNaoEncontradoException ex) {
        ProblemDetail detalhe = ProblemDetail.forStatus(HttpStatus.NOT_FOUND);
        detalhe.setTitle("Produto não encontrado");
        detalhe.setDetail(ex.getMessage());
        return detalhe;
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail entradaInvalida(MethodArgumentNotValidException ex) {
        ProblemDetail detalhe = ProblemDetail.forStatus(HttpStatus.BAD_REQUEST);
        detalhe.setTitle("Dados inválidos");
        detalhe.setDetail("Verifique os campos informados.");
        detalhe.setProperty("campos", ex.getBindingResult()
            .getFieldErrors().stream()
            .map(erro -> erro.getField() + ": " + erro.getDefaultMessage())
            .toList());
        return detalhe;
    }
}
```

Quando o produto não existe, a resposta terá status `404`. Se nome ou preço forem inválidos, será `400`. Dependendo da versão e configuração do Spring, os detalhes de serialização e o tipo de mídia podem variar. O importante é manter uma estrutura estável e não revelar stack traces, SQL ou credenciais em respostas públicas.

Erros imprevistos devem aparecer nos logs com correlação e contexto suficientes para diagnóstico, mas não precisam expor detalhes internos ao consumidor. O tratamento acima cobre apenas dois casos; produção também requer uma política para falhas inesperadas, limites de entrada e observabilidade.

## 11. Executando o projeto

Na pasta do projeto, utilize o Maven Wrapper gerado pelo Spring Initializr. No Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

No Linux ou macOS:

```bash
./mvnw spring-boot:run
```

Se as dependências estiverem corretas, o servidor iniciará e ficará aguardando requisições na porta padrão. O terminal permanecerá ocupado enquanto a aplicação estiver em execução. Abra outro terminal para testar os endpoints. Não é preciso instalar Tomcat separadamente para este exercício, porque o starter web configura um servidor embutido.

## 12. Testando o CRUD com curl

Primeiro, consulte a coleção vazia:

```bash
curl -i http://localhost:8080/api/produtos
```

A resposta deve apresentar `200 OK` e um array JSON vazio, `[]`. Uma coleção sem elementos não deve ser confundida com um recurso inexistente; o endpoint continua disponível.

Cadastre um produto:

```bash
curl -i -X POST http://localhost:8080/api/produtos \
  -H "Content-Type: application/json" \
  -d '{"nome":"Teclado mecânico","preco":249.90}'
```

O servidor deverá retornar `201 Created`, um cabeçalho `Location` terminando em `/api/produtos/1` e uma representação semelhante a esta:

```json
{"id":1,"nome":"Teclado mecânico","preco":249.90}
```

O identificador `1` pressupõe que esse seja o primeiro cadastro após iniciar a aplicação. Caso tenha cadastrado outros produtos, use o identificador efetivamente devolvido. Os comandos com barras invertidas são apropriados para shells como Bash; no PowerShell, você pode colocá-los em uma única linha ou usar a continuação de linha própria do ambiente.

Consulte o produto:

```bash
curl -i http://localhost:8080/api/produtos/1
```

Atualize todos os campos editáveis:

```bash
curl -i -X PUT http://localhost:8080/api/produtos/1 \
  -H "Content-Type: application/json" \
  -d '{"nome":"Teclado compacto","preco":199.90}'
```

Por fim, exclua o recurso:

```bash
curl -i -X DELETE http://localhost:8080/api/produtos/1
```

Você deve receber `204 No Content`, sem JSON no corpo. Se repetir a exclusão, a API retornará `404`, pois o recurso já não existe. Isso não significa que `DELETE` deixou de ser idempotente: a propriedade de idempotência está relacionada ao efeito desejado no estado do servidor, e não à necessidade de respostas HTTP idênticas.

## 13. Experimentos com dados inválidos

Agora tente cadastrar um produto sem nome:

```bash
curl -i -X POST http://localhost:8080/api/produtos \
  -H "Content-Type: application/json" \
  -d '{"nome":" ","preco":20.00}'
```

A aplicação deve rejeitar a entrada com `400 Bad Request`. Tente também preço zero, preço negativo ou ausência de preço. O objetivo é descobrir onde a validação ocorre e confirmar que nenhum produto inválido é cadastrado.

Há outra categoria de erros: JSON malformado, como uma chave aberta sem fechamento. Nesse caso, o conversor HTTP pode rejeitar a entrada antes mesmo de executar as validações de campo. O tratamento de exceções que escrevemos é específico para validação de argumentos; a resposta de JSON malformado pode seguir o tratamento padrão do framework.

É importante não confundir validação sintática com regras de negócio. Verificar se o preço é maior que zero protege um requisito simples de entrada. Porém, regras como impedir preços abaixo do custo, verificar permissão para alterar um produto ou controlar estoque devem ficar em componentes de negócio apropriados, não apenas em anotações do DTO.

## 14. HTTP: por que o código de status faz diferença?

Um consumidor de API não deveria ter de interpretar uma frase dentro de JSON para saber se uma operação funcionou. O HTTP já oferece um vocabulário padronizado de resultados.

| Status | Significado no projeto |
|---|---|
| `200 OK` | Leitura ou substituição concluída |
| `201 Created` | Produto criado |
| `204 No Content` | Exclusão concluída sem corpo |
| `400 Bad Request` | Entrada inválida |
| `404 Not Found` | Produto inexistente |
| `405 Method Not Allowed` | Método HTTP não aceito na rota |
| `415 Unsupported Media Type` | Tipo de corpo não suportado |
| `500 Internal Server Error` | Falha inesperada do servidor |

`401 Unauthorized` e `403 Forbidden` serão relevantes quando adicionarmos autenticação e autorização. Embora o nome `Unauthorized` possa confundir, `401` normalmente indica ausência ou falha de autenticação válida; `403` indica que a identidade pode ser conhecida, mas não possui autorização para aquela operação.

Retornar sempre `200` com um campo `sucesso:false` dificulta integrações, métricas, cache, monitoramento e ferramentas genéricas. Por outro lado, escolher códigos sem observar o significado formal também produz contratos confusos. Consulte a semântica HTTP sempre que encontrar uma situação duvidosa.

## 15. Entendendo idempotência e segurança dos métodos

Os métodos HTTP não são intercambiáveis. `GET` é definido como método seguro: o cliente o utiliza para leitura, sem solicitar alteração do estado de negócio. Isso não impede que o servidor registre logs ou métricas, mas efeitos colaterais de negócio inesperados não devem ocorrer.

`PUT` é idempotente por definição: repetir a mesma substituição deve produzir o mesmo efeito pretendido. `DELETE` também é idempotente, mesmo que a primeira chamada retorne `204` e a segunda retorne `404`. `POST`, em geral, não é idempotente: repetir um cadastro pode criar dois produtos.

Essa distinção é particularmente importante em redes instáveis. Imagine que o servidor criou um pedido, mas a conexão caiu antes que o cliente recebesse a resposta. Repetir um `POST` sem proteção pode duplicar o pedido. Para operações sensíveis, um mecanismo de chave de idempotência pode evitar duplicidades; entretanto, exige armazenamento e regras de expiração e concorrência.

Nosso cadastro de produtos não implementa esse mecanismo. Isso é aceitável no laboratório, mas deve ser avaliado antes de trabalhar com pagamentos, reservas ou movimentações financeiras.

## 16. O que significa stateless na prática?

REST exige que cada requisição tenha as informações necessárias para ser processada sem depender de uma sessão de conversação mantida pelo servidor. O conceito não significa que o servidor não possa guardar produtos em banco de dados. Ele significa que o processamento de uma requisição não deve depender de um histórico de interações que o servidor precise lembrar para interpretar a próxima.

Nossa API contém estado de aplicação: os produtos estão armazenados no mapa. Isso não contradiz automaticamente a restrição stateless, porque os produtos são recursos do domínio e não um estado conversacional exclusivo de cada cliente.

Quando acrescentarmos autenticação, poderemos usar tokens enviados a cada requisição. Um token não é obrigatório para ser RESTful, e sua presença não elimina a necessidade de segurança. Em especial, JWT não é criptografia por padrão; um JWT assinado oferece verificação de integridade e autenticidade, mas seu conteúdo pode ser lido por quem o possui se não houver criptografia adicional.

## 17. Criando testes automatizados para o controlador

Testar manualmente com curl é útil para aprender, mas não substitui verificações repetíveis. Adicione a dependência `Spring Boot Starter Test` ao projeto, se ela não foi incluída no gerador. Para exercitar o contrato HTTP em isolamento, você pode usar `MockMvc` com um teste de contexto web.

Um teste integrado, mais simples de compreender, pode partir da aplicação completa:

```java
package br.com.exemplo.catalogo;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@SpringBootTest
@AutoConfigureMockMvc
class ProdutoApiTest {
    @Autowired MockMvc mvc;

    @Test
    void deveRejeitarProdutoSemNome() throws Exception {
        mvc.perform(post("/api/produtos")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"nome\":\" \" ,\"preco\":10.00}"))
            .andExpect(status().isBadRequest());
    }

    @Test
    void deveRetornar404ParaProdutoInexistente() throws Exception {
        mvc.perform(get("/api/produtos/999999"))
            .andExpect(status().isNotFound());
    }
}
```

**Atenção à compatibilidade:** os imports de teste e as formas de configurar `MockMvc` podem variar entre versões principais do Spring Boot. No Spring Boot 4, por exemplo, a infraestrutura de teste web foi reorganizada; adapte os imports à documentação da versão selecionada. O exemplo acima segue a organização amplamente utilizada no Spring Boot 3.

Em projetos maiores, complemente esses testes com testes de serviço, testes de integração com banco e casos de concorrência. A API deve ser testada tanto pelo resultado positivo quanto pelos comportamentos incorretos que precisa impedir.

## 18. Testando criação e exclusão com mais cuidado

Um teste de cadastro deve conferir mais do que a resposta `201`. Ele pode verificar a existência do cabeçalho `Location`, o corpo retornado e a possibilidade de consultar o novo recurso. Isso revela falhas que um teste superficial não identifica.

É necessário, porém, cuidar da independência entre testes. Nosso repositório em memória mantém dados durante a execução do contexto de testes. Portanto, assumir que o próximo identificador será sempre `1` é frágil: a ordem de execução pode mudar. Uma estratégia é extrair o identificador da resposta e reutilizá-lo; outra é limpar o estado de testes ou usar instâncias isoladas.

Se o sistema passar a usar banco de dados, testes transacionais e containers de banco podem ajudar a aproximar o ambiente de teste do real. A escolha depende do custo e da confiança necessária. Nem todo método precisa abrir um banco, mas as regras críticas de persistência merecem verificação sob condições realistas.

## 19. Como evoluir do mapa para um banco de dados

O exemplo perde todos os dados após reiniciar porque o `ConcurrentHashMap` vive apenas na memória do processo. Em uma aplicação real, a persistência costuma ficar em PostgreSQL, MySQL ou outro armazenamento adequado. Com Spring Data JPA, por exemplo, podemos mapear uma entidade, criar um repositório e concentrar consultas.

Isso não significa substituir automaticamente `Produto` por uma entidade JPA com o mesmo formato. A camada de persistência possui preocupações próprias: transações, constraints, índices, concorrência, migrações e carregamento de relacionamentos. Em sistemas mais complexos, separar entidades de banco, modelos de domínio e DTOs públicos pode evitar acoplamento indesejado.

Ao introduzir banco, planeje também o que ocorre quando dois clientes atualizam o mesmo produto. A última gravação vence? Existe controle de versão otimista? Como impedir perda silenciosa de alterações? Esse tipo de decisão não aparece em exemplos que fazem apenas `save()` e `findById()`, mas influencia a confiabilidade de aplicações usadas por várias pessoas.

## 20. Paginação, filtros e ordenação

Nosso `GET /api/produtos` devolve todos os registros. Isso é suficiente para poucos itens, mas perigoso quando a coleção cresce para milhões. Uma API comercial precisa limitar volume, tempo e memória usados em consultas.

Uma evolução seria aceitar `GET /api/produtos?page=0&size=20&sort=nome`. O contrato teria de informar se a paginação começa em zero ou um, qual é o tamanho máximo permitido e como tratar parâmetros inválidos.

Filtros, como `GET /api/produtos?nome=teclado`, também precisam ser definidos. Evite criar parâmetros com significados diferentes em cada endpoint. Respostas paginadas podem incluir itens, número da página, tamanho e informações de navegação, conforme as necessidades do cliente.

Em bases grandes ou com mudanças constantes, paginação por cursor pode apresentar vantagens sobre paginação por deslocamento. Não é necessário começar com a solução mais sofisticada; o essencial é antecipar o contrato e medir os problemas reais.

## 21. Segurança: o que falta no nosso projeto?

Esta API educacional não possui autenticação e autoriza qualquer pessoa com acesso ao servidor a cadastrar, atualizar ou excluir produtos. Portanto, **não a exponha publicamente como aplicação de produção** sem implementar controles de segurança.

Uma evolução com Spring Security precisa determinar quais operações exigem identidade autenticada, quais perfis podem executá-las e como credenciais serão protegidas. `HTTPS` é essencial para proteger os dados em trânsito. Além disso, valide entradas, limite tamanhos de payload e evite incluir informações internas em erros.

CORS merece atenção especial. Ele é um mecanismo aplicado por navegadores para controlar acesso de scripts a respostas entre origens, e não um substituto de autenticação. Habilitar `*` de forma indiscriminada não protege a API. Da mesma maneira, uma API Key simples não deve ser tratada como solução universal de identidade e autorização.

Antes da implantação, também considere gestão de segredos, atualização de dependências, taxa máxima de requisições, backups e logs sem dados sensíveis desnecessários.

## 22. Documentando uma API com OpenAPI

Mesmo uma API pequena se beneficia de documentação clara. O consumidor precisa saber quais rotas existem, como enviar JSON, quais códigos esperar e quais restrições se aplicam aos campos.

A especificação OpenAPI permite descrever operações HTTP de maneira legível por ferramentas. Interfaces como Swagger UI ajudam a explorar e experimentar endpoints quando integradas à aplicação. Essas ferramentas não tornam a API automaticamente segura ou correta: elas tornam o contrato mais visível.

Uma documentação útil contém exemplos reais de requisição e resposta, erros comuns, autenticação, limites e eventuais políticas de mudança. Para APIs públicas, documentar de forma consistente reduz dúvidas e diminui retrabalho entre equipes frontend, backend e parceiros.

## 23. Versionamento sem criar complexidade desnecessária

É comum encontrar caminhos como `/api/v1/produtos`. Essa é uma estratégia possível, mas não a única. O versionamento também pode aparecer em cabeçalhos, tipos de mídia ou políticas de compatibilidade.

Mais importante do que escolher um prefixo é definir o que constitui uma quebra de contrato. Remover um campo obrigatório, mudar o tipo de um atributo ou alterar o significado de um status pode prejudicar consumidores existentes. Adicionar um campo opcional costuma ser mais simples, desde que os clientes tenham sido desenvolvidos para tolerar extensões.

Não é necessário lançar a primeira versão já com uma arquitetura complexa de versões. Porém, convém decidir como a evolução será comunicada, testada e descontinuada. Em integrações corporativas, avisos de depreciação e períodos de transição são tão importantes quanto o código.

## 24. Monitoramento e desempenho

Uma aplicação que responde corretamente em testes locais ainda pode falhar em produção por tráfego, concorrência ou dependências externas. Por isso, acompanhe tempo de resposta, taxa de erros, consumo de recursos e disponibilidade.

Logs estruturados e identificadores de correlação ajudam a investigar falhas que atravessam serviços. Métricas permitem perceber aumento de latência ou erros `5xx`. Tracing distribuído pode explicar onde uma requisição demora quando diversos componentes participam de seu processamento.

O Spring Boot oferece integração com mecanismos de observabilidade, inclusive por meio do Actuator. Entretanto, endpoints administrativos de saúde, métricas e configuração devem receber proteção adequada. Não publique informações operacionais sensíveis apenas por serem convenientes para depuração.

## 25. Erros comuns de quem começa com REST

Um erro frequente é pensar que REST significa simplesmente retornar JSON. JSON é um formato de representação, não uma arquitetura. Uma aplicação pode produzir JSON e ainda violar restrições essenciais do estilo REST.

Outra confusão é considerar todo endpoint com `@RestController` automaticamente RESTful. A anotação facilita a implementação HTTP, mas não determina a qualidade do contrato. É possível escrever uma interface confusa, usar `GET` para remover dados ou devolver `200` para qualquer falha mesmo com Spring Boot.

Também devemos evitar transformar o controlador em uma classe gigante que contém SQL, validações, autenticação e regras de cálculo. Isso torna a aplicação mais difícil de testar. Por outro lado, criar dezenas de camadas para um CRUD simples pode representar excesso de engenharia. Uma boa arquitetura equilibra clareza, isolamento e custo.

Finalmente, não confunda `stateless` com ausência de persistência. O servidor pode manter recursos em banco de dados e continuar tratando cada requisição de maneira autossuficiente. O que REST restringe é a dependência de estado conversacional guardado no servidor entre chamadas.

## 26. RESTful significa cumprir todas as restrições?

Em sentido rigoroso, uma aplicação RESTful segue as restrições do estilo REST, incluindo interface uniforme, mensagens autodescritivas e hipermídia como mecanismo do estado da aplicação. A maioria das APIs chamadas de “REST” na indústria utiliza recursos, URLs, verbos HTTP e JSON, mas nem sempre oferece navegação por links ou todas as características descritas por Roy Fielding.

Nossa API é um exemplo pragmático de HTTP orientado a recursos, muito usado em projetos reais. Ela apresenta boas convenções de métodos e respostas, mas não implementa plenamente navegação por hipermídia. Reconhecer essa diferença evita ensinar que bastam `GET`, `POST`, `PUT` e `DELETE` para atingir integralmente o estilo REST.

É possível acrescentar links de navegação às representações, documentar transições disponíveis e explorar bibliotecas como Spring HATEOAS. Entretanto, faça isso por necessidade e com entendimento do benefício, não apenas para adicionar mais uma dependência.

## 27. Exercício prático para consolidar o aprendizado

Agora que a API funciona, experimente acrescentar um campo `descricao` opcional ao produto. Atualize os DTOs, o modelo e os testes. Depois, adicione uma validação para impedir nomes com mais de 100 caracteres e confirme a rejeição com `400`.

Em seguida, implemente uma consulta filtrada por nome. Antes de escrever o código, decida como tratar diferenças de maiúsculas e minúsculas, termos parciais e coleções vazias. Registre essas decisões no contrato e crie testes para cada cenário.

Por fim, construa um pequeno cliente JavaScript com `fetch` que liste os produtos e cadastre um novo item. Essa etapa demonstra como frontend e backend podem evoluir separadamente, desde que compartilhem um contrato HTTP estável.

### Perguntas para revisão

1. Qual é a diferença entre `ProdutoRequest` e `ProdutoResponse`?
2. Por que retornar `201 Created` com `Location` após o cadastro?
3. Em que situação nosso `PUT` responde `404`?
4. Por que repetir `DELETE` não exige o mesmo status HTTP?
5. Qual problema o `@Valid` resolve e qual problema ele não resolve?
6. Por que `ConcurrentHashMap` não substitui um banco transacional?
7. O que uma resposta `ProblemDetail` melhora para o consumidor?
8. Qual é a diferença entre autenticação e autorização?
9. Por que nem toda API com JSON é rigorosamente RESTful?
10. Quais testes você acrescentaria antes de colocar a API em produção?

## Conclusão

Criar uma **API RESTful com Spring Boot** é mais do que registrar rotas e retornar objetos serializados. O trabalho começa com um contrato claro: recursos, métodos HTTP, formatos, status, validações e regras previsíveis. A implementação em Java fica mais sustentável quando separa responsabilidades e utiliza testes para proteger esse contrato.

Neste projeto, você construiu um CRUD de produtos com DTOs, um repositório em memória, serviço de aplicação, controlador REST e tratamento de erros. Aprendeu também por que uma resposta `201` deve identificar o recurso criado, como `404` e `400` comunicam problemas diferentes e de que maneira as propriedades HTTP orientam clientes e servidores.

O resultado é uma base educacional, não uma aplicação pronta para a internet pública. Para torná-la operacional, as próximas etapas incluem persistência real, autenticação, autorização, migrações de banco, testes mais amplos e monitoramento. Construir essas capacidades gradualmente é mais produtivo do que tentar aprender todo o ecossistema de uma vez.

**Próxima lição:** vamos substituir a persistência em memória por PostgreSQL e Spring Data JPA, modelar entidades, aplicar migrações e testar transações. Assim, o catálogo continuará existindo mesmo depois de reiniciar o servidor.

## Referências e materiais complementares

- [Spring Boot — documentação de referência](https://docs.spring.io/spring-boot/reference/)
- [Spring Framework — Spring Web MVC](https://docs.spring.io/spring-framework/reference/web/webmvc.html)
- [Spring Framework — validação](https://docs.spring.io/spring-framework/reference/core/validation/beanvalidation.html)
- [Spring Guides — Building a RESTful Web Service](https://spring.io/guides/gs/rest-service)
- [Spring Initializr](https://start.spring.io/)
- [HTTP Semantics — RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html)
- [Problem Details for HTTP APIs — RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [Tese de Roy Fielding — Architectural Styles and the Design of Network-based Software Architectures](https://ics.uci.edu/~fielding/pubs/dissertation/top.htm)
