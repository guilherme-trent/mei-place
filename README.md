# Cotton Project

**O escritório do MEI na palma da mão.** Projeto pessoal, em desenvolvimento.

> **Vitrine do projeto.** O código é privado: é um produto em desenvolvimento. Aqui estão a proposta e a stack.

*English summary: a mobile app for Brazilian micro-entrepreneurs (MEI). It creates professional service and sales contracts in a few taps, and organizes sales, clients, inventory and business statistics in one place. Built with React Native (Expo), TypeScript and Supabase.*

## Para quem
Para o microempreendedor que quer passar mais confiança e perder menos tempo com burocracia.

- **Contratos profissionais em poucos toques**, de prestação de serviço ou de venda, prontos para enviar ao cliente.
- **Vendas, clientes e estoque** organizados num só lugar.
- **Estatísticas claras** de como o negócio está indo.


## Telas
> Telas reais do app com **dados fictícios** de um ateliê de costura inventado.

### Uma operação do começo ao fim
Em três passos: quem é o cliente (ou busca no cadastro), o que foi feito ou vendido (ou busca no estoque), e o fechamento com forma de pagamento e garantia.

<table>
  <tr>
    <td><img src="telas/02-operacao-cliente.webp" alt="Passo 1: identificação do cliente" width="240"></td>
    <td><img src="telas/03-operacao-itens.webp" alt="Passo 2: itens da operação" width="240"></td>
    <td><img src="telas/04-operacao-pagamento.webp" alt="Passo 3: fechamento com pagamento e garantia" width="240"></td>
  </tr>
  <tr><td align="center">1. Cliente</td><td align="center">2. Itens</td><td align="center">3. Fechamento</td></tr>
</table>

### Documentos gerados pelo app
Ao fechar uma operação, o app gera o **contrato** (serviços e produtos, com valor, pagamento e garantia) e o **recibo** em PDF, prontos para compartilhar com o cliente, inclusive pelo WhatsApp. A tela de faturamento exporta o **relatório do período**.

<table>
  <tr>
    <td valign="top"><img src="telas/11-documento-contrato.webp" alt="Contrato de prestação de serviços gerado pelo app" width="300"></td>
    <td valign="top"><img src="telas/10-documento-recibo.webp" alt="Recibo gerado pelo app" width="300"><br><br>
      <img src="telas/12-documento-relatorio.webp" alt="Relatório de faturamento do período" width="300"></td>
  </tr>
  <tr><td align="center">Contrato</td><td align="center">Recibo e relatório do período</td></tr>
</table>

### O negócio num só lugar
O painel com as operações pendentes, o faturamento com o mapa de operações dos últimos dias, os clientes com quanto cada um já comprou e o estoque de produtos e serviços.

<table>
  <tr>
    <td><img src="telas/01-painel.webp" alt="Painel" width="240"></td>
    <td><img src="telas/05-estatisticas.webp" alt="Faturamento e mapa de operações" width="240"></td>
    <td><img src="telas/06-clientes.webp" alt="Clientes com o valor de cada um" width="240"></td>
  </tr>
  <tr><td align="center">Painel</td><td align="center">Faturamento</td><td align="center">Clientes</td></tr>
  <tr>
    <td><img src="telas/07-estoque.webp" alt="Estoque de produtos e serviços" width="240"></td>
    <td><img src="telas/08-perfil-do-negocio.webp" alt="Perfil do negócio" width="240"></td>
    <td><img src="telas/09-configuracoes.webp" alt="Configurações e mensagem do WhatsApp" width="240"></td>
  </tr>
  <tr><td align="center">Estoque</td><td align="center">Perfil do negócio</td><td align="center">Configurações</td></tr>
</table>

### Entrada
<img src="telas/00-entrar.webp" alt="Tela de entrada do Cotton Project" width="240">

## Stack
React Native (Expo) · TypeScript · Supabase / PostgreSQL

## Meu papel
Idealizei, arquitetei e desenvolvi o produto do zero.
