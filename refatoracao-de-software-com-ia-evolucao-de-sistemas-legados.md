---
title: "Refatoração 2.0: Como a Inteligência Artificial Está Transformando a Evolução de Software"
seo_title: "Refatoração de Software com IA: Estratégias e Boas Práticas"
slug: "refatoracao-de-software-com-ia-evolucao-de-sistemas-legados"
meta_description: "Aprenda a refatorar e modernizar sistemas legados com IA, planejamento incremental, engenharia de contexto, testes, métricas e revisão humana."
focus_keyphrase: "refatoração de software com IA"
related_keywords:
  - "modernização de sistemas legados"
  - "migração de software com inteligência artificial"
  - "engenharia de contexto"
  - "harness engineering"
  - "agentes de IA para programação"
  - "testes de caracterização"
  - "code smells"
  - "migração de design system"
  - "refatoração incremental"
  - "AGENTS.md"
category: "Arquitetura de Software"
tags:
  - "Arquitetura de Software"
  - "Inteligência Artificial"
  - "Refatoração"
  - "Engenharia de Software"
  - "Sistemas Legados"
  - "Modernização de Software"
  - "Agentes de IA"
  - "Testes de Software"
  - "Design System"
  - "DevOps"
  - "Qualidade de Código"
excerpt: "A inteligência artificial permite transformar código em escala, mas evoluir um sistema exige compreender seu comportamento, planejar mudanças seguras, medir resultados e preservar a responsabilidade humana."
---

# Refatoração 2.0: Como a Inteligência Artificial Está Transformando a Evolução de Software

Se escrever código deixou de ser uma das atividades mais demoradas do desenvolvimento, por que ainda encontramos sistemas difíceis de manter, migrações que se arrastam durante meses e alterações aparentemente simples que provocam regressões?

A resposta está na diferença entre produzir código e evoluir software.

Em um sistema real, mudar uma tela pode exigir compreender regras de negócio, contratos entre aplicações, diferentes versões de bibliotecas, decisões arquiteturais antigas e comportamentos que nunca foram formalmente documentados. A inteligência artificial pode acelerar a investigação e a execução dessas mudanças. Entretanto, não elimina as consequências de uma decisão equivocada.

A palestra **Refatoração 2.0: Como a IA está Transformando a Evolução de Software**, apresentada por Camila Tigre no contexto de Arquitetura de Software da UNIPDS, oferece uma oportunidade de repensar a relação entre refatoração, modernização, agentes de IA e responsabilidade técnica.

> **Sobre o estudo:** este artigo é uma elaboração educacional independente baseada na transcrição disponibilizada da palestra de 18 de dezembro de 2026. Os casos empresariais são apresentados como relatos da palestrante. Exemplos de código, tabelas, diagramas, exercícios e critérios de aprovação são complementos didáticos, não reproduções dos slides nem do código das empresas mencionadas.

## 1. O que vamos aprender

Ao concluir este estudo, você deverá ser capaz de:

- distinguir refatoração, migração e modernização;
- identificar sinais de que um sistema precisa evoluir;
- decidir quando refatorar e quando preservar o código existente;
- transformar regras de negócio em critérios verificáveis;
- planejar migrações incrementais apoiadas por agentes de IA;
- compreender a diferença entre prompt, contexto e mecanismos de controle;
- identificar mudanças não autorizadas e falsos positivos;
- utilizar testes, análise estática e evidências visuais para prevenir regressões;
- avaliar o impacto técnico e econômico de uma alteração;
- aplicar esses princípios em sistemas Java, aplicações web e arquiteturas com múltiplos repositórios.

O objetivo não é fornecer um prompt mágico. É desenvolver o raciocínio necessário para construir um processo seguro, mesmo quando o modelo de IA utilizado mudar.

## 2. Código mais barato não significa software melhor

A automação pode reduzir o esforço necessário para gerar uma tela, implementar um método ou substituir componentes de uma biblioteca. Mas essa redução não significa que o custo total de desenvolvimento diminua na mesma proporção.

A geração de código passa a envolver custos de processamento, tokens, integração de ferramentas, revisão e validação. Se a quantidade de código produzido aumentar sem controle, a manutenção futura também pode se tornar mais cara.

| Produção de código | Evolução de software |
|---|---|
| Quantidade de arquivos modificados | Redução de complexidade desnecessária |
| Número de pull requests | Capacidade de realizar mudanças com segurança |
| Velocidade de geração | Tempo para entregar valor validado |
| Novas linhas de código | Clareza, coesão e qualidade do sistema |
| Resposta imediata do agente | Resultado verificável e sustentável |

Uma equipe pode dobrar o número de pull requests sem melhorar a experiência do usuário ou a estabilidade da aplicação.

A pergunta mais importante é: **o sistema tornou-se mais fácil de compreender, modificar, testar e operar?**

## 3. Por que mudar software sempre teve custo?

A IA não criou os problemas clássicos da engenharia de software. Ela modifica a escala em que podemos enfrentá-los.

Entre os obstáculos discutidos na palestra estão:

- **Acoplamento:** uma alteração em um componente exige mudanças em outros componentes que dependem dele.
- **Baixa coesão:** responsabilidades diferentes estão misturadas na mesma unidade de código.
- **Comportamentos implícitos:** detalhes importantes da aplicação não estão registrados em requisitos ou testes.
- **Conhecimento concentrado:** determinadas regras são conhecidas apenas por pessoas que podem já não estar disponíveis.
- **Fronteiras desconhecidas:** um fluxo atravessa sistemas e repositórios que não foram considerados no planejamento.
- **Risco de regressão:** a correção de um problema cria outro comportamento indesejado.

Imagine uma aplicação cuja autenticação está misturada às regras de negócio em dezenas de controladores. A substituição do fornecedor de identidade deixa de ser uma simples configuração: torna-se uma alteração transversal.

O custo não está apenas nas linhas que precisam ser modificadas, mas no trabalho de entender aquilo que deve continuar funcionando.

## 4. Refatoração, migração e modernização não são sinônimos

Os três conceitos podem fazer parte de uma mesma iniciativa, mas possuem diferentes objetivos.

| Conceito | Objetivo | Exemplo |
|---|---|---|
| Refatoração | Melhorar a estrutura interna preservando o comportamento observável acordado | Extrair uma regra de negócio de um controlador |
| Migração | Transferir uma solução, dependência ou conjunto de dados para outra implementação ou ambiente | Migrar componentes para uma nova versão do design system |
| Modernização | Atualizar a solução para atender objetivos técnicos e de negócio | Substituir uma plataforma sem suporte ou introduzir entrega automatizada |

Uma migração pode incluir refatorações. Uma modernização pode incluir migrações, mudanças funcionais e alterações de infraestrutura.

No entanto, é importante explicitar qual comportamento poderá mudar e qual deverá permanecer estável.

Se uma equipe altera uma regra de autorização durante uma refatoração estrutural sem que isso tenha sido aprovado, ela introduziu uma mudança funcional. O fato de o código ficar mais elegante não torna a mudança aceitável.

### 4.1. A fronteira do comportamento

O comportamento observável não se limita ao retorno de um método.

Ele pode envolver:

- respostas HTTP e contratos de integração;
- persistência e histórico de dados;
- permissões e regras de autorização;
- transições de estado;
- mensagens de erro;
- aparência e interações da interface;
- acessibilidade;
- eventos publicados e efeitos colaterais.

Assim, preservar o comportamento requer definir aquilo que efetivamente constitui o contrato do sistema.

## 5. Quando vale a pena refatorar?

Não é necessário refatorar todo código antigo ou toda implementação que não corresponda ao estilo preferido de um desenvolvedor.

A decisão deve considerar o problema concreto e o benefício esperado.

| Sinal | Investigação recomendada |
|---|---|
| Defeitos recorrentes em uma funcionalidade | Analisar causas, cobertura comportamental e dependências |
| Uma mudança pequena exige dezenas de alterações | Examinar acoplamento e responsabilidades |
| Testes difíceis de escrever | Avaliar dependências externas e pontos de isolamento |
| Biblioteca sem suporte adequado | Planejar atualização e verificar compatibilidade |
| Tempo de execução insatisfatório | Medir o gargalo real antes de alterar |
| Código difícil de compreender | Identificar riscos de manutenção e oportunidades de simplificação |

Também existem situações em que não refatorar é uma decisão razoável: um módulo estável, pouco alterado, com risco operacional elevado e sem benefício demonstrável pode não justificar uma intervenção ampla naquele momento.

Dívida técnica não deve ser confundida com qualquer preferência estética.

### 5.1. O critério de priorização

Uma forma didática de priorizar é registrar quatro dimensões:

1. Qual problema existe?
2. Qual impacto ele provoca?
3. Qual esforço será necessário para resolvê-lo?
4. Qual risco existe ao alterar o comportamento atual?

Considere duas propostas hipotéticas:

| Proposta | Benefício esperado | Risco | Decisão inicial |
|---|---|---|---|
| Padronizar nomes de variáveis em módulo estável | Pequeno | Baixo | Aguardar necessidade real |
| Isolar dependência externa que provoca falhas recorrentes | Potencialmente alto | Médio | Investigar e planejar em etapas |

A escolha depende de evidências e objetivos do negócio, não da quantidade de código que a IA consegue gerar.

## 6. Code smells: sinais de investigação, não sentenças

Code smells são características do código que podem indicar problemas de projeto ou manutenção. Um sinal, isoladamente, não demonstra a existência de um defeito.

| Code smell | Possível problema | Técnica candidata |
|---|---|---|
| Long Method | Método com várias responsabilidades | Extract Method |
| Large Class | Classe que concentra funções demais | Extract Class |
| Duplicated Code | Repetição de regras que deveriam evoluir juntas | Extrair abstração adequada |
| Feature Envy | Comportamento excessivamente dependente de outra classe | Move Method |
| Long Parameter List | Interface difícil de compreender | Agrupar parâmetros relacionados |
| Shotgun Surgery | Uma mudança exige alterações dispersas | Reorganizar responsabilidades e dependências |
| Condicionais aninhadas | Fluxo difícil de acompanhar | Guard Clauses ou decomposição |
| Dependência rígida de implementação | Substituição e testes dificultados | Criar fronteira adequada |

O exemplo de Shotgun Surgery é especialmente relevante para agentes: quando uma regra está espalhada por aplicações diferentes, analisar apenas um repositório produz uma visão incompleta.

Um agente pode encontrar um método aparentemente sem referências e concluir incorretamente que é código morto. A ausência de referências em uma busca não prova que a função deixou de ser utilizada.

Antes de remover, considere integrações externas, reflexão, configuração, jobs, chamadas dinâmicas e consumidores que não estejam no repositório analisado.

## 7. Coesão, acoplamento e separação de responsabilidades

Os fundamentos da engenharia continuam válidos na era da IA.

Um código de alta coesão reúne responsabilidades relacionadas. Um código com acoplamento controlado depende de outros componentes através de interfaces claras.

Considere esta organização conceitual:

~~~text
Antes
Controlador HTTP
  ├── valida dados de entrada
  ├── calcula regras de negócio
  ├── consulta o banco
  ├── chama um serviço externo
  └── publica eventos

Depois
Controlador HTTP
  └── Caso de uso
        ├── Regra de domínio
        ├── Repositório
        └── Adaptador de integração
~~~

A segunda estrutura pode facilitar testes e alterações, mas acrescentar camadas indiscriminadamente também pode aumentar a complexidade.

O arquiteto deve avaliar se a separação melhora a capacidade de evolução naquele contexto.

## 8. Exemplo Java: simplificando uma função sem alterar o resultado

O exemplo independente a seguir ilustra a técnica de guard clauses. A classe calcula um desconto de acordo com a situação de uma compra.

### 8.1. Antes

~~~java
import java.math.BigDecimal;

class CalculadoraDesconto {

    BigDecimal calcular(BigDecimal valor, boolean clienteAtivo,
                         boolean clientePremium) {
        BigDecimal desconto = BigDecimal.ZERO;

        if (valor != null && valor.signum() > 0) {
            if (clienteAtivo) {
                if (clientePremium) {
                    desconto = valor.multiply(new BigDecimal("0.10"));
                }
            }
        }

        return desconto;
    }
}
~~~

### 8.2. Depois

~~~java
import java.math.BigDecimal;

class CalculadoraDesconto {

    BigDecimal calcular(BigDecimal valor, boolean clienteAtivo,
                         boolean clientePremium) {

        if (valor == null || valor.signum() <= 0) {
            return BigDecimal.ZERO;
        }

        if (!clienteAtivo || !clientePremium) {
            return BigDecimal.ZERO;
        }

        return valor.multiply(new BigDecimal("0.10"));
    }
}
~~~

Nesse exemplo, a função mantém o comportamento para valores nulos, negativos e positivos, respeitando as mesmas condições de elegibilidade.

O objetivo da alteração é reduzir o aninhamento e facilitar a compreensão do fluxo. Não existe uma alegação de melhoria relevante de desempenho.

### 8.3. Testes de caracterização

Antes da alteração, registre os resultados esperados para os cenários representativos.

~~~java
import static org.junit.jupiter.api.Assertions.assertEquals;

import java.math.BigDecimal;
import org.junit.jupiter.api.Test;

class CalculadoraDescontoTest {

    private final CalculadoraDesconto calculadora =
        new CalculadoraDesconto();

    @Test
    void concedeDezPorCentoAoClientePremiumAtivo() {
        assertEquals(new BigDecimal("10.00"),
            calculadora.calcular(new BigDecimal("100"), true, true));
    }

    @Test
    void naoConcedeDescontoAoClienteInativo() {
        assertEquals(BigDecimal.ZERO,
            calculadora.calcular(new BigDecimal("100"), false, true));
    }

    @Test
    void naoConcedeDescontoAoClienteNaoPremium() {
        assertEquals(BigDecimal.ZERO,
            calculadora.calcular(new BigDecimal("100"), true, false));
    }

    @Test
    void trataValoresNaoPositivosENulos() {
        assertEquals(BigDecimal.ZERO,
            calculadora.calcular(BigDecimal.ZERO, true, true));

        assertEquals(BigDecimal.ZERO,
            calculadora.calcular(new BigDecimal("-1"), true, true));

        assertEquals(BigDecimal.ZERO,
            calculadora.calcular(null, true, true));
    }
}
~~~

Esses testes documentam parte do comportamento existente. Devem passar antes e depois da refatoração; se falharem inicialmente, o problema precisa ser investigado antes de prosseguir.

Os trechos são ilustrativos e não foram executados em um projeto Java real para este artigo. Em aplicações financeiras, regras de arredondamento e escala monetária também precisam ser especificadas.

## 9. Testes de caracterização: aprender antes de transformar

Em um legado, frequentemente a equipe não possui uma especificação completa do comportamento atual.

Testes de caracterização ajudam a registrar aquilo que o código efetivamente faz em condições definidas.

Isso não significa que todo comportamento atual seja correto. Uma peculiaridade pode ser um defeito histórico que nunca foi corrigido.

É importante separar três categorias:

| Categoria | Tratamento |
|---|---|
| Comportamento esperado e confirmado | Preservar e testar |
| Comportamento observado, mas ambíguo | Investigar com responsáveis pelo negócio |
| Defeito conhecido | Registrar e tratar em alteração funcional própria |

O modelo de IA pode ajudar a localizar cenários, escrever testes e identificar lacunas. Entretanto, não deve decidir sozinho que uma particularidade existente é equivocada.

Uma boa estratégia é validar os testes antes da modificação e evitar alterações que simplesmente adaptem as expectativas dos testes ao novo código.

## 10. A inteligência artificial muda a escala da transformação

Antes dos agentes, mapear centenas de referências em vários repositórios exigia esforço considerável. Ferramentas de busca, IDEs, scripts e análise estática já ajudavam, mas a interpretação dos resultados precisava ser organizada.

Agentes podem combinar pesquisa textual, leitura de documentação, análise de dependências e execução de verificações.

| Atividade | Contribuição possível da IA |
|---|---|
| Inventário | Localizar ocorrências e agrupar padrões |
| Diagnóstico | Sugerir hipóteses para defeitos e dificuldades |
| Planejamento | Comparar estratégias e decompor trabalho |
| Implementação | Executar transformações repetitivas |
| Validação | Rodar testes, builds e verificações configuradas |
| Documentação | Organizar evidências e registrar pendências |

A contribuição mais valiosa nem sempre é escrever a alteração. Pode ser descobrir quais partes não devem ser modificadas.

## 11. O gargalo passa a ser compreender a mudança

Um agente que recebe a instrução de atualizar todos os componentes de uma aplicação não sabe automaticamente:

- quais versões devem ser consolidadas;
- quais bibliotecas são permitidas;
- quais contratos externos são obrigatórios;
- quais comportamentos são requisitos de negócio;
- quais exceções precisam permanecer;
- qual risco operacional a equipe aceita.

Se essas respostas não forem fornecidas, o modelo poderá preencher lacunas com hipóteses e produzir soluções tecnicamente plausíveis, mas inadequadas.

A palestra desloca a ênfase da geração de código para a especificação do problema.

Em vez de pedir uma implementação imediatamente, solicite primeiro um diagnóstico fundamentado, alternativas e um plano de transformação.

## 12. Engenharia de prompt, contexto e harness

A palestra discute três formas complementares de orientar agentes. A nomenclatura pode variar entre ferramentas e equipes; a distinção abaixo é operacional.

| Camada | Finalidade | Exemplo |
|---|---|---|
| Engenharia de prompt | Formular a tarefa e o resultado esperado | Migrar somente o componente Avatar |
| Engenharia de contexto | Disponibilizar informações necessárias à decisão | Código, contratos, documentação, ADRs e regras de negócio |
| Harness engineering | Organizar o ambiente, ferramentas, permissões e verificações | Testes obrigatórios, análise estática, limites de escrita e aprovação |

Um prompt detalhado não substitui documentação ausente.

Um arquivo bem escrito de instruções não substitui controles efetivos de acesso.

Uma pipeline que aprova o build não substitui a confirmação de que o comportamento correto foi implementado.

Essas três camadas trabalham juntas.

### 12.1. Contexto suficiente, não contexto ilimitado

Fornecer todo o conteúdo de uma organização a um agente pode ser caro, difícil de interpretar e inadequado do ponto de vista de segurança.

A seleção deve priorizar:

- versão realmente utilizada do código;
- documentação pertinente à mudança;
- consumidores e integrações relevantes;
- decisões arquiteturais vigentes;
- regras de negócio validadas;
- dados de teste autorizados.

Um resumo de investigação pode servir de contexto para etapas posteriores, desde que conserve referências verificáveis e diferencie fatos de hipóteses.

## 13. AGENTS.md: instruções do projeto

A palestrante cita o uso de um arquivo AGENTS.md na raiz do repositório para comunicar padrões de desenvolvimento aos agentes.

A compatibilidade e a precedência dessas instruções dependem da ferramenta utilizada. O exemplo abaixo representa um contrato de trabalho para um projeto hipotético, não uma cópia de instruções empresariais.

~~~markdown
# Instruções para agentes

## Objetivo
Preservar o comportamento funcional durante refatorações.

## Arquitetura
- Manter regras de negócio isoladas da infraestrutura.
- Respeitar contratos públicos.
- Não introduzir novas dependências sem aprovação.

## Escopo
- Alterar somente arquivos aprovados no plano.
- Não modificar integrações externas por iniciativa própria.
- Não remover código com utilização não confirmada.

## Verificação
- Executar os testes existentes antes e depois.
- Registrar falhas e resultados não executados.
- Não flexibilizar testes para aprovar uma regressão.

## Segurança
- Não acessar ambientes de produção para implementar mudanças.
- Não expor credenciais ou dados sensíveis.
- Solicitar autorização para operações destrutivas.

## Entrega
- Apresentar mudanças, riscos, evidências e pendências.
- Interromper a execução diante de regras ambíguas.
~~~

Essas instruções devem ser acompanhadas de permissões reais, proteção de branches, ambientes isolados e automações de CI adequadas. Um agente pode interpretar ou desrespeitar regras textuais; elas não funcionam como barreiras de segurança por si só.

## 14. Planejar antes de implementar

Uma mudança relevante pode ser dividida em sete etapas.

~~~text
1. Definir o problema e os objetivos
                |
2. Investigar código e comportamento atual
                |
3. Registrar evidências e testes de referência
                |
4. Elaborar plano e delimitar escopo
                |
         Aprovação humana
                |
5. Implementar um lote pequeno
                |
6. Executar verificações e comparar resultados
                |
7. Revisar, decidir e registrar aprendizado
                |
          Próximo lote
~~~

A etapa de aprovação transforma a participação humana em parte do processo, e não apenas em uma verificação tardia.

Se a implementação revelar uma dependência que não estava prevista, o agente deve registrar a descoberta e propor uma revisão do plano. Não deve ampliar automaticamente o escopo.

## 15. O de-para como revisão antecipada

Um dos aspectos mais práticos apresentados na palestra é solicitar ao agente que descreva o código atual e a transformação pretendida antes de editar os arquivos.

O relatório de investigação pode seguir este formato:

| Evidência | Situação atual | Proposta | Risco |
|---|---|---|---|
| Componente de perfil | Avatar legado com clique | Avatar atual dentro de controle interativo | Perder navegação por teclado |
| Formulário de cadastro | Botão legado | Botão do design system atual | Alterar estados desabilitados |
| Diálogo de confirmação | Propriedade de fechamento antiga | Interface atual de fechamento | Não restaurar o foco |

Para tornar a evidência auditável, inclua caminhos de arquivos, referências de código e versões do repositório analisadas.

Diferencie o que foi constatado do que ainda precisa de validação.

Assim, parte da revisão técnica ocorre antes da geração do código. A revisão do diff final continua necessária para conferir se o plano foi efetivamente respeitado.

## 16. Caso prático da palestra: atualização de um design system

Camila descreve uma experiência de modernização de uma aplicação de grande porte, com diferentes versões de componentes e bibliotecas coexistindo no mesmo repositório.

Segundo o relato, a atualização do React para a versão 17 funcionou como uma etapa habilitadora de outras iniciativas. Essa versão aparece como um marco intermediário do caso, não como uma recomendação de versão atual.

O trabalho de migração dos componentes exigia:

- inventariar usos de componentes legados;
- identificar diferenças entre versões;
- consultar o repositório e a documentação do design system;
- compreender alterações incompatíveis;
- mapear propriedades, estados e comportamentos;
- verificar regras de acessibilidade;
- preservar padrões arquiteturais decididos pela equipe;
- permitir que outros profissionais participassem do trabalho.

A palestrante não divulgou o código ou os dados internos da plataforma. Por isso, as representações a seguir são exemplos hipotéticos inspirados nos desafios descritos.

### 16.1. Por que não substituir todos os componentes de uma vez?

Uma pesquisa textual pode identificar milhares de imports, mas nem todos os usos possuem a mesma complexidade.

Uma estratégia incremental pode agrupar componentes por risco.

| Lote | Escopo sugerido | Validação |
|---|---|---|
| Piloto | Componentes simples e pouco integrados | Build, testes e comparação visual |
| Intermediário | Formulários, selects e estados dinâmicos | Interações, validação e acessibilidade |
| Complexo | Diálogos, fluxos críticos e componentes compostos | Fluxos completos e revisão de design |

Escolher o piloto por impacto reduzido permite aprender sobre incompatibilidades antes de executar transformações maiores.

## 17. Exemplo de migração: preservar a interação de um avatar

Imagine que um componente legado exiba uma fotografia e também permita abrir o perfil da pessoa.

~~~tsx
<LegacyAvatar
  name={name}
  src={photoUrl}
  onClick={openProfile}
/>
~~~

Na próxima versão hipotética do design system, o componente visual deixa de ser interativo. Substituí-lo simplesmente por um novo Avatar não preservaria o comportamento.

Uma composição possível, dependendo da documentação do componente real, seria:

~~~tsx
<button
  type="button"
  aria-label={"Abrir perfil de " + name}
  onClick={openProfile}
>
  <Avatar name={name} src={photoUrl} />
</button>
~~~

Esse trecho é pseudocódigo JSX: nomes, propriedades, estilos e APIs são ilustrativos.

A implementação deve ser avaliada quanto a aparência, navegação por teclado, nome acessível, área de clique, ausência de controles interativos aninhados e funcionamento quando a imagem não carrega.

Se o agente criar um componente independente para imitar o design system sem autorização, poderá resolver um problema local e, ao mesmo tempo, contrariar o objetivo de padronização.

Esse tipo de ocorrência foi relatado na palestra e demonstra por que o sucesso de compilação não basta.

## 18. A estratégia de migração depende das fronteiras

Um mesmo objetivo pode ser alcançado por diferentes abordagens.

| Estratégia | Quando considerar | Limitação |
|---|---|---|
| Por componente | Reutilização ampla e substituição padronizada | Pode atravessar muitos fluxos de negócio |
| Por funcionalidade | Fluxos relativamente independentes | Versões diferentes podem coexistir por mais tempo |
| Por repositório | Fronteiras claras entre aplicações | Exige coordenação de contratos |
| Por versão intermediária | Dependências incompatíveis com salto direto | Aumenta número de etapas e manutenção temporária |

A decisão precisa considerar impacto, reversibilidade, disponibilidade da equipe e compatibilidade com sistemas consumidores.

Em alguns casos, um adaptador temporário pode reduzir acoplamento durante a migração. Deve haver um plano para removê-lo após a transição, evitando acumular uma nova camada de dívida técnica.

## 19. Evidências automatizadas e ferramentas determinísticas

Um modelo generativo pode produzir diferentes respostas para tarefas semelhantes. Por isso, a validação precisa incorporar ferramentas que executem regras explicitamente programadas.

| Ferramenta ou técnica | O que ajuda a verificar |
|---|---|
| Linter | Convenções e padrões configurados |
| Verificação de tipos | Compatibilidade estática de determinados contratos |
| Build | Capacidade de compilar ou empacotar a aplicação |
| Testes unitários | Regras isoladas |
| Testes de integração | Comunicação entre componentes |
| Testes de contrato | Compatibilidade de interfaces |
| Testes end-to-end | Fluxos representativos do usuário |
| Análise estática | Problemas previstos pelas regras configuradas |
| Observabilidade | Sinais de comportamento durante execução |

Nenhuma dessas verificações é universalmente suficiente.

Um build bem-sucedido não comprova ausência de regressão funcional. Um teste aprovado não garante segurança integral. Uma análise estática não substitui a compreensão do negócio.

A CI deve combinar verificações adequadas ao risco da alteração.

## 20. Validação visual, acessibilidade e experiência de usuário

Em migrações de interface, é necessário verificar mais do que o aspecto técnico dos componentes.

A palestrante relata solicitar capturas de tela antes e depois da transformação para facilitar a avaliação em conjunto com profissionais de design.

~~~text
Versão anterior                    Versão migrada
     |                                   |
Mesma tela e dados                 Mesma tela e dados
     |                                   |
Captura + interações               Captura + interações
     |                                   |
     +------------ Comparação -----------+
                       |
           Diferenças previstas?
              Sim / Não / Investigar
~~~

Snapshots e capturas permitem detectar diferenças visuais, mas não comprovam que uma interface permanece acessível ou que todas as interações funcionam.

Inclua também:

- navegação por teclado e foco;
- ações de clique;
- comportamento responsivo;
- mensagens de erro;
- estados de carregamento e desabilitado;
- nomes acessíveis e semântica dos controles.

Quando diferenças visuais forem intencionais, registre-as e valide-as com os responsáveis pelo produto ou design.

## 21. Contratos de serviços e sistemas legados

Em aplicações backend, o equivalente a preservar a aparência é preservar os contratos e efeitos autorizados.

Imagine a migração de uma camada responsável por registrar solicitações.

Antes da mudança, o agente deve localizar:

- endpoints e consumidores;
- formas de autenticação e autorização;
- validações e mensagens;
- transações e constraints do banco;
- eventos publicados;
- regras de idempotência;
- jobs e integrações que dependam dos registros.

Uma melhoria interna não autoriza mudar o esquema de resposta de um endpoint, eliminar um evento ou alterar a política transacional.

Em um sistema Java legado, testes unitários podem ser complementados por testes de integração com a tecnologia de persistência efetivamente relevante, em ambiente de teste autorizado. Um banco substituto não comprova automaticamente compatibilidade com todos os recursos e comportamentos do banco real.

A regra é simples: **a transformação deve preservar os contratos que fazem parte do escopo aprovado.**

## 22. Casos de mercado: transformar em escala sem ignorar o processo

A palestra cita exemplos de iniciativas de modernização atribuídas à Atlassian e à Shopify. O interesse dos casos está na estratégia aplicada: dividir a migração, documentar padrões, comparar comportamentos e avaliar resultados.

No primeiro relato, são discutidas mudanças de componentes de interface e sua validação visual. No segundo, são mencionadas migrações incrementais envolvendo tecnologias de componentes web e medições de tamanho de pacotes e desempenho.

Os nomes e os detalhes específicos vieram da transcrição automática. Como os artigos originais e as referências completas dos slides não foram disponibilizados, não é possível confirmar neste estudo todos os números, siglas ou tecnologias de origem e destino. Não utilizaremos percentuais ambíguos como prova quantitativa.

O aprendizado aplicável é o padrão compartilhado:

1. conhecer o objetivo da migração;
2. organizar as ocorrências por complexidade;
3. definir o padrão da transformação;
4. validar o comportamento antes e depois;
5. revisar decisões;
6. medir resultados com critérios comparáveis.

O agente opera dentro desse processo. Ele não torna o processo dispensável.

## 23. Medir antes para demonstrar depois

A sessão de perguntas abordou uma ideia relevante: incorporar benchmarks ao próprio fluxo de desenvolvimento.

Sem uma linha de base, torna-se difícil demonstrar que uma refatoração realmente melhorou o sistema.

| Objetivo | Métrica possível |
|---|---|
| Melhorar desempenho de uma API | Latência p50, p95 e p99 sob carga definida |
| Reduzir instabilidade | Taxa de falhas por quantidade de operações |
| Diminuir tamanho da aplicação web | Bytes transferidos e tamanho dos bundles |
| Melhorar build | Tempo de execução em condições comparáveis |
| Reduzir retrabalho | Frequência de regressões e esforço de correção |
| Facilitar manutenção | Tempo de execução de alterações representativas |
| Reduzir custos de IA | Custo por tarefa validada, incluindo revisão |

A escolha depende do objetivo. Nem toda refatoração precisa melhorar a latência. Uma melhoria estrutural pode ser avaliada por outras evidências.

### 23.1. Exemplo de benchmark hipotético

Suponha uma mudança de uma API destinada a reduzir latência sem alterar o contrato.

| Indicador | Antes | Depois | Variação |
|---|---:|---:|---:|
| Latência p95 | 500 ms | 350 ms | -30% |
| Taxa de erro | 0,5% | 0,5% | Sem alteração |
| Vazão | 100 req/s | 100 req/s | Sem alteração |

Esses números são fictícios, usados exclusivamente para explicar a comparação.

A redução é calculada por:

~~~text
(500 - 350) / 500 × 100 = 30%
~~~

Para que uma comparação real seja confiável, controle volume de requisições, conjunto de dados, cache, infraestrutura, concorrência, duração e condições de execução.

Um resultado isolado pode refletir variação do ambiente, e não a mudança do código.

## 24. Investigar a CI para identificar gargalos

Na discussão final, a palestrante relata utilizar informações de pipelines do Jenkins para investigar causas frequentes de falha.

A ideia pode ser adaptada a outras ferramentas de integração contínua.

Organize os eventos por categorias:

- falhas de compilação;
- falhas de testes determinísticas;
- testes intermitentes, também conhecidos como flaky tests;
- indisponibilidade de dependências;
- problemas de infraestrutura;
- consumo excessivo de recursos;
- duração elevada de etapas.

O agente pode analisar logs autorizados e produzir um relatório com referências aos dados observados.

As credenciais devem permanecer protegidas, com acesso mínimo necessário. Logs podem conter dados sensíveis e não devem ser enviados a serviços não aprovados.

O diagnóstico precisa separar causas de sintomas. Reexecutar automaticamente um teste intermitente pode esconder um defeito sem resolver sua origem.

## 25. Seleção de modelos e controle de custo

A palestra sugere utilizar modelos diferentes de acordo com as características da tarefa.

Um fluxo possível é:

| Tarefa | Estratégia |
|---|---|
| Investigar uma arquitetura e seus consumidores | Modelo capaz de interpretar dependências complexas |
| Elaborar um plano | Modelo adequado à análise de alternativas |
| Executar substituições previsíveis | Script, codemod ou modelo mais econômico |
| Auditar alterações | Ferramentas automatizadas e revisão independente |
| Formatar código | Formatador determinístico |

O critério não deve ser exclusivamente o custo por token. Considere precisão, tempo de execução, retrabalho e necessidade de intervenção humana.

O contexto também possui custo. Um relatório de inventário referenciado pode reduzir a repetição de leituras em etapas subsequentes.

Não existe um percentual universal de ocupação da janela de contexto que determine uma alucinação. O importante é verificar se as informações necessárias permanecem disponíveis e se as conclusões possuem evidências.

Preços, capacidades e rankings de modelos mencionados na palestra refletem a experiência do momento e não devem ser tratados como informações comerciais vigentes.

## 26. A nova responsabilidade da pessoa desenvolvedora

A execução de tarefas repetitivas pode ser delegada. A responsabilidade por admitir uma alteração em um sistema permanece com os profissionais e processos que a autorizam.

| Responsabilidade | Pergunta de revisão |
|---|---|
| Compreender a necessidade | Qual problema estamos resolvendo? |
| Definir o escopo | O que não pode ser alterado? |
| Avaliar alternativas | Por que esta abordagem é adequada? |
| Proteger contratos | Quais comportamentos precisam continuar iguais? |
| Analisar riscos | O que pode falhar durante a mudança? |
| Verificar resultados | Quais evidências sustentam a aprovação? |
| Medir impacto | Houve benefício verificável? |

A revisão humana não precisa dedicar a maior parte do tempo a detalhes que ferramentas automáticas podem verificar. Ela deve concentrar atenção nas decisões, nos riscos e nas exceções.

Isso exige conhecimento técnico. Delegar implementação não implica abandonar a capacidade de ler código, compreender arquitetura ou diagnosticar falhas.

## 27. Modelo de tarefa para uma refatoração assistida por IA

Este modelo complementar deve ser adaptado ao projeto e não tratado como um prompt infalível.

~~~markdown
# Tarefa: refatoração incremental de uma funcionalidade

## Problema
A funcionalidade apresenta dificuldade de manutenção devido
à mistura de responsabilidades.

## Objetivo
Separar responsabilidades sem alterar os contratos existentes.

## Escopo
Modificar somente os módulos identificados e aprovados.
Não alterar regras de negócio, schema ou dependências externas.

## Fase 1 — Investigação
Localizar fluxos, consumidores, regras e testes.
Apresentar evidências, lacunas e hipóteses separadamente.
Não modificar arquivos nesta fase.

## Fase 2 — Planejamento
Propor alternativas, riscos e transformação antes/depois.
Identificar testes necessários e estratégia de recuperação.
Aguardar aprovação do responsável.

## Fase 3 — Execução
Aplicar somente o lote aprovado.
Interromper caso surjam dependências inesperadas.

## Fase 4 — Validação
Executar os testes acordados.
Comparar comportamento, contratos e métricas.
Registrar comandos não executados e justificativas.

## Fase 5 — Entrega
Apresentar o diff, evidências, riscos residuais e próximos passos.
~~~

Observe que a investigação não autoriza a implementação. A aprovação de um plano também não autoriza alterações adicionais fora dele.

## 28. Laboratório prático: modernizar um módulo legado

O exercício propõe aplicar os conceitos a um projeto de estudo, sem depender de qualquer sistema empresarial da palestra.

### Cenário

Uma aplicação Java possui um serviço de pedidos que:

- valida dados do cliente;
- calcula descontos;
- grava pedidos no banco;
- envia notificações;
- retorna uma resposta a uma aplicação consumidora.

A equipe recebe defeitos recorrentes porque parte do comportamento está concentrada em um método de difícil manutenção.

### Etapa 1 — Diagnóstico somente leitura

Solicite ao agente o mapeamento dos métodos, dependências e regras, apresentando caminhos e referências de código.

Registre as dúvidas que precisam de confirmação humana.

### Etapa 2 — Linha de base

Execute os testes existentes em ambiente autorizado. Adicione testes de caracterização para descontos, valores inválidos, persistência, notificações e erros, conforme os contratos confirmados.

### Etapa 3 — Plano

Compare extrair métodos com separar classes, identificando a opção menos arriscada capaz de resolver o problema.

Documente o comportamento que deve ser preservado.

### Etapa 4 — Implementação incremental

Implemente uma mudança por vez. Não aprove uma alteração que misture refatoração estrutural com mudança de regra de negócio sem autorização explícita.

### Etapa 5 — Revisão e medição

Compare resultados, verifique o diff, registre as limitações e observe se a alteração facilitou testar ou compreender a funcionalidade.

O produto final do laboratório é um conjunto de mudanças verificáveis, acompanhado de um plano e evidências.

## 29. Questões de revisão

**1. Qual é a principal diferença entre refatoração e migração?**

A refatoração busca melhorar a estrutura interna preservando comportamentos acordados. A migração transfere elementos para outra implementação, versão ou ambiente, podendo exigir alterações de compatibilidade.

**2. Code smells provam que o código está incorreto?**

Não. São sinais que ajudam a identificar pontos de investigação e possíveis oportunidades de melhoria.

**3. Por que criar testes de caracterização antes da alteração?**

Para registrar comportamentos existentes e aumentar a capacidade de detectar regressões durante a transformação.

**4. Qual é a função da engenharia de contexto?**

Selecionar e disponibilizar informações relevantes para que o agente tome decisões fundamentadas dentro do escopo.

**5. O que é harness engineering no contexto deste estudo?**

A organização do ambiente de trabalho, instruções, ferramentas, permissões e mecanismos de verificação que apoiam e controlam a atuação dos agentes.

**6. Por que evitar migrações muito amplas em um único pull request?**

Porque a revisão, a identificação de regressões e a recuperação podem se tornar mais difíceis.

**7. Um componente sem referências em um repositório pode ser excluído automaticamente?**

Não. Ele pode ser utilizado por outros repositórios, configuração, reflexão ou consumidores externos.

**8. O build aprovado comprova que a migração preservou o comportamento?**

Não. São necessários testes e verificações coerentes com os contratos e requisitos.

**9. Como demonstrar uma melhoria de desempenho?**

Definindo métricas, registrando uma linha de base e comparando resultados sob condições equivalentes.

**10. Quem deve assumir a responsabilidade pela alteração produzida por um agente?**

Os profissionais responsáveis pela decisão, revisão e autorização da alteração, dentro dos mecanismos de governança do projeto.

## 30. Checklist de refatoração de software com IA

- [ ] O problema e o benefício esperado estão definidos.
- [ ] O escopo e as exclusões foram aprovados.
- [ ] As dependências e os consumidores relevantes foram identificados.
- [ ] As regras de negócio foram confirmadas.
- [ ] Os comportamentos que devem permanecer estão registrados.
- [ ] As ambiguidades foram encaminhadas para decisão humana.
- [ ] A documentação e as versões das bibliotecas estão acessíveis.
- [ ] Os testes de referência foram executados.
- [ ] Existem critérios de aceitação verificáveis.
- [ ] A estratégia foi dividida em lotes revisáveis.
- [ ] As permissões do agente estão limitadas.
- [ ] A implementação respeita o plano aprovado.
- [ ] As verificações automáticas foram executadas e seus resultados registrados.
- [ ] Os contratos externos foram preservados.
- [ ] Diferenças visuais e de acessibilidade foram avaliadas quando aplicáveis.
- [ ] As métricas de antes e depois são comparáveis.
- [ ] As evidências e os riscos residuais estão documentados.
- [ ] A revisão humana foi concluída.
- [ ] Existe uma estratégia de recuperação proporcional ao risco.

## 31. Conclusão: inteligência artificial amplifica a engenharia

A inteligência artificial permite mapear dependências, compreender padrões, propor estratégias e executar transformações que anteriormente demandavam muito esforço manual.

Mas a mesma capacidade de modificar um sistema em escala pode reproduzir interpretações incorretas em centenas de arquivos.

A evolução segura depende de fundamentos conhecidos: separação de responsabilidades, testes, documentação, mudanças incrementais, mecanismos de verificação e análise de impacto.

O diferencial do profissional deixa de estar apenas na velocidade de escrita do código e passa a incluir sua capacidade de delimitar problemas, compreender os efeitos de uma decisão e verificar o trabalho realizado.

A proposta de uma Refatoração 2.0 não é abandonar a engenharia de software. É utilizar as ferramentas de inteligência artificial para executar suas boas práticas em uma escala maior.

**Ideia para guardar:** antes de delegar uma transformação a um agente, determine o que deve mudar, o que deve permanecer e quais evidências serão necessárias para aceitar o resultado.

## Fonte da palestra e nota editorial

**Palestra:** Refatoração 2.0: Como a IA está Transformando a Evolução de Software.

**Palestrante:** Camila Tigre.

**Contexto:** UNIPDS — Arquitetura de Software.

**Data informada no material:** 18 de dezembro de 2026.

**Duração aproximada da transcrição:** 1h22min43s.

### Momentos centrais da gravação

| Intervalo aproximado | Conteúdo |
|---|---|
| 00:00–06:29 | Apresentação, custo de geração de código e objetivos |
| 06:30–14:37 | Acoplamento, comportamentos, refatoração e mudanças seguras |
| 14:38–20:17 | Técnicas de refatoração e code smells |
| 20:18–28:42 | IA como apoio ao mapeamento, planejamento e validação |
| 28:54–41:27 | Contexto, prompt, harness, escopo e responsabilidade humana |
| 41:28–47:13 | Delegação de tarefas e exemplos de mercado |
| 47:14–58:48 | Experiência de migração de design system |
| 58:49–01:01:43 | Conclusão |
| 01:02:00–01:13:59 | Perguntas sobre ferramentas, modelos e contexto |
| 01:14:08–01:22:43 | Medição de impacto, padrões de engenharia e diagnóstico de pipelines |

### Leituras complementares sugeridas

- Martin Fowler — *Refactoring: Improving the Design of Existing Code*.
- Michael Feathers — *Working Effectively with Legacy Code*.
- [Arquitetura de Software com IA: Decisões, Agentes e Lições do Projeto Logflix](arquitetura-de-software-com-ia-estudo-de-caso-logflix.md) — estudo complementar deste repositório.

*Nota editorial: o artigo foi redigido a partir do texto fornecido pelo leitor, que contém uma transcrição automática sujeita a erros de reconhecimento. Termos técnicos foram normalizados quando identificáveis. Não foram publicados a transcrição integral, informações confidenciais, links de acesso não disponibilizados, código empresarial ou números de casos de mercado cuja interpretação não pôde ser confirmada. Os exemplos Java e JSX, os modelos de trabalho, as métricas hipotéticas e os exercícios são complementos didáticos; não representam implementações auditadas ou resultados reais da palestra. As referências bibliográficas sugeridas são complementares, não fontes utilizadas para verificar os casos empresariais.*

**Metadescrição:** Aprenda a refatorar e modernizar sistemas legados com IA, planejamento incremental, engenharia de contexto, testes, métricas e revisão humana.

**Tags:** Arquitetura de Software, Inteligência Artificial, Refatoração, Engenharia de Software, Sistemas Legados, Modernização de Software, Agentes de IA, Testes de Software, Design System, DevOps, Qualidade de Código.
