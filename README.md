# MEI Place

**Vendas, DAS e prazos do MEI num lugar só.** O app organiza, avisa o que importa e mostra como fazer.

[![Capa do MEI Place: Seu MEI em ordem, mês a mês, com a visão geral do app no computador](telas/01-capa.webp)](https://meiplace.com.br)

**[Site](https://meiplace.com.br)** · **[Ver o app por dentro, sem criar conta](https://meiplace.com.br/painel?demo)** · **[Ler o guia do MEI](https://meiplace.com.br/guia?demo)**

> O código é privado. O MEI Place está no ar no navegador do celular e do computador, e o app para Android está em teste na Google Play. Aqui estão o problema, a solução, as telas e as decisões de arquitetura.

*English summary: MEI Place helps Brazilian micro-entrepreneurs (MEI) run their business: sales with receipts, contracts and Pix charges, the monthly tax (DAS) and yearly revenue limit, a price calculator and an 18-chapter guide in plain language. It is live on the web, with the Android app in testing on Google Play. The core is free and optional tools come with a subscription. I designed and built the whole product: UI/UX, app, website and server. React Native (Expo), TypeScript, Hono, PostgreSQL (Neon), Drizzle and Better Auth, with 481 automated tests.*

## O problema
Abrir um MEI leva minutos. Cuidar dele é o ano inteiro: o DAS vence todo mês, existe uma declaração anual e o faturamento tem limite. Quando as vendas ficam no caderno, as cobranças no WhatsApp e os prazos na memória, é fácil pagar multa ou cobrar menos do que deveria.

## A solução
Cada parte do app resolve uma dessas situações:

- **Da venda ao recibo em um minuto.** O app pergunta uma coisa por vez. No fim, a cobrança com Pix, o comprovante e o contrato em PDF estão prontos para mandar.
- **Nenhum prazo passa batido.** O DAS, a declaração anual e o limite do ano ficam juntos, com a data e o que falta fazer.
- **Preço certo não é chute.** A calculadora soma o material, o tempo, os custos fixos e a margem, e explica cada parte do preço.
- **O negócio inteiro, sem planilha.** O que a pessoa registra no celular aparece no computador, com o mês já somado.
- **O MEI explicado, sem juridiquês.** São 18 capítulos ilustrados, com exemplos e fontes oficiais, de abrir a empresa ao que muda em 2027.

## Telas
> Telas reais do app, com **dados fictícios** de um negócio inventado.

### Nova venda
O que foi vendido, como o cliente vai pagar e pronto: a cobrança sai com o QR Code do Pix.

![Nova venda no celular em três telas: o item vendido, a forma de pagamento e a venda concluída com o Pix](telas/02-venda.webp)

### Meu MEI
O que resolver agora, o DAS do ano mês a mês e quanto ainda cabe no limite.

![Meu MEI no computador, com o próximo DAS, o limite do ano e a situação de cada mês](telas/03-prazos.webp)

### Calculadora de preço
A pessoa completa frases sobre o próprio trabalho, e o preço se monta com a explicação ao lado. [Funciona sem conta](https://meiplace.com.br/preco).

![Calculadora de preço com o valor sugerido dividido em material, tempo, custos fixos e lucro](telas/04-preco.webp)

### No computador
A tela grande serve para conferir, cobrar e fechar o mês. Dá para anotar uma venda escrevendo uma linha.

![Vendas no computador, com cliente, itens, data, situação e valor de cada uma](telas/05-computador.webp)

### Guia do MEI
Direitos, obrigações, golpes comuns, DAS atrasado, contratação e encerramento.

![Capítulo do guia sobre os direitos de quem paga o DAS, com índice, exemplo e ilustrações](telas/06-guia.webp)

### Ferramentas opcionais
Agenda, estoque, documentos e orçamentos, página profissional, planejamento e Rumo ao teto, que estima como o ano termina.

![Agenda, estoque e orçamentos no celular](telas/07-ferramentas.webp)

## Planos
| Plano | Preço | O que inclui |
|---|---|---|
| **Crescer** | Grátis | Tudo o que é obrigação do MEI, além de vendas, clientes, calculadora, relatórios e o guia inteiro |
| **Avançar** | R$ 21,90 por mês | Tudo do Crescer e 3 ferramentas à escolha |
| **Avançar Total** | R$ 34,90 por mês | Todas as ferramentas, com o Rumo ao teto |

A assinatura é feita no app para Android, por enquanto só para quem participa do teste.

## Arquitetura

```mermaid
flowchart LR
  C["App no celular"] --> A["API (Hono na Vercel, São Paulo)"]
  W["App no navegador"] --> A
  A --> DB[("PostgreSQL (Neon)")]
  A -->|"fotos"| R2["Cloudflare R2"]
  A -->|"confere a assinatura"| G["Google Play"]
  C -->|"dados do CNPJ"| P["Dados abertos da Receita"]
  W -->|"dados do CNPJ"| P
  X["Cliente do MEI"] -->|"confere o documento pelo código"| A
```

O mesmo código em React Native gera o app do celular e o do navegador.

## Decisões que valem destacar
- **Nada do que foi registrado se perde.** Os dados ficam no aparelho e na nuvem, e dá para trabalhar sem internet. Quando celular e computador mudam ao mesmo tempo, o servidor recusa a versão antiga e o app junta os dois lados, em vez de um apagar o outro.
- **O app só afirma o que a Receita informou.** Um DAS só aparece como atrasado depois da consulta. Sem ela, o app diz que é preciso conferir.
- **O que é obrigação do MEI fica no plano grátis.** Ninguém precisa pagar para ficar em dia com o governo.
- **Assinatura conferida no servidor.** O app informa a compra, o servidor confirma com o Google e só então libera as ferramentas.
- **Documento que o cliente pode conferir.** O recibo e o contrato saem com um código. A página de conferência não mostra CPF nem telefone do cliente, e o nome aparece abreviado.
- **O site não promete o que o app não faz.** Um teste automático compara preços, capítulos e ferramentas do site com os do aplicativo.
- **481 testes automatizados** cobrem cálculos, prazos, sincronização, assinatura e segurança.

## Stack
React Native (Expo) · Expo Router · TypeScript · Hono · Drizzle ORM · Neon (PostgreSQL) · Better Auth · Cloudflare R2 · Google Play Billing · Vercel

## Meu papel
Idealizei o produto e fiz tudo, do UI/UX ao código: pesquisa das regras do MEI, identidade visual, aplicativo, site e servidor.

---

[Portfólio](https://guilhermetrent.com.br) · [LinkedIn](https://www.linkedin.com/in/guilhermetrent/) · [Outros projetos](https://github.com/guilherme-trent)

<sub>© 2026 Guilherme Trent. Textos, telas e design não podem ser reutilizados sem autorização.</sub>

<sub>O MEI Place é um app independente, sem vínculo com o governo.</sub>
