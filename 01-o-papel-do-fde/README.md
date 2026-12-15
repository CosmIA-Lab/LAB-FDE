# Ponto 1 — O papel do Forward Deployed Engineer

**Em uma frase:** o Forward Deployed Engineer (FDE) é um engenheiro de software que trabalha dentro do ambiente do cliente para construir, colocar em produção e estabilizar sistemas de IA, fechando a distância entre o que o produto faz de fábrica e o que aquele cliente precisa de verdade.

> Este guia foi escrito com as nossas palavras a partir das ideias do roadmap de Forward Deployed Engineer do [roadmap.sh](https://roadmap.sh/forward-deployed-engineer), lido em 2026-12-14. O roadmap.sh não permite reproduzir o texto dele, então o guia não traz citações: os links levam ao tópico de origem de cada ideia. Os textos originais da Palantir sobre o cargo não puderam ser lidos (o site recusou o acesso automático), então o que se diz aqui sobre a Palantir está marcado como **não confirmado na fonte original**.

---

## Que problema o FDE resolve e por que o cargo existe

Todo produto de software sai de fábrica genérico, e todo cliente grande tem dados, sistemas antigos, regras e pessoas que o produto não conhece. O roadmap chama de **Delta** a distância entre o que o produto entrega de fábrica e o que um cliente específico precisa de verdade ([The Delta](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/delta%403KTzi-jLNFLvVKtvplMgZ.md)).

O FDE existe para fechar o Delta no próprio cliente, em vez de mandar um pedido de mudança para o time de produto e esperar meses. Pelo que o roadmap descreve ([Introduction](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/introduction%40PBtnaTE_5AMOa5mxbhoT2.md)):

- O cargo nasceu na Palantir, onde esses engenheiros eram chamados de **Deltas**, iam para dentro do cliente (às vezes em bases militares) e mandavam código durante a noite com base no que tinham ouvido no campo naquele mesmo dia. **Não confirmado na fonte original.**
- A mesma ideia hoje está no centro de como empresas como OpenAI e Anthropic levam IA para grandes empresas.
- O cargo pede três coisas: profundidade técnica, ler rápido um código que você não conhece e explicar o que a IA faz e não faz para quem decide sem ser técnico.

Repare que a palavra "Delta" tem dois sentidos no roadmap: é o **cargo** (quem fecha a distância) e o **conceito** (o trabalho sob medida para o produto funcionar num ambiente real). O roadmap avisa que em entrevistas de FDE podem pedir para você achar o Delta de um cenário de cliente ([The Delta](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/delta%403KTzi-jLNFLvVKtvplMgZ.md)). O exercício deste ponto treina exatamente isso.

---

## Conceitos centrais, com a definição do roadmap

| Termo | O que significa | Tópico de origem no roadmap.sh |
|---|---|---|
| **Forward Deployed Engineer** | Engenheiro de software que trabalha dentro do ambiente do cliente para construir, implantar e estabilizar sistemas de IA. | [Introduction](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/introduction%40PBtnaTE_5AMOa5mxbhoT2.md) |
| **Delta** | A distância entre o que o produto faz de fábrica e o que um cliente específico precisa; também o nome original do cargo na Palantir. | [The Delta](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/delta%403KTzi-jLNFLvVKtvplMgZ.md) |
| **Engenharia embarcada** (*embedded engineering*) | O modelo físico e organizacional do trabalho: o engenheiro fica dentro do time do cliente, não remoto nem à distância. Entra no Slack do cliente, vai às reuniões diárias, trabalha no código dele e está onde o problema acontece. | [Embedded Engineering](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/embedded-engineering%40KGT-rraH93uw_e9L6Lcyy.md) |
| **Três fases do trabalho** | Auditoria, evals e implantação (detalhadas na próxima seção). | [Roles & Responsibilities](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/roles--responsabilities%40YNaf7swqsvYaXRK6uevdv.md) |
| **Tipos de vaga** (*FDE tiers*) | O mercado se dividiu em três tipos, com exigências diferentes: laboratório de IA, empresa de software e consultoria ou alocação. | [FDE Tiers](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/fde-tiers%40YCgynnhFV1SBxRXiC87me.md) |
| **Consultoria em formato de produto** (*productized consulting*) | Um trabalho de consultoria que entrega, além da solução sob medida, um sistema empacotado e repetível, que pode ser reimplantado em outros clientes. Isso exige separar o que é específico do cliente do que é núcleo reaproveitável. | [Productized Consulting](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/productized-consulting%40Ssi6dE8eDVxN6cStem3bY.md) |

---

## Como o trabalho acontece: auditoria, evals e implantação

O roadmap divide o trabalho do FDE em três fases ([Roles & Responsibilities](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/roles--responsabilities%40YNaf7swqsvYaXRK6uevdv.md)):

```mermaid
flowchart LR
    A["1. Auditoria<br/>entrar nos times do cliente,<br/>mapear o fluxo de trabalho,<br/>achar os gargalos"] --> D{"Onde a IA gera<br/>valor de verdade?"}
    D -->|"aqui não"| X["Fica de fora<br/>e se diz por quê"]
    D -->|"aqui sim"| B["2. Evals<br/>medir se a IA resolve<br/>como um humano experiente<br/>resolveria"]
    B --> C["3. Implantação<br/>começar com a menor unidade<br/>de autonomia possível"]
    C -->|"passo provado"| C2["Somar a próxima<br/>capacidade"]
    C2 -->|"o que se aprendeu<br/>no cliente"| P["Produto da empresa<br/>(o Delta que se repete<br/>vira recurso)"]
```

1. **Auditoria.** O FDE entra em vários times do cliente, mapeia como o trabalho é feito, acha os gargalos e decide onde a IA gera valor e onde não gera. Dizer "aqui não" faz parte da entrega.
2. **Evals.** Antes de confiar no sistema, o FDE constrói a forma de medir se ele funciona: não só se devolve uma resposta, mas se raciocina sobre o problema como uma pessoa experiente faria. O ponto 08 deste lab aprofunda isso.
3. **Implantação.** O sistema vai para produção começando pela **menor unidade de autonomia possível**, e cada nova capacidade só entra depois que o passo anterior provou que funciona.

A última seta do diagrama vem de outros dois tópicos do roadmap: o **ciclo de retorno ao produto** (observar como o que foi entregue é usado e levar isso de volta para o time que constrói) ([Product Feedback Loop](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/product-feedback-loop%40U2mQX5_XwmW74HFEM1Uzw.md)) e a **consultoria em formato de produto**. Um Delta que aparece em vários clientes deixa de ser trabalho sob medida e vira recurso do produto.

---

## Os três tipos de vaga e o que cada um prioriza

O roadmap diz que saber qual tipo de vaga você quer muda quais partes do roadmap estudar primeiro ([FDE Tiers](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/fde-tiers%40YCgynnhFV1SBxRXiC87me.md)). A coluna "pontos deste lab" é a minha leitura de como cada tipo se traduz nos pontos do lab; ela não está no roadmap.

| Tipo de vaga | O que o roadmap diz que ela exige | Pontos deste lab para estudar primeiro |
|---|---|---|
| **Laboratório de IA** | Domínio de ML, arquitetura de agentes e ajudar o cliente a usar os modelos em produção. | 05, 06, 07, 08 |
| **Empresa de software** | Plataforma de dados, experiência com integração e ligar o produto à infraestrutura de dados que o cliente já tem. | 03, 04, 06 |
| **Consultoria ou alocação** | Arquitetura de soluções ampla, cuidado da conta e tocar o projeto inteiro sozinho. | 10, 11, 03 |

### De onde as pessoas costumam vir

Três origens migram bem para o cargo, segundo o roadmap ([From X to FDE](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/from-x-to-fde%40XjxnVjO0fR2XNzBUSzA4L.md)):

| Origem | O que já traz | O que falta |
|---|---|---|
| Engenheiro de software | A base técnica | Explicar os prós e contras da IA para quem não é técnico e ter um portfólio que mostre uma implantação inteira, não só código |
| Consultor | Traduzir dados em resultado de negócio, que já é boa parte do trabalho | Construir de verdade agentes, pipelines de RAG e evals |
| Gerente de produto | O mesmo que o consultor | O mesmo que o consultor |

---

## Mão na massa: achar o Delta de um cliente

Este exercício não precisa de instalação. Ele treina a pergunta que o roadmap diz que aparece em entrevistas: qual é o Delta deste cenário?

### O cenário

A **Seguradora Aurora** (empresa fictícia) comprou a plataforma de agentes de IA da sua empresa. O produto, de fábrica, faz três coisas: lê documentos em PDF, responde perguntas sobre eles com citações e abre um chamado num sistema de tickets compatível com a API do produto.

O que você descobre na primeira semana dentro da Aurora:

1. Os pedidos de reembolso de sinistro chegam por e-mail, com fotos de celular, não com PDFs.
2. A decisão de pagar ou não depende de regras que estão num sistema antigo em COBOL, consultado por uma tela de terminal.
3. Os analistas levam em média 40 minutos por pedido; 70% dos pedidos são de valor baixo e quase sempre aprovados.
4. O time jurídico exige que toda negativa seja revisada por uma pessoa.
5. O sistema de tickets da Aurora é próprio e não tem a API que o produto espera.

### Passo 1: separe o que o produto já faz do que falta

Faça uma tabela com duas colunas: "o produto resolve de fábrica" e "falta (o Delta)". Para cada um dos cinco fatos acima, decida em que coluna ele cai.

### Passo 2: escolha a menor unidade de autonomia

Com a regra das três fases em mente, escreva em uma frase o primeiro passo que você colocaria em produção. Ele precisa ser pequeno o bastante para ser medido antes de ganhar mais autonomia.

### Passo 3: diga como vai medir

Escreva uma ou duas linhas sobre como saber se o passo 2 funcionou. Pense no fato 3: o que compara a IA com um analista experiente?

### Passo 4: marque o que pode virar produto

Dos itens da coluna "falta", qual você acha que vai aparecer em outros clientes e deveria voltar para o time de produto?

### Uma resposta possível

<details>
<summary>Abra só depois de tentar</summary>

- **Delta:** ler fotos de celular vindas por e-mail (fato 1); consultar as regras no sistema legado (fato 2); integrar com o sistema de tickets próprio (fato 5); garantir revisão humana nas negativas (fato 4). O produto já resolve responder perguntas com citações sobre documentos, uma vez que eles estejam legíveis.
- **Menor unidade de autonomia:** a IA lê o pedido e **sugere** aprovar ou encaminhar só nos pedidos de valor baixo, e um analista confirma cada sugestão. Nenhuma negativa sai sem pessoa (fato 4), e nada é aprovado sozinho no começo.
- **Como medir:** separar uma amostra de pedidos já decididos por analistas experientes e comparar a sugestão da IA com a decisão real, olhando o acerto e o raciocínio citado, não só o "sim ou não". Medir também quanto tempo cai dos 40 minutos.
- **Volta para o produto:** entrada por e-mail com imagens é um pedido que tende a se repetir em outros clientes. O conector do sistema de tickets próprio da Aurora provavelmente não se repete e fica como trabalho sob medida.

</details>

### Soluções enviadas

- [Primeira solução (2026-12-15)](solucoes/README.md), desenhada no Excalidraw, com revisão.

---

## Erros comuns e confusões sobre o cargo

- **Achar que FDE é suporte ou pré-venda.** O roadmap descreve um engenheiro que constrói e coloca em produção dentro do cliente, com código ([Introduction](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/introduction%40PBtnaTE_5AMOa5mxbhoT2.md)).
- **Começar pela solução e não pela auditoria.** A primeira fase existe para decidir também onde a IA **não** entra ([Roles & Responsibilities](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/roles--responsabilities%40YNaf7swqsvYaXRK6uevdv.md)).
- **Dar autonomia total de uma vez.** O roadmap manda começar pela menor unidade e somar capacidade só depois de provar cada passo.
- **Deixar todo o trabalho sob medida.** Sem separar o que é do cliente do que é reaproveitável, cada novo cliente começa do zero ([Productized Consulting](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/productized-consulting%40Ssi6dE8eDVxN6cStem3bY.md)).
- **Estudar o roadmap inteiro com o mesmo peso.** O tipo de vaga define a ordem ([FDE Tiers](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/fde-tiers%40YCgynnhFV1SBxRXiC87me.md)).

---

## Como este ponto se conecta com os outros

- O **ponto 10** detalha a auditoria: descoberta, escopo, requisitos e aceite pelo usuário.
- O **ponto 08** detalha os evals.
- Os **pontos 03, 04, 06 e 07** são as ferramentas da implantação: integração, operação, RAG e agentes.
- O **ponto 11** cobre o lado de negócio: retorno do investimento, comunicação com quem decide e o ciclo de volta ao produto.

---

## Cinco perguntas de revisão

1. Quais são os dois sentidos da palavra "Delta" no roadmap?
2. Quais são as três fases do trabalho do FDE, e qual delas inclui decidir onde a IA não deve entrar?
3. O que significa começar pela "menor unidade de autonomia possível"? Dê um exemplo diferente do exercício.
4. Que tipo de vaga pede mais plataforma de dados e integração, e qual pede mais arquitetura de agentes?
5. O que falta a um consultor ou gerente de produto que quer virar FDE, segundo o roadmap?

<details>
<summary>Respostas</summary>

1. O cargo (o engenheiro que fecha a distância) e o conceito (a distância entre o produto de fábrica e o que o cliente precisa).
2. Auditoria, evals e implantação. A auditoria inclui decidir onde a IA não gera valor.
3. Colocar em produção o menor passo que dá para medir, com pouca autonomia, e só ampliar depois de provar que funciona. Exemplo: um agente de atendimento que começa só sugerindo respostas para o atendente, antes de responder sozinho ao cliente.
4. Empresa de software pede mais dados e integração; laboratório de IA pede mais arquitetura de agentes.
5. Construir de verdade agentes, pipelines de RAG e evals.

</details>

---

## Fontes consultadas (acesso em 2026-12-14)

Tópicos do roadmap de Forward Deployed Engineer do roadmap.sh ([página](https://roadmap.sh/forward-deployed-engineer)), na fonte pública do roadmap:

- [Introduction](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/introduction%40PBtnaTE_5AMOa5mxbhoT2.md)
- [Roles & Responsibilities](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/roles--responsabilities%40YNaf7swqsvYaXRK6uevdv.md)
- [FDE Tiers](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/fde-tiers%40YCgynnhFV1SBxRXiC87me.md)
- [From X to FDE](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/from-x-to-fde%40XjxnVjO0fR2XNzBUSzA4L.md)
- [The Delta](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/delta%403KTzi-jLNFLvVKtvplMgZ.md)
- [Embedded Engineering](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/embedded-engineering%40KGT-rraH93uw_e9L6Lcyy.md)
- [Productized Consulting](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/productized-consulting%40Ssi6dE8eDVxN6cStem3bY.md)
- [Product Feedback Loop](https://github.com/nilbuild/developer-roadmap/blob/master/roadmaps/forward-deployed-engineer/content/product-feedback-loop%40U2mQX5_XwmW74HFEM1Uzw.md)
