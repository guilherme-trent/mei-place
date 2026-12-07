# MEI Place

**O lugar do MEI: abrir, entender e tocar o negócio num só app.** No ar em **[meiplace.com.br](https://meiplace.com.br)**, na web e no Android.

> **Vitrine do projeto.** O código é privado. Aqui estão a proposta, as telas e a stack.

*English summary: MEI Place is an app for Brazilian micro-entrepreneurs (MEI). A sale is recorded one question at a time, and the receipt, contract and Pix charge go out over WhatsApp. Typing the company's tax ID fills in the business details from the federal registry, and the monthly tax (DAS), with fines and interest checked against the government's own system, the yearly revenue limit and the month's profit stay in view. A 17-chapter guide explains the MEI from opening to closing the business, with all 471 allowed occupations. The core is free for good; paid plans add tools such as a schedule, inventory, quotes, verifiable documents, a professional page, cash planning and year-end forecasts. Same account on phone and computer, and it works offline. Built with React Native (Expo), TypeScript, Hono, Neon Postgres and Better Auth.*

## Para quem
Para quem vai abrir o MEI ou já tem um e quer cuidar do negócio sem planilha, sem caderninho e sem medo da burocracia.

- **Venda feita, cobrança enviada.** Uma pergunta por vez, e o cliente recebe o recibo, o contrato em PDF e o Pix com QR Code pelo WhatsApp. Quem está devendo fica à vista, por tempo de atraso, com um toque para cobrar.
- **O DAS em dia, conferido na Receita.** O app consulta a guia na Receita, com multa e juros do dia, e mostra o ano mês a mês: pago, vencendo ou atrasado. Relatório mensal, declaração anual e limite do ano ficam na mesma tela.
- **Digite o CNPJ e pronto.** Razão social, atividades, endereço e data de abertura vêm dos dados abertos da Receita.
- **O dinheiro do negócio.** Entradas e custos de seis meses, o que sobrou no mês, quanto dá para retirar, contas fixas e meta. Um contrato fixo, tipo salário, entra sozinho todo mês.
- **O MEI explicado sem juridiquês.** São 17 capítulos em três níveis, com exemplos da vida real e ilustrações próprias, do que é o MEI ao que muda em 2027, e as **471 ocupações permitidas** para achar a sua.
- **Um app que conversa.** Ele avisa o que pede atenção, uma mensagem por vez, e comemora quando o negócio anda.
- **Celular e computador.** A mesma conta nos dois, funciona até sem internet e instala pelo navegador.

## Planos
O essencial é **grátis para sempre**: a assinatura amplia o app, nunca trava o que o MEI precisa.

| Plano | Preço | O que tem |
|---|---|---|
| **Crescer** | Grátis | Vendas com recibo e contrato, Pix e cobrança, clientes e itens, calculadora de preço, DAS e limite do ano, lucro do mês e relatórios, guia do MEI e serviços do governo |
| **Avançar** | R$ 21,90 por mês | Tudo do Crescer e 3 ferramentas à escolha, com troca a cada 7 dias |
| **Avançar Total** | R$ 34,90 por mês | Todas as ferramentas, o **Rumo ao teto** e as novidades 30 dias antes |

**Ferramentas:** Agenda, Estoque, Orçamentos, Documentos verificáveis (o cliente confere o recibo e o contrato pelo código), Página profissional, Planejamento (salário, cofre e caixa) e Rumo ao teto (previsão do ano e conselhos, exclusivo do Total).

## Telas
> Telas reais do app com **dados fictícios** de um negócio inventado.

### No celular
Cada aba responde uma pergunta: quanto entrou? Quem está me devendo? O negócio está dando lucro?

<table>
  <tr>
    <td><img src="telas/01-inicio.webp" alt="Início com o faturado do mês, o uso do limite do ano, a mensagem do app sobre quem deve e as ferramentas" width="240"></td>
    <td><img src="telas/02-vendas.webp" alt="Vendas com quanto te devem por tempo de atraso, os atalhos e quem cobrar primeiro" width="240"></td>
    <td><img src="telas/05-dinheiro.webp" alt="Dinheiro com o que sobrou no mês, entradas e custos de seis meses e o que entrou por forma de pagamento" width="240"></td>
  </tr>
  <tr><td align="center">Início</td><td align="center">Vendas</td><td align="center">Dinheiro</td></tr>
</table>

### O MEI em ordem
O DAS do ano mês a mês, conferido na Receita, e os prazos que o governo cobra.

<table>
  <tr>
    <td><img src="telas/06-meu-mei.webp" alt="Meu MEI com o DAS do ano mês a mês, os prazos e a empresa como está na Receita" width="240"></td>
    <td><img src="telas/07-das.webp" alt="DAS conferido na Receita, com o valor de hoje e o histórico de pagamentos" width="240"></td>
  </tr>
  <tr><td align="center">Meu MEI</td><td align="center">DAS</td></tr>
</table>

### Nova venda
Uma pergunta por vez: cliente, itens, pagamento e dia. No fim, o recibo pronto para conferir.

<table>
  <tr>
    <td><img src="telas/03-nova-venda.webp" alt="Nova venda no passo dos itens, com dois serviços escolhidos do catálogo e a quantidade de cada um" width="240"></td>
    <td><img src="telas/04-conferir.webp" alt="Conferir a venda: o recibo com cliente, itens, total e forma de pagamento, e cada resposta com a opção de mudar" width="240"></td>
  </tr>
  <tr><td align="center">Itens</td><td align="center">Conferir</td></tr>
</table>

### O guia do MEI
Capítulos em telas que passam para o lado, com exemplos da vida real e ilustrações próprias.

<table>
  <tr>
    <td><img src="telas/08-guia.webp" alt="Guia do MEI com 17 capítulos em três níveis e o próximo capítulo à mão" width="240"></td>
    <td><img src="telas/09-guia-capitulo.webp" alt="Uma tela do capítulo sobre abrir o MEI, com ilustração e um exemplo na prática" width="240"></td>
  </tr>
  <tr><td align="center">Guia</td><td align="center">Capítulo</td></tr>
</table>

### Ferramentas
O que os planos acrescentam: cada ferramenta faz uma coisa e já chega com os dados do negócio.

<table>
  <tr>
    <td><img src="telas/10-ferramentas.webp" alt="Ferramentas com o plano atual, as liberadas e as que dá para trocar" width="240"></td>
    <td><img src="telas/11-rumo-ao-teto.webp" alt="Rumo ao teto com a previsão de como o ano termina e uma simulação de venda nova" width="240"></td>
  </tr>
  <tr><td align="center">Ferramentas</td><td align="center">Rumo ao teto</td></tr>
  <tr>
    <td><img src="telas/12-agenda.webp" alt="Agenda com os atendimentos da semana, os horários livres e o dia de hoje" width="240"></td>
    <td><img src="telas/13-orcamentos.webp" alt="Orçamentos com o valor esperando resposta, a taxa de aprovação e a lista por situação" width="240"></td>
  </tr>
  <tr><td align="center">Agenda</td><td align="center">Orçamentos</td></tr>
</table>

### No computador
Na tela grande, vira painel: barra no topo, busca rápida com Ctrl K e tudo o que o governo pede num lugar só.

<img src="telas/14-computador-inicio.webp" alt="O Início no computador, com o faturado do mês, o limite do ano, os atalhos, as mensagens e as próximas datas" width="720">

<img src="telas/15-computador-vendas.webp" alt="Vendas no computador, com quanto te devem, a lista para cobrar e os dias da semana que mais vendem" width="720">

<img src="telas/16-computador-meu-mei.webp" alt="Meu MEI no computador: DAS do ano, prazos e obrigações e a empresa como está na Receita" width="720">

<img src="telas/17-computador-nova-venda.webp" alt="Nova venda no computador, com o recibo se montando ao lado de cada resposta" width="720">

## Stack
React Native (Expo) · Expo Router · TypeScript · Hono · Drizzle · Neon (PostgreSQL) · Better Auth · Vercel

## Meu papel
Idealizei, desenhei e desenvolvi o produto do zero.
