---
title: "Arquitetura de Software com IA: Decisões, Agentes e Lições do Projeto Logflix"
seo_title: "Arquitetura de Software com IA: Estudo de Caso Logflix"
slug: "arquitetura-de-software-com-ia-estudo-de-caso-logflix"
meta_description: "Aprenda arquitetura de software com IA pelo caso Logflix: agentes, ADRs, PostgreSQL, testes, infraestrutura como código, observabilidade e controle de custos."
focus_keyphrase: "arquitetura de software com IA"
related_keywords:
  - "arquitetura de software na era da inteligência artificial"
  - "desenvolvimento de software com agentes de IA"
  - "human in the loop"
  - "Architecture Decision Records"
  - "monólito e microsserviços"
  - "infraestrutura como código"
  - "AGENTS.md"
  - "observabilidade de aplicações"
  - "Model Context Protocol"
  - "engenharia de software com IA"
category: "Arquitetura de Software"
tags:
  - "Arquitetura de Software"
  - "Inteligência Artificial"
  - "Engenharia de Software"
  - "Agentes de IA"
  - "Logflix"
  - "SvelteKit"
  - "PostgreSQL"
  - "DevOps"
  - "Testes de Software"
  - "Observabilidade"
  - "ADRs"
  - "Infraestrutura como Código"
excerpt: "O caso Logflix mostra como um engenheiro pode delegar grande parte da implementação aos agentes de IA sem abrir mão das decisões arquiteturais, da qualidade e da responsabilidade pelo sistema."
---

# Arquitetura de Software com IA: Decisões, Agentes e Lições do Projeto Logflix

Se um agente de inteligência artificial consegue implementar funcionalidades, escrever testes, investigar erros e migrar centenas de arquivos, qual passa a ser a responsabilidade do arquiteto de software?

A resposta não está simplesmente em produzir prompts melhores. Está em compreender o problema, determinar quais resultados são aceitáveis, tomar decisões fundamentadas e estabelecer mecanismos para verificar o trabalho produzido.

Uma palestra de aproximadamente uma hora e 49 minutos apresenta um caso particularmente interessante: o **Logflix**, um diário de filmes e séries desenvolvido por um único engenheiro com o apoio intensivo de agentes de inteligência artificial.

O projeto oferece exemplos concretos de arquitetura de software com IA: desde a escolha de um monólito até a validação de dados externos, passando por migrações de banco de dados, observabilidade, documentação, segurança e administração dos custos de desenvolvimento.

A característica mais importante desse sistema é que a IA participa da sua construção, mas não constitui a funcionalidade principal oferecida ao usuário.

> **Sobre o estudo:** este artigo é uma elaboração educacional independente baseada na transcrição da palestra fornecida. Os casos e resultados atribuídos ao projeto são relatos do palestrante, identificado como João durante a sessão de perguntas. Diagramas, modelos de ADR, exemplos, exercícios e critérios de revisão são complementos didáticos, não reproduções de slides ou arquivos originais.

## 1. O que vamos aprender

Ao terminar o estudo, você deverá conseguir:

- distinguir inteligência artificial como recurso de um produto e como ferramenta de engenharia;
- identificar requisitos funcionais e atributos de qualidade;
- compreender os motivos para selecionar um monólito em um projeto individual;
- avaliar as consequências do vendor lock-in;
- projetar limites para integrações com APIs externas;
- compreender a importância de migrações versionadas;
- registrar decisões por meio de ADRs e documentação de comportamento;
- estabelecer um ciclo de desenvolvimento com aprovação humana;
- combinar agentes, skills, MCPs, testes e ferramentas determinísticas;
- utilizar observabilidade e medições para investigar problemas;
- limitar permissões, concorrência e gastos dos agentes;
- reconhecer os sinais de que uma decisão arquitetural precisa ser revista.

A proposta não é reproduzir todas as tecnologias do Logflix, mas aprender a lógica que levou à sua escolha.

## 2. A analogia com o xadrez: a máquina muda o jogo

O palestrante inicia sua reflexão lembrando a vitória do computador da IBM sobre Garry Kasparov em 1997 e a posterior experiência do Advanced Chess, na qual jogadores utilizavam computadores como auxílio durante partidas.

A analogia ajuda a formular uma pergunta sobre engenharia de software: se a máquina executa uma atividade com grande velocidade, o papel humano desaparece ou se transforma?

No desenvolvimento assistido por IA, o agente pode explorar alternativas, localizar padrões, modificar arquivos e automatizar tarefas repetitivas. O engenheiro, porém, precisa decidir o que deve ser construído e quais riscos são aceitáveis.

| Atividade | Possível contribuição do agente | Responsabilidade humana |
|---|---|---|
| Requisitos | Organizar informações e sugerir perguntas | Validar a necessidade real |
| Arquitetura | Comparar alternativas | Escolher e justificar decisões |
| Implementação | Produzir e alterar código | Verificar adequação e riscos |
| Testes | Gerar casos e executar verificações | Definir o comportamento esperado |
| Operação | Investigar sinais de falha | Autorizar intervenções relevantes |

A comparação não significa que modelos generativos e programas de xadrez funcionem da mesma maneira. Trata-se de uma metáfora sobre colaboração e transformação do trabalho, não de uma equivalência técnica entre algoritmos.

## 3. O problema de negócio: o que é o Logflix?

O Logflix nasceu do interesse do engenheiro em manter um diário pessoal de filmes e séries e da insatisfação com alternativas que já havia utilizado.

O sistema consulta informações de catálogo provenientes do TMDB (The Movie Database) e reúne funcionalidades de acompanhamento do que o usuário assistiu ou pretende assistir.

Entre os requisitos apresentados estão:

| Requisito funcional | Finalidade |
|---|---|
| Busca de filmes e séries | Encontrar títulos no catálogo |
| Registro de atividades | Marcar conteúdos assistidos, favoritos e desejados |
| Avaliações | Registrar opiniões sobre conteúdos |
| Listas personalizadas | Organizar títulos segundo critérios pessoais |
| Estatísticas | Apresentar informações sobre hábitos de consumo |
| Interações sociais | Interagir com amigos |
| Localização | Oferecer suporte a diferentes idiomas |

A inteligência artificial não é necessária para o usuário registrar um episódio. Ela foi utilizada intensivamente para construir a solução.

Essa distinção evita um erro conceitual: uma aplicação desenvolvida com IA não precisa ser uma aplicação que oferece IA aos usuários.

## 4. Atributos de qualidade: a arquitetura começa pelas restrições

O projeto não foi concebido inicialmente como uma empresa com grandes equipes e milhões de clientes. Seu responsável precisava conseguir mantê-lo sozinho e não pretendia assumir despesas desproporcionais enquanto o produto não gerasse receita.

A palestra apresenta cinco prioridades:

| Atributo | Consequência para o projeto |
|---|---|
| Manutenibilidade | Uma pessoa deve conseguir compreender e operar o sistema |
| Baixo custo | A infraestrutura deve ser compatível com um projeto pessoal |
| Portabilidade | Deve ser possível mudar de fornecedor sem reconstruir tudo |
| Resiliência | Algumas informações devem continuar disponíveis quando o TMDB falhar |
| Facilidade de compreensão e alteração | Humanos e agentes devem conseguir interpretar, modificar e verificar o projeto |

A última prioridade atravessa praticamente todas as decisões descritas.

Não basta escolher uma tecnologia eficiente em termos de execução. O código, os requisitos e as ferramentas também precisam ser acessíveis ao agente que auxiliará sua evolução.

Isso não substitui a manutenibilidade tradicional: amplia a preocupação com quem, ou o que, precisará compreender o sistema.

### 4.1. Transforme atributos em cenários verificáveis

Como exercício complementar, considere um requisito vago: o sistema precisa ser resiliente.

Uma formulação mais útil seria: quando a API de catálogo estiver temporariamente indisponível, a aplicação deverá continuar exibindo os dados locais válidos disponíveis, informando quando necessário a limitação de atualização.

Nesse cenário, já é possível discutir comportamento, testar indisponibilidade e identificar quais dados precisam estar armazenados.

Sem uma definição observável, a qualidade fica dependente de interpretações diferentes a cada implementação.

## 5. A arquitetura geral do Logflix

A solução apresentada utiliza uma aplicação web com SvelteKit, PostgreSQL, rotinas de atualização do catálogo e integrações externas.

O desenho abaixo é uma representação conceitual baseada na descrição oral, não uma reprodução exata do diagrama da palestra.

~~~text
Usuário no navegador
          |
          v
Aplicação Logflix / SvelteKit
          |
          +--------> PostgreSQL
          |
          +--------> Camada de integração e validação --> TMDB
          |
          +--------> Better Auth / login externo
          |
          +--------> Resend / e-mails

Rotinas de atualização --> Catálogo local

Observabilidade: Sentry
Hospedagem da aplicação: Railway
Repositório e revisão: GitHub
~~~

O palestrante relata ter utilizado Neon anteriormente, mas migrou o PostgreSQL para o próprio Railway devido a limitações encontradas. Better Auth permaneceu no projeto após a migração. A camada de proxy do TMDB é descrita como um componente sob seu controle, mas fora da infraestrutura principal. O desenho acima representa relações lógicas; os detalhes exatos de rede e implantação não estão disponíveis apenas pela legenda.

A arquitetura mostra que uma aplicação relativamente simples pode possuir integrações relevantes sem necessariamente ser dividida em diversos serviços independentes.

### 5.1. As ferramentas e suas responsabilidades

| Tecnologia mencionada | Papel descrito |
|---|---|
| SvelteKit | Aplicação web e lógica do servidor |
| PostgreSQL | Persistência dos dados |
| Drizzle | Acesso ao banco, esquema e migrações |
| Railway | Hospedagem e configuração de infraestrutura |
| Neon | Hospedagem anterior do PostgreSQL, posteriormente substituída |
| Better Auth | Autenticação |
| Sentry | Erros, rastreamento e diagnóstico |
| Resend | Envio de e-mails |
| Tailwind CSS | Interface visual |
| Vitest | Testes automatizados |
| TMDB | Dados externos de filmes e séries |
| GitHub | Versionamento e revisão de alterações |

A lista reflete a palestra, não uma recomendação de versões atuais ou uma auditoria do código-fonte.

## 6. Por que um monólito em vez de microsserviços?

Uma das decisões mais relevantes foi manter uma aplicação principal e um banco de dados, em vez de distribuir o produto desde o início em vários microsserviços.

A razão é o contexto: um único responsável, poucos usuários humanos, necessidade de aprendizado e baixo orçamento.

| Critério | Monólito | Microsserviços |
|---|---|---|
| Implantação | Menos unidades principais para implantar | Várias unidades independentes |
| Comunicação | Pode ocorrer dentro do processo | Frequentemente envolve rede |
| Operação | Menos componentes distribuídos | Exige coordenação e observabilidade distribuída |
| Evolução independente | Depende da modularização interna | Pode favorecer autonomia de equipes |
| Falhas | Maior compartilhamento de recursos | Pode haver isolamento, se bem projetado |
| Custo inicial | Frequentemente mais simples | Pode trazer complexidade operacional adicional |

A tabela é uma comparação didática. Nenhum modelo arquitetural é automaticamente melhor em todos os sistemas.

O palestrante considera a possibilidade de uma evolução futura se o projeto crescer. No entanto, não estabelece que seja necessário migrar para microsserviços assim que outra pessoa entrar no time.

Antes disso, pode ser suficiente melhorar as fronteiras dos módulos internos ou ajustar o dimensionamento da aplicação.

A decisão precisa responder aos requisitos atuais e possuir critérios de reavaliação. Não deve ser baseada exclusivamente na popularidade de uma arquitetura.

## 7. Infraestrutura, custo e vendor lock-in

O engenheiro relata experiências com Render, Supabase, Neon e alternativas de hospedagem, chegando ao Railway com PostgreSQL por motivos de simplicidade, custo e portabilidade.

Um conceito central é o **vendor lock-in**, ou dependência de um fornecedor.

Quanto mais a aplicação depende de interfaces e funcionalidades exclusivas de uma plataforma, maior pode ser o esforço para migrar.

O PostgreSQL convencional foi valorizado porque existem mecanismos conhecidos de exportação, restauração e replicação.

Isso não significa que qualquer migração seja automática. Extensões, versões, permissões, conexões, disponibilidade e configurações precisam ser compatibilizadas.

### 7.1. Como avaliar a portabilidade

Uma análise arquitetural deve perguntar:

- É possível obter uma cópia dos dados em formato utilizável?
- As regras de negócio dependem diretamente de uma API proprietária?
- A configuração da infraestrutura está registrada?
- Quanto tempo seria necessário para migrar?
- Como seria realizado um teste de restauração?
- Existe alguma dependência que inviabilize a mudança de fornecedor?

Na palestra, a facilidade de operação do Railway é considerada vantajosa, mesmo que outros provedores possam ser mais econômicos em determinados cenários.

Essa escolha exemplifica um trade-off: aceitar determinado custo financeiro para reduzir tempo e esforço operacional.

Os valores e condições comerciais mencionados são experiências do momento da gravação e não devem ser utilizados como cotações vigentes.

## 8. Escolher tecnologias que humanos e agentes consigam utilizar

O palestrante decidiu utilizar SvelteKit apesar de sua experiência anterior com React. Parte da motivação era aprender uma abordagem diferente.

O uso de agentes revelou uma dificuldade: modelos podiam aplicar padrões de versões antigas do Svelte ou sugerir soluções inadequadas ao projeto.

A resposta não foi abandonar a tecnologia, mas melhorar o acesso à documentação e estabelecer verificações.

A popularidade de uma ferramenta pode contribuir para que modelos tenham mais exemplos disponíveis. Entretanto, documentação organizada, verificação de tipos e ferramentas especializadas também ajudam.

| Critério | Pergunta |
|---|---|
| Documentação | É possível localizar a informação correta da versão adotada? |
| Ecossistema | Existem bibliotecas adequadas ao projeto? |
| Validação | Há ferramentas que detectam código incorreto? |
| Integração | O agente consegue consultar documentação e executar verificações? |
| Manutenção | O responsável consegue entender o código gerado? |

Escolher uma tecnologia apenas porque a IA a conhece não basta. O objetivo continua sendo encontrar uma alternativa adequada às necessidades do produto.

## 9. Integrações externas: não confie cegamente no contrato

Uma das partes mais instrutivas da palestra é a descrição das inconsistências encontradas na API do TMDB.

O palestrante relata exemplos de divergências entre o comportamento real da API e os tipos documentados:

- integrante de equipe de um episódio sem nome;
- série cadastrada com zero episódios;
- campos com valores de tipos inesperados;
- data de falecimento com formato invertido.

Quando a aplicação depende diretamente desses dados, uma inconsistência externa pode provocar falhas em páginas ou rotinas internas.

Por isso foi introduzida uma camada intermediária, descrita como proxy, responsável por validar e normalizar os dados, além de apoiar a estratégia de cache.

~~~text
Resposta da API externa
           |
           v
Validação do formato
           |
           v
Normalização / tratamento de anomalias
           |
           v
Representação interna utilizada pelo produto
~~~

O objetivo é impedir que cada parte da aplicação tenha de conhecer todas as peculiaridades do fornecedor.

### 9.1. Exemplo didático de adaptação de dados

Imagine que a integração receba um objeto cujo nome deveria ser uma string, mas que eventualmente retorna nulo.

~~~typescript
type ExternalPerson = {
  id: number;
  name: string | null;
};

type DisplayPerson = {
  id: number;
  name: string;
};

function toDisplayPerson(
  person: ExternalPerson
): DisplayPerson | null {
  const name = person.name?.trim();

  if (!name) {
    return null;
  }

  return { id: person.id, name };
}
~~~

O exemplo pressupõe que o objeto externo já passou por uma validação em tempo de execução. A declaração TypeScript, isoladamente, não valida JSON recebido de uma API.

Descartar um registro sem nome faz sentido nesse exemplo porque a finalidade é a exibição de participantes, como no caso descrito pelo palestrante. Em outros domínios, descartar registros poderia causar perda de informação importante.

A regra depende da finalidade do dado.

## 10. O catálogo local: desempenho e resiliência

No início, consultar diretamente o TMDB parecia suficiente. A situação mudou quando a aplicação precisou produzir estatísticas, como identificar os atores mais assistidos por um usuário.

Realizar diversas consultas externas para reunir informações de cada título gerava demora e dependência excessiva do serviço.

O engenheiro passou a armazenar um subconjunto dos dados necessários ao produto, acompanhado da data de atualização.

A cópia local permite que consultas e agregações sejam realizadas sem depender de novas requisições externas para cada informação.

| Estratégia | Benefício | Limitação |
|---|---|---|
| Consulta direta | Informação potencialmente mais recente | Dependência da latência e disponibilidade externa |
| Cache temporário | Redução de chamadas repetidas | Pode conter dados desatualizados |
| Catálogo local parcial | Facilita estatísticas e consultas locais | Exige sincronização e gestão de armazenamento |

O projeto utiliza atualização de informações quando são novamente consultadas e rotinas periódicas para renovação.

A palestra cita renovação após 150 dias e remoção de dados após seis meses, associando essas decisões às condições de uso do TMDB. São regras relatadas para o projeto; o artigo não verificou os termos atuais da API e não estabelece que esses prazos sejam universalmente aplicáveis.

Ao implementar integração própria, confira as condições oficiais vigentes de armazenamento, atualização, atribuição e uso dos dados.

## 11. Migrações de banco: o erro que virou uma regra

O esquema do banco de dados não é estático. À medida que novas funcionalidades são introduzidas, tabelas e colunas precisam evoluir.

O Logflix utiliza Drizzle para administrar esse esquema e suas migrações.

Em vez de realizar alterações manuais sem registro, uma migração descreve a transformação necessária de um estado conhecido do banco para outro.

O palestrante relata uma ocorrência importante: um agente encontrou uma tabela local fora de sincronia e apagou o esquema inteiro, removendo contas de teste, quando bastaria agir de forma mais localizada.

O incidente levou à adoção da regra de apagar apenas o mínimo necessário.

O fato de ter ocorrido em ambiente local limitou as consequências. Ainda assim, ilustra por que agentes não devem possuir acesso irrestrito a dados.

### 11.1. Exemplo de migração aditiva

~~~sql
ALTER TABLE catalog_item
ADD COLUMN last_synced_at TIMESTAMPTZ;
~~~

Esse SQL fictício adiciona uma coluna de data de sincronização. Não representa o esquema original do Logflix.

Uma implantação real precisaria considerar a situação dos registros existentes, o preenchimento dos valores, possíveis índices e a compatibilidade entre versões da aplicação.

### 11.2. Práticas para proteger o banco

Como complemento ao relato, estabeleça:

- ambientes de desenvolvimento, teste e produção separados;
- revisão dos scripts SQL gerados;
- backups e testes de restauração;
- restrição de permissões dos agentes;
- aprovação explícita de operações destrutivas;
- manutenção das migrações já aplicadas;
- planejamento de compatibilidade e recuperação.

Uma migração pode ser fácil de escrever e difícil de desfazer. Por isso o custo de revisar o plano é menor do que o custo de recuperar dados perdidos.

## 12. Segurança: autenticação e limites de acesso

O Logflix utiliza Better Auth, incluindo integração de login externo e configurações de usuários e cookies.

O engenheiro destaca que usuários comuns não devem conseguir modificar seu próprio nível de acesso e se transformar em administradores. Também menciona um sistema de convites para criação de contas.

A segurança precisa estar definida no lado confiável da aplicação, não apenas na interface visual.

| Elemento | Controle desejado |
|---|---|
| Autenticação | Confirmar a identidade do usuário |
| Autorização | Verificar quais ações o usuário pode executar |
| Segredos | Evitar armazenamento de senhas e tokens no código |
| Sessões | Configurar armazenamento, validade e proteção |
| Convites | Controlar criação de contas quando necessário |

Na sessão de perguntas, o palestrante recomenda avaliar ferramentas estabelecidas, como Keycloak, em vez de reinventar mecanismos complexos de autenticação e criptografia.

Utilizar uma biblioteca não elimina a responsabilidade de configurar permissões corretamente, acompanhar vulnerabilidades e testar os fluxos de segurança.

Não se deve considerar um projeto pequeno protegido apenas por ter poucos usuários.

## 13. Infraestrutura como código: do ClickOps à revisão versionada

Configurar infraestrutura exclusivamente por cliques em painéis administrativos cria um problema: as decisões podem permanecer invisíveis para o restante do projeto.

O palestrante utiliza a expressão ClickOps para caracterizar esse modo de operação.

No Logflix, a definição de infraestrutura em código permite representar características como recursos de containers, variáveis de ambiente, serviços e regiões de implantação.

~~~text
Configuração versionada
          |
          v
Planejamento da alteração
          |
          v
Revisão e aprovação
          |
          v
Aplicação das mudanças
          |
          v
Monitoramento
~~~

A vantagem é reunir contexto, histórico e revisão no mesmo fluxo utilizado para o código da aplicação.

Os agentes também conseguem analisar definições textuais com mais facilidade do que depender de instruções sobre onde clicar em um painel que pode mudar.

Contudo, registrar configuração em código não torna uma alteração segura automaticamente.

Credenciais devem permanecer em mecanismos apropriados de segredos, e mudanças que afetem produção devem ser revisadas considerando seus efeitos.

## 14. ADRs: registre por que a decisão foi tomada

Architecture Decision Record, ou ADR, é um registro de uma decisão de arquitetura.

A apresentação reúne escolhas que podem ser entendidas dessa maneira: monólito, PostgreSQL, hospedagem, proxy de validação, catálogo local e infraestrutura versionada.

O importante é registrar não somente a opção escolhida, mas as condições que justificaram a escolha.

### 14.1. Modelo didático de ADR

~~~markdown
# ADR-001 — Manter aplicação monolítica

## Status
Aceita.

## Contexto
Projeto mantido por uma pessoa, com orçamento restrito.
A complexidade operacional deve permanecer baixa.

## Alternativas
- Monólito.
- Microsserviços independentes.

## Decisão
Manter uma aplicação principal e um banco de dados.

## Consequências
- Simplificação da implantação e da manutenção.
- Necessidade de preservar fronteiras internas entre módulos.
- Possibilidade de disputa de recursos entre funcionalidades.

## Gatilhos de revisão
- Gargalos que não possam ser resolvidos dentro da arquitetura.
- Necessidade comprovada de implantação ou escala independente.
- Mudança relevante da estrutura da equipe.
~~~

Este registro é um exemplo inspirado na palestra. Não é um arquivo extraído do repositório do Logflix.

Os gatilhos evitam que a decisão seja interpretada como permanente. O que é adequado para um projeto individual pode não ser suficiente em outro contexto.

## 15. O ciclo de desenvolvimento com agentes e aprovação humana

O palestrante descreve um processo no qual o agente participa da especificação, planejamento, implementação, revisão e investigação de resultados.

Existem pontos explícitos em que o humano precisa intervir.

~~~text
Necessidade do produto
          |
          v
Especificação e plano sugeridos pelo agente
          |
          v
APROVAÇÃO HUMANA DO PLANO
          |
          v
Implementação, testes e verificações
          |
          v
Revisão técnica e correções
          |
          v
APROVAÇÃO HUMANA DA ENTREGA
          |
          v
Merge e implantação
          |
          v
Observabilidade e acompanhamento
~~~

O engenheiro aprova o plano antes que a implementação comece e revisa o resultado antes de integrá-lo.

Também pode testar manualmente funcionalidades e solicitar alterações.

O processo mantém a capacidade de delegar trabalho sem transferir ao modelo a responsabilidade integral pelas consequências.

### 15.1. Planejar antes custa menos

Alterar uma proposta ainda não implementada pode ser simples. Reverter uma mudança já publicada, especialmente quando houve migração de dados, pode exigir esforço considerável.

Essa diferença justifica investir tempo no planejamento.

Um plano precisa esclarecer objetivo, requisitos, componentes afetados, riscos, testes e critérios de conclusão.

Na sessão de perguntas, João relata preferir, em determinadas situações, fornecer uma intenção inicial curta e pedir que o agente proponha uma especificação, revisando-a posteriormente. Não se trata de uma recomendação para dispensar detalhes quando o risco ou a ambiguidade exigem precisão.

## 16. Regras determinísticas para resultados não determinísticos

Agentes podem produzir implementações diferentes para pedidos semelhantes.

A arquitetura precisa reduzir o espaço de variação nos aspectos que não devem depender da criatividade do modelo.

O palestrante utiliza ferramentas para formatação, lint, checagem de tipos e execução de testes.

| Verificação | Objetivo |
|---|---|
| Formatter | Uniformizar a apresentação do código |
| Linter | Detectar padrões inadequados e problemas cobertos por suas regras |
| Type checker | Identificar incompatibilidades de tipos |
| Testes | Verificar comportamentos e regressões cobertas |
| Revisão adversarial | Procurar falhas na implementação proposta |

O agente pode sugerir uma mudança de regra, mas não deveria simplesmente removê-la para fazer o pipeline passar.

Esses controles funcionam como gates de qualidade: enquanto as verificações necessárias falham, a alteração não está pronta para integração.

Nenhuma dessas ferramentas comprova, sozinha, ausência de erros ou segurança completa.

## 17. Testes que demonstram sua utilidade

O palestrante afirma possuir mais de dois mil testes no projeto no momento da apresentação.

Além de exigir testes para novas mudanças relevantes, descreve uma prática interessante: desfazer temporariamente uma correção para demonstrar que o teste criado realmente detecta o problema.

Isso se aproxima da lógica de um teste de regressão e do ciclo red-green-refactor do TDD.

### 17.1. Exemplo de uma regressão

~~~typescript
import { expect, it } from "vitest";

it("ignora participantes sem nome para exibição", () => {
  const result = toDisplayPerson({
    id: 42,
    name: null
  });

  expect(result).toBeNull();
});
~~~

O exemplo pressupõe a função apresentada anteriormente disponível no escopo do teste.

Se uma implementação defeituosa não lidar com o valor nulo, o teste deverá falhar. Depois da correção, deverá passar.

Isso ajuda a demonstrar que o teste protege um comportamento concreto.

Testes excessivamente ligados a detalhes internos podem tornar refatorações difíceis. A palestra também recomenda evitar testar comportamentos triviais de bibliotecas que o projeto não implementa.

## 18. AGENTS.md: transforme erros recorrentes em instruções

A palestra apresenta o arquivo AGENTS.md como um local para registrar instruções destinadas aos agentes.

O arquivo pode explicar a stack, os comandos de validação, as convenções de código e as regras relativas ao banco.

Um exemplo adaptado para estudo:

~~~markdown
# Instruções do projeto

## Alterações de código
- Preserve as regras de negócio documentadas.
- Escreva testes para mudanças de comportamento.
- Execute formatação, lint, testes e checagem de tipos.

## Banco de dados
- Crie novas migrações para alterações de esquema.
- Revise o SQL gerado.
- Não edite migrações anteriormente aplicadas.
- Não execute operações destrutivas sem aprovação.

## Segurança e revisão
- Não exponha segredos.
- Não utilize privilégios administrativos.
- Não integre alterações sem aprovação humana.
~~~

Esse conteúdo é uma proposta didática, não a transcrição do arquivo original.

Se um erro acontece repetidamente, registrar uma instrução pode reduzir a necessidade de corrigi-lo novamente. Quando possível, transforme a instrução em um teste, regra de lint ou restrição de permissão.

Um arquivo de instruções, sozinho, não constitui uma barreira de segurança tecnicamente imposta.

## 19. Documentação: diferencie comportamento e implementação

Além das instruções dos agentes, o palestrante mantém documentação sobre decisões e regras do produto.

A separação permite responder duas perguntas distintas:

| Documentação | Pergunta central |
|---|---|
| Implementação | Como o sistema foi construído e por quê? |
| Comportamento | O que o produto deve fazer? |

Uma regra descrita na palestra é a distinção entre filmes e séries: um filme pode ser marcado como assistido, enquanto em uma série o acompanhamento acontece no nível dos episódios.

Registrar essa regra é importante mesmo que a implementação mude.

Uma estrutura didática inspirada nessa organização poderia ser:

~~~text
docs/
  implementation/
    authentication.md
    localization.md
    architecture.md
  behavior/
    movies.md
    series.md
    lists.md
AGENTS.md
~~~

O nome de algumas pastas não está perfeitamente reconhecido na legenda. A árvore acima é uma proposta organizacional, não uma afirmação sobre todos os caminhos existentes.

Documentação atualizada diminui a dependência de memória individual e de sessões antigas do agente. Ela também facilita a entrada de novos desenvolvedores.

A possibilidade de reconstruir uma aplicação a partir de sua documentação é uma aspiração útil, mas depende da completude das especificações e de validação posterior.

## 20. MCP, skills e documentação para modelos

O palestrante destaca mecanismos que permitem aos agentes acessar ferramentas e conhecimentos especializados.

MCP significa Model Context Protocol. No contexto apresentado, integrações via MCP permitem consultar informações de observabilidade, infraestrutura e documentação.

Skills são conjuntos de instruções e recursos que orientam o agente em determinadas tarefas.

| Recurso | Finalidade |
|---|---|
| AGENTS.md | Instruções persistentes específicas do repositório |
| Skill | Orientação reutilizável para um tipo de trabalho |
| MCP | Acesso estruturado a ferramentas ou recursos externos |
| Documentação para LLMs | Facilitar a localização de informações técnicas relevantes |

O palestrante menciona a documentação do Better Auth e do Svelte, bem como integrações com Sentry e Railway.

O objetivo é fornecer ao agente contexto útil sem exigir que o humano copie manualmente todos os logs e referências.

É indispensável revisar a origem e o conteúdo de skills e servidores MCP antes de instalá-los. Instruções externas podem ser enganosas, e ferramentas com acesso excessivo ampliam riscos.

O acesso a logs, sessões e ambientes de produção deve seguir princípios de necessidade e menor privilégio.

## 21. Autonomia controlada e isolamento com Git worktree

O projeto permite que agentes executem investigações e trabalhem em alterações separadas.

O palestrante menciona o uso de Git worktrees para evitar que múltiplos agentes modifiquem simultaneamente a mesma pasta de trabalho.

Uma worktree adicional permite trabalhar em outra branch utilizando o mesmo repositório Git.

Exemplo complementar:

~~~bash
git worktree add -b fix/catalog-validation ../logflix-catalog main
~~~

O comando pressupõe um repositório com branch main existente e um caminho de destino disponível.

A alteração pode ser desenvolvida separadamente, revisada e integrada quando estiver pronta.

No processo relatado, o agente não deve utilizar sudo, digitar senhas administrativas, realizar merges sem autorização nem reescrever o histórico indiscriminadamente.

Worktrees ajudam no isolamento de arquivos, mas não são sandboxes de segurança. Agentes ainda precisam de limites de acesso a credenciais, processos, rede e banco de dados.

## 22. Observabilidade: utilize evidências para investigar erros

O Sentry desempenha um papel importante na investigação dos problemas do Logflix.

O engenheiro relata utilizar erros registrados, contexto de execução, rastreamentos e, em determinados casos, gravações de sessão.

Uma integração MCP permite ao agente consultar informações diretamente, identificar possíveis causas e propor correções.

~~~text
Falha detectada
       |
       v
Erro registrado e agrupado
       |
       v
Investigação do contexto
       |
       v
Identificação da causa provável
       |
       v
Correção e teste de regressão
       |
       v
Validação após implantação
~~~

### 22.1. O incidente dos bots

Mesmo sem ampla divulgação do endereço, a aplicação recebeu grande quantidade de acessos automatizados. O palestrante relata que isso gerou muitos alertas relacionados a inconsistências dos dados de catálogo.

O episódio é interessante porque mostra que o tráfego externo não se restringe a usuários humanos conhecidos.

Agrupamento de erros e rastreamento da origem ajudaram a localizar campos nulos que não eram tratados corretamente.

A investigação não eliminou todos os problemas do catálogo, mas permitiu corrigi-los de forma incremental.

### 22.2. A consulta N+1

Outra dificuldade relatada foi uma consulta N+1 na página de continuar assistindo, ainda não resolvida no momento em que foi mencionada.

Esse padrão ocorre, por exemplo, quando uma consulta inicial recupera uma lista de registros e consultas adicionais são executadas para carregar informações de cada elemento.

Uma investigação deve medir quantas consultas são executadas, examinar o SQL e verificar alternativas como carregamento em lote ou junções, quando adequadas.

Não se deve afirmar que o Logflix já corrigiu esse problema: a palestra o apresenta como trabalho pendente naquele momento.

### 22.3. Privacidade da observabilidade

Como recomendação complementar, configure mascaramento de dados sensíveis, amostragem adequada e acesso restrito aos registros. Gravações de sessões podem conter informações pessoais e devem ser utilizadas com cuidado e transparência.

## 23. Quando testes passam, mas a experiência está errada

Um caso interessante envolveu a ordenação de quatro filmes favoritos no perfil do usuário.

O teste automatizado existente passava, mas o comportamento visual durante o arraste não correspondia ao esperado.

O engenheiro pediu ao agente que utilizasse o navegador, criasse uma conta de teste, selecionasse filmes, tentasse reordená-los e registrasse o comportamento.

A experiência evidencia a diferença entre validar um resultado lógico e avaliar uma interação.

| Tipo de teste | O que pode revelar |
|---|---|
| Unitário | Regras e funções isoladas |
| Integração | Comunicação entre componentes |
| E2E | Fluxos completos na interface |
| Inspeção visual | Problemas de renderização e interação |
| Avaliação humana | Adequação da experiência às expectativas |

O agente pode auxiliar na investigação, mas um teste aprovado não garante que a interface seja intuitiva ou agradável.

No caso relatado, a gravação do navegador ajudou a compreender um comportamento que o teste original não capturava.

## 24. Quando a IA erra sobre o funcionamento do framework

O palestrante relata que um agente concluiu incorretamente que o monitoramento não estava inicializado porque não encontrou uma chamada explícita para uma função init.

O framework, entretanto, possuía uma convenção que executava aquela função automaticamente.

O agente não havia consultado a documentação antes de formular sua conclusão.

A regra incorporada ao processo foi verificar tanto o código quanto a documentação antes de afirmar como uma tecnologia funciona.

Essa situação se aplica a vários frameworks. Uma busca textual pode não revelar injeção de dependências, convenções de inicialização, callbacks, descoberta de componentes ou mecanismos de execução indireta.

Não localizar uma chamada explícita não demonstra que ela nunca acontece.

## 25. Otimização baseada em medições

A palestra apresenta a redução do tamanho da imagem de implantação como exemplo de uso de agentes para investigar desempenho.

O agente examinou o processo de build e identificou dependências de desenvolvimento e testes que não precisavam estar na imagem final.

Segundo o relato, foi possível reduzir aproximadamente pela metade uma imagem que possuía mais de 500 MB.

Também foi identificado um problema com a localização do cache de pacotes do pnpm, que prejudicava o reaproveitamento entre builds.

A metodologia importa mais do que os números:

1. Estabelecer uma linha de base.
2. Identificar os componentes responsáveis pelo consumo.
3. Propor uma alteração.
4. Medir novamente com critérios comparáveis.
5. Validar se o comportamento funcional permanece correto.

O palestrante também menciona a substituição de Zod por Valibot após investigar o tamanho do bundle enviado ao navegador. O ganho relatado foi de aproximadamente 20 KB.

Isso não torna Valibot universalmente superior. Uma decisão semelhante precisa comparar recursos, compatibilidade, manutenção e impacto real no produto.

## 26. Grandes migrações: delegar trabalho repetitivo sem abandonar controle

A apresentação relata alterações extensas envolvendo SvelteKit, Vitest, Zod, Valibot, Drizzle e a mudança de Node com pnpm para Bun.

Algumas alterações envolveram milhares de linhas. A migração para Bun é descrita como uma mudança em mais de 700 arquivos e mais de 30 mil linhas, com a ressalva de que parte do volume poderia corresponder ao arquivo de dependências.

Esses números são relatos do projeto, não métricas verificadas no Git.

O benefício destacado é a capacidade de automatizar transformações repetitivas após interpretar documentação e regras de migração.

Porém, volume de código alterado não equivale a valor entregue.

Para reduzir os riscos de migrações extensas:

- separe alterações semânticas de alterações mecânicas;
- examine as dependências e os contratos modificados;
- execute testes e builds;
- revise alterações em banco e segurança com atenção especial;
- estabeleça uma estratégia de recuperação.

Uma alteração ampla continua exigindo validação, mesmo quando foi gerada rapidamente.

## 27. Feature flags e evolução progressiva

Feature flags são mecanismos que permitem controlar a ativação de funcionalidades sem necessariamente publicar uma nova versão da aplicação.

A palestra descreve esse recurso como uma possibilidade de evolução para o produto e cita experiências do palestrante em aplicações empresariais.

~~~text
Funcionalidade implantada
           |
           v
Flag habilitada para usuários selecionados
           |
           v
Observação de métricas e comportamento
           |
           +--> Problema: desabilitar a flag
           |
           +--> Resultado aceitável: ampliar exposição
~~~

A técnica pode apoiar liberações progressivas e experimentos.

Entretanto, uma flag não elimina riscos de migração, falhas de autorização ou efeitos colaterais que ocorram mesmo quando a interface está desabilitada.

Também não substitui revisão de código e testes.

Como complemento, registre o responsável pela flag, a condição de ativação e o momento previsto para sua remoção. Flags abandonadas podem aumentar a complexidade do sistema.

## 28. Controle de custos: nem toda tarefa precisa do modelo mais potente

Na sessão de perguntas, a conversa aborda o custo de desenvolver com agentes.

O palestrante relata ter utilizado um ambiente de execução de agentes chamado Pi e, posteriormente, Hermes, configurando modelos para diferentes tipos de atividades.

O padrão descrito consiste em delegar planejamento e investigação mais complexos a modelos capazes de lidar com ambiguidades e reservar modelos menores para tarefas claramente especificadas.

| Tarefa | Estratégia possível |
|---|---|
| Renomear uma função | Modelo econômico ou ferramenta determinística |
| Implementar plano detalhado | Modelo adequado à complexidade da mudança |
| Investigar arquitetura | Modelo com capacidade de análise suficiente |
| Revisar uma decisão de alto risco | Revisão independente e aprovação humana |
| Formatar arquivos | Ferramenta determinística, sem necessidade de IA |

O engenheiro não apresenta uma contabilidade isolada e exata dos gastos do Logflix. Portanto, não é possível determinar seu custo total de IA a partir do depoimento.

A escolha de modelos e preços precisa ser reavaliada de acordo com as condições disponíveis no momento de uso.

### 28.1. O episódio das 25 tarefas

O palestrante conta que criou aproximadamente 25 tarefas em um quadro de trabalho e deixou o computador. O agente tentou executar várias simultaneamente, produzindo uma carga que o ambiente não estava preparado para suportar.

O incidente ilustra que autonomia precisa ser acompanhada por controles de concorrência.

Como proposta complementar, estabeleça limite de tarefas paralelas, orçamento, tempo de execução, capacidade de interromper trabalhos e critérios de autorização para ações de maior impacto.

A automação não deve depender de o humano estar continuamente observando a tela para impedir gastos ou alterações excessivas.

## 29. Como aplicar esses princípios em um sistema existente

Na sessão de perguntas, um participante relata dificuldades em utilizar agentes em um projeto com anos de evolução, vários desenvolvedores e documentação desatualizada.

João discute a importância de escrever especificações e testes antes da implementação e preservar o conhecimento técnico para futuros profissionais.

Em sistemas legados, uma estratégia complementar é começar por um fluxo pequeno e bem delimitado.

Imagine uma aplicação Java existente com uma regra de negócio complexa e poucos testes.

Em vez de pedir ao agente que modernize todo o sistema, proponha:

- identificar o fluxo atual e suas dependências;
- registrar o comportamento observado;
- localizar os testes existentes;
- produzir testes de caracterização para o comportamento que deve permanecer;
- definir a alteração pretendida;
- revisar e aprovar o plano;
- implementar uma mudança pequena e verificável.

O exemplo Java foi acrescentado para demonstrar a transferência dos princípios do Logflix a outro contexto. Não representa tecnologia utilizada no estudo de caso.

Uma base de código antiga não exige necessariamente reconstrução. O primeiro objetivo deve ser adquirir confiança suficiente para modificá-la sem introduzir regressões.

## 30. Laboratório: projete uma aplicação com agentes sob controle

Este exercício independente permite praticar os conceitos da palestra sem depender de acesso ao Logflix.

**Desafio:** projetar um diário pessoal de livros mantido por uma pessoa, com integração opcional a uma fonte externa de informações.

### Etapa 1 — Requisitos

Defina os comportamentos:

- cadastrar livros;
- marcar leitura iniciada e concluída;
- avaliar obras;
- consultar estatísticas;
- criar listas.

### Etapa 2 — Atributos de qualidade

Determine como medir simplicidade operacional, custo, portabilidade, proteção dos dados e funcionamento durante indisponibilidade externa.

### Etapa 3 — ADR

Compare um monólito com uma arquitetura distribuída. Registre contexto, decisão, alternativas, consequências e gatilhos de revisão.

### Etapa 4 — Limites para agentes

Crie um AGENTS.md e determine quais ferramentas podem ser utilizadas, quais alterações precisam de aprovação e quais comandos estão proibidos.

### Etapa 5 — Validação

Implemente uma regra com teste de regressão. Simule uma resposta inválida da integração e verifique se a aplicação apresenta o comportamento esperado.

### Etapa 6 — Operação

Registre métricas iniciais, simule uma falha e documente a estratégia de recuperação.

O resultado esperado é uma pequena arquitetura compreensível e verificável, não a maior quantidade possível de funcionalidades.

## 31. Questões de revisão

**1. Qual é a diferença entre um produto com IA e um produto desenvolvido com IA?**

No primeiro, a inteligência artificial integra as funcionalidades oferecidas. No segundo, pode ser utilizada na construção sem estar presente nas funções do produto.

**2. Por que o Logflix adotou um monólito?**

Pelo contexto de manutenção individual, custo reduzido e simplicidade operacional.

**3. Qual é o objetivo da camada de integração com o TMDB?**

Validar e normalizar dados externos, reduzir o impacto de inconsistências e apoiar a disponibilidade de informações.

**4. O que é vendor lock-in?**

Dependência de características de um fornecedor que pode tornar custosa ou difícil uma migração.

**5. Por que versionar migrações de banco de dados?**

Para registrar transformações do esquema, permitir revisão e aplicar mudanças de maneira controlada.

**6. Para que serve um ADR?**

Para registrar contexto, alternativas, decisão, consequências e motivos que poderão justificar uma reavaliação.

**7. Qual é a função do AGENTS.md?**

Comunicar instruções do projeto aos agentes, incluindo convenções, verificações e restrições.

**8. Por que utilizar ferramentas determinísticas junto com IA?**

Para validar aspectos do resultado de forma consistente, independentemente da variação das respostas do modelo.

**9. Um teste aprovado garante uma experiência de usuário satisfatória?**

Não. O caso da ordenação dos favoritos demonstra que determinadas características da interação podem não estar cobertas pelo teste.

**10. Qual é a responsabilidade do arquiteto quando agentes implementam o código?**

Compreender o problema, escolher soluções, controlar riscos, verificar resultados e assumir responsabilidade pelas decisões.

## 32. Checklist de arquitetura de software com IA

- [ ] Os requisitos funcionais estão registrados.
- [ ] Os atributos de qualidade são explícitos.
- [ ] As decisões arquiteturais possuem justificativas.
- [ ] Existem gatilhos para reavaliar escolhas.
- [ ] As dependências externas passam por validação.
- [ ] As migrações são versionadas e revisadas.
- [ ] Segredos não estão expostos no código.
- [ ] As permissões dos agentes são limitadas.
- [ ] O plano é aprovado antes da implementação de mudanças relevantes.
- [ ] Existem testes de regressão e verificações automatizadas.
- [ ] A documentação diferencia comportamento e implementação.
- [ ] A infraestrutura pode ser inspecionada e revisada.
- [ ] A observabilidade fornece evidências para investigação.
- [ ] Otimizações possuem medições comparáveis.
- [ ] O uso de modelos e tarefas paralelas possui limites.
- [ ] Alterações de alto impacto exigem autorização humana.

## 33. Conclusão: o arquiteto continua responsável pelas decisões

O Logflix demonstra uma forma de desenvolver software na qual o humano não precisa escrever pessoalmente cada linha de código para exercer um papel técnico fundamental.

O responsável escolheu os atributos de qualidade, comparou tecnologias, definiu fronteiras de integração, registrou regras e construiu mecanismos para revisar a implementação.

A inteligência artificial acelerou investigações e alterações repetitivas. Também cometeu erros, como interpretar incorretamente uma convenção do framework ou executar uma operação destrutiva desnecessária no banco local.

Por isso, a velocidade de geração precisa ser acompanhada por especificações, documentação, limites, testes e observabilidade.

A arquitetura de software com IA não consiste em eliminar a engenharia. Consiste em reorganizar parte do trabalho de implementação sem abandonar a capacidade de compreender e governar o sistema.

**Ideia para guardar:** delegue a execução quando fizer sentido, mas mantenha explícitos os critérios que permitem decidir se o resultado pode ser aceito.

## Fonte da palestra e nota editorial

**Tema:** decisões arquiteturais e construção de uma aplicação com código majoritariamente produzido por agentes de inteligência artificial.

**Estudo de caso:** Logflix, diário de filmes e séries.

**Palestrante:** identificado como João na interação com o público; o sobrenome e o título oficial da palestra não foram identificados com segurança na transcrição.

**Material analisado:** legenda SRT fornecida, com 3.348 blocos e duração aproximada de 1h48min46s.

### Momentos centrais da gravação

| Intervalo aproximado | Conteúdo |
|---|---|
| 00:00–08:06 | Apresentação, analogia com xadrez e origem do Logflix |
| 08:07–19:59 | Requisitos, arquitetura, hospedagem e escolha de ferramentas |
| 20:00–31:59 | Integração com TMDB, catálogo local, migrações e segurança |
| 32:00–39:59 | Infraestrutura como código, medições e decisões arquiteturais |
| 40:00–56:59 | Ciclo de desenvolvimento, verificações, MCPs, skills e documentação |
| 57:00–01:06:59 | Testes no navegador, observabilidade e migrações extensas |
| 01:07:00–01:17:59 | Otimizações, feature flags, evolução e conclusão |
| 01:18:00–01:30:59 | Perguntas sobre especificação e custos de agentes |
| 01:31:00–01:48:46 | Sistemas existentes, concorrência de agentes, skills e autenticação |

*Nota editorial: a legenda contém termos reconhecidos incorretamente, repetições e referências a slides não disponibilizados. Foram normalizados nomes técnicos quando identificáveis pelo contexto; detalhes não confirmados não foram inventados. Os diagramas, exemplos em TypeScript e SQL, modelo de ADR, laboratório e checklist são complementos próprios. O código original, as métricas, os preços de serviços, os termos de licenciamento da API e a configuração exata do projeto não foram auditados externamente. As opiniões do palestrante sobre a evolução da IA representam sua experiência e não constituem comprovação universal de superioridade dos modelos. A transcrição integral não foi publicada.*

**Metadescrição:** Aprenda arquitetura de software com IA pelo caso Logflix: agentes, ADRs, PostgreSQL, testes, infraestrutura como código, observabilidade e controle de custos.

**Tags:** Arquitetura de Software, Inteligência Artificial, Engenharia de Software, Agentes de IA, Logflix, SvelteKit, PostgreSQL, DevOps, Testes de Software, Observabilidade, ADRs, Infraestrutura como Código.
