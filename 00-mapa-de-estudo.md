# Mapa do estudo — como os onze pontos formam o trabalho de um FDE

**Em uma frase.** O FDE entra no cliente, descobre o que vale a pena resolver (ponto 10), liga o sistema novo aos dados e sistemas que já existem (ponto 03), dá ao modelo esses dados e ações por RAG, ferramentas e MCP (pontos 05 e 06), monta agentes quando o trabalho tem várias etapas (ponto 07), prova com evals que funciona (ponto 08), deixa tudo rodando e seguro (ponto 04) e mostra o valor para quem decide, levando o que aprendeu de volta ao produto (ponto 11). Os pontos 01, 02 e 09 são a base: o que é o cargo, a engenharia de software que ele pressupõe e as ferramentas de código com IA que aceleram o trabalho.

## O desenho inteiro

```mermaid
flowchart LR
    subgraph Base["Base"]
        P01[01 O papel do FDE]
        P02[02 Fundamentos de engenharia]
        P09[09 Programar com IA]
    end

    subgraph Cliente["Dentro do cliente"]
        P10[10 Engajamento com o cliente<br/>descoberta, escopo, aceite]
        P03[03 Dados e integração<br/>legado, sistema de registro]
    end

    subgraph IA["O sistema de IA"]
        P05[05 Fundamentos de LLM]
        P06[06 RAG, ferramentas e MCP]
        P07[07 Agentes]
        P08[08 Evals, MLOps e governança]
    end

    P04[04 Infraestrutura, operação<br/>e segurança]
    P11[11 Negócio e comunicação<br/>ROI, stakeholders, produto]

    Base --> P10
    P10 --> P03
    P03 --> P06
    P05 --> P06 --> P07
    P07 --> P08
    P08 -->|passo provado| P04
    P04 --> P11
    P11 -->|o Delta que se repete| P10
```

## O papel de cada ponto

| Ponto | Tema | O que ele resolve no trabalho do FDE | Tópicos do roadmap.sh |
|---|---|---|---|
| 01 | O papel do FDE | Entender o cargo, o Delta, as três fases e os tipos de vaga | 7 |
| 02 | Fundamentos de engenharia | Ler e mudar rápido um sistema que você não conhece | 23 |
| 03 | Dados e integração | Ligar o sistema novo aos dados e aos sistemas antigos do cliente | 11 |
| 04 | Infraestrutura, operação e segurança | Deixar o que foi entregue rodando, observado e seguro | 14 |
| 05 | Fundamentos de LLM | Saber o que o modelo faz e como escolher e instruir um | 7 |
| 06 | RAG, ferramentas e MCP | Dar ao modelo os dados e as ações do cliente | 4 |
| 07 | Agentes | Automatizar trabalho de várias etapas com um ou mais agentes | 5 |
| 08 | Evals, MLOps e governança | Provar que funciona e manter dentro das regras | 5 |
| 09 | Programar com IA | Usar ferramentas de código com IA sem perder o controle | 7 |
| 10 | Engajamento com o cliente | Sair de um problema vago e chegar a algo aceito em produção | 6 |
| 11 | Negócio e comunicação | Mostrar valor e alinhar quem decide | 8 |

Os 97 tópicos do roadmap estão todos em algum ponto. O agrupamento é deste lab: o roadmap.sh desenha os tópicos num gráfico, mas o arquivo com esse desenho não está no repositório público.

## Por onde começar, conforme o tipo de vaga

O roadmap.sh divide as vagas de FDE em três tipos (veja o ponto 01). Todos começam pelo 01. Depois:

| Tipo de vaga | Ordem sugerida |
|---|---|
| Laboratório de IA (estilo OpenAI e Anthropic) | 05, 06, 07, 08, 09, 10, 03, 04, 11, 02 |
| Empresa de software | 03, 04, 06, 10, 05, 07, 08, 11, 02, 09 |
| Consultoria ou alocação | 10, 11, 03, 06, 05, 07, 08, 04, 09, 02 |

O ponto 02 aparece por último porque costuma ser o que quem chega ao cargo já sabe. Se não for o seu caso, faça-o logo depois do 01.

## Três ideias que atravessam todos os pontos

1. **O Delta.** Cada ponto é uma ferramenta para fechar a distância entre o produto de fábrica e o que o cliente precisa.
2. **Autonomia aos poucos.** Nada vai para produção com autonomia total: começa pequeno, se mede e só então cresce.
3. **Volta ao produto.** O que se repete em vários clientes deixa de ser trabalho sob medida e vira recurso do produto.
