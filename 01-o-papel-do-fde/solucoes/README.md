# Soluções do exercício do ponto 1: achar o Delta da Seguradora Aurora

O enunciado está no [guia do ponto 1](../README.md#mão-na-massa-achar-o-delta-de-um-cliente).

## Primeira solução (2026-12-15)

Feita no Excalidraw, dentro do Obsidian.

![Primeira solução do exercício, desenhada no Excalidraw](primeira-solucao.svg)

Arquivo original: [`primeira-solucao.excalidraw`](primeira-solucao.excalidraw). Para editar, abra em [excalidraw.com](https://excalidraw.com) (menu, Abrir) ou no plugin Excalidraw do Obsidian.

### O que a solução propõe

**O produto, de fábrica:** lê documentos em PDF, responde perguntas sobre eles com citações e abre chamados por API.

**O que eu quero no fim:** a Aurora tem documentos sobre reembolso, e as regras de reembolso estão num sistema legado. Ao receber um e-mail, deve ser criado um ticket que informe se o pedido foi aprovado ou negado, e ele precisa passar por uma pessoa.

**Fluxo:** Leitor de PDF → Modelo que lê o PDF e tem o contexto do arquivo → Ticket.

**Rotina:**

1. Classificar os e-mails.
2. Selecionar os e-mails de pedido.
3. Baixar os arquivos.
4. Extrair os dados importantes.
5. Descobrir as regras do sistema em COBOL e implementá-las em algo mais acessível.
6. Com base nos dados extraídos e nas regras, processar o pedido e chamar a API do produto.

### Revisão

**O que está bom**

- Começa pelo fim ("o que eu quero no fim?"), que é como uma auditoria deve começar.
- Acha boa parte do Delta: a entrada por e-mail, as regras no sistema legado e a falta de API no sistema de tickets.
- Põe uma pessoa no fluxo antes da decisão final.

**O que melhorar, pelos 4 passos do exercício**

| Passo | Observação |
|---|---|
| 1. O que o produto faz e o que falta | A primeira caixa é "Leitor de PDF", mas os pedidos chegam como **fotos de celular**. Ler essas imagens é o Delta: o produto não faz isso de fábrica. Vale escrever a tabela de duas colunas que o exercício pede. |
| Regras do COBOL | Reimplementar as regras cria uma **segunda fonte da verdade**: quando a regra mudar no sistema antigo, a cópia fica errada sem ninguém perceber. Mais seguro é **consultar** o sistema legado como está (automatizando a tela do terminal ou por integração) e deixar que ele continue decidindo. |
| 2. Menor unidade de autonomia | A solução já decide "aprovado ou negado". Para começar menor: a IA só **sugere**, e só nos pedidos de **valor baixo** (os 70% quase sempre aprovados); o analista confirma cada sugestão. O fato 4 exige pessoa só nas **negativas**, então aprovar sozinho pode vir depois, se os números mostrarem que é seguro. |
| 3. Como medir | Falta. Exemplo: comparar a sugestão da IA com pedidos antigos já decididos por analistas, olhando o acerto e o motivo, e medir quanto caem os 40 minutos por pedido. |
| 4. O que volta para o produto | Falta. Entrada por e-mail com fotos tende a se repetir em outros clientes e pode virar recurso do produto. O conector do sistema de tickets próprio da Aurora provavelmente fica como trabalho sob medida. |

**Fluxo revisado sugerido**

```mermaid
flowchart LR
    A["E-mail com fotos"] --> B["Ler as imagens<br/>(Delta)"]
    B --> C["Extrair os dados<br/>do pedido"]
    C --> D["Consultar as regras<br/>no sistema COBOL<br/>(sem reescrever)"]
    D --> E["IA sugere aprovar<br/>ou encaminhar,<br/>com o motivo"]
    E --> F["Conector próprio cria<br/>o ticket na Aurora<br/>(Delta)"]
    F --> G["Analista confirma<br/>(sempre no começo;<br/>nas negativas, sempre)"]
```
