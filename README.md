![Pingo de fone no notebook. No monitor, o veredito da submissão é Accepted.](./assets/estudio.svg)

# Gabriel Alencar

[English](./README.en.md) · [LinkedIn](https://www.linkedin.com/in/gabriel-albuquerque-alencar/) · [Portfólio](https://portfolio-gabriel-ruddy.vercel.app/pt)

Sou desenvolvedor brasileiro com foco em **full stack**. Estudo Ciência da Computação e treino para maratonas de programação.

Faço estágio na **Tucupy**, onde usei TypeScript para implementar a busca de carros no comparador do Auto Feirão. Antes, no **TRT8**, trabalhei com Java, Spring Boot e Angular no GPREC Nacional, sistema de gestão de precatórios da Justiça do Trabalho.

## Projetos

<img src="./assets/acai.svg" width="26" alt="" align="absmiddle"> **[ACaí](https://acai-maratona.vercel.app)** · [Código](https://github.com/Gaalbu/coderats)<br>
O ratinho de fone é o Pingo, mascote do app que criei para treinar com amigos. Todo dia o ACaí sugere um problema de programação e confere as submissões no Codeforces, AtCoder, Beecrowd e CSES.

<img src="./assets/caixa.svg" width="26" alt="" align="absmiddle"> **[De Lá do Pará](https://github.com/Gaalbu/de-la-do-para)** · [Ver teste](https://github.com/Gaalbu/de-la-do-para/blob/0a9b5c5c3f224aebe92d2e19db3168cc582d6fdc/backend/src/test/java/br/com/deladopara/inventory/application/StockReservationIT.java#L166-L198)<br>
O que acontece quando dois clientes disputam o último item da loja? Escrevi um teste de integração com PostgreSQL para verificar que apenas um consegue reservá-lo.

<img src="./assets/tokidachi.svg" width="26" alt="" align="absmiddle"> **[Tokidachi](https://github.com/Gaalbu/tokidachi)** · [Releases](https://github.com/Gaalbu/tokidachi/releases)<br>
Criei uma extensão do GNOME Shell para ver os limites do Claude Code e do Codex no desktop Linux. Um coletor em Java alimenta o painel.

<img src="./assets/ponte.svg" width="26" alt="" align="absmiddle"> **[LocalBridge](https://github.com/Gaalbu/LocalBridge)** · [Descoberta](https://github.com/Gaalbu/LocalBridge/blob/b17c436187b42bb836a69698bf037bde118ad3e4/lib/data/network/discovery/lan_discovery.dart#L34-L65)<br>
Desenvolvi um app em Flutter para enviar arquivos entre Android e Linux pela rede local. Os aparelhos se encontram por mDNS e transferem os arquivos sem passar pela nuvem.

## Contribuições open source

- **[TabNews](https://github.com/filipedeschamps/tabnews.com.br/pull/2078)** · Corrigi a indicação de tempo das publicações quando o relógio do dispositivo está errado.
- **[T3 Code](https://github.com/pingdotgg/t3code/pull/53561)** · Limitei a espera por downloads travados do Homebrew durante atualizações.
- **[ai-memory](https://github.com/akitaonrails/ai-memory/pull/597)** · Corrigi uma falha na migração no Windows causada por um arquivo que o próprio processo mantinha aberto.

[Outros PRs aceitos](https://github.com/search?q=author%3AGaalbu+is%3Apr+is%3Amerged+is%3Apublic+-user%3AGaalbu&type=pullrequests)

## Desafio do Pingo

O Pingo tem cinco testes independentes que levam **2, 2, 2, 3 e 3 segundos**. Ele tem duas máquinas e cada uma roda um teste por vez. Dá para terminar tudo em **6 segundos**?

<details>
<summary>Ver a resposta</summary>

**Sim.** Uma máquina roda os dois testes de 3 segundos e a outra roda os três de 2. Se ambas começarem pelos testes de 3 segundos, o último teste só termina aos 7.

<img src="./assets/testes.svg" width="360" alt="A executa 3 + 3 segundos. B executa 2 + 2 + 2 segundos.">

</details>
