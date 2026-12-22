![Pingo wearing headphones at his laptop, with Accepted on the monitor.](./assets/estudio.svg)

# Gabriel Alencar

[Português](./README.md) · [LinkedIn](https://www.linkedin.com/in/gabriel-albuquerque-alencar/) · [Portfolio](https://portfolio-gabriel-ruddy.vercel.app/en)

I’m a **full-stack developer** based in Brazil with a focus on **backend** engineering. I study computer science and train for programming contests.

I’m a software engineering intern at **Tucupy**. I used TypeScript to build the search feature in Auto Feirão’s car comparison tool. Previously, I worked with Java, Spring Boot and Angular at **TRT8** on GPREC Nacional, a system Brazilian labor courts use to manage court-ordered payments.

## Projects

<img src="./assets/acai.svg" width="26" alt="" align="absmiddle"> **[ACaí](https://acai-maratona.vercel.app)** · [Source](https://github.com/Gaalbu/coderats)<br>
The mouse in headphones is Pingo, the mascot of the app I built to practice with friends. ACaí suggests a daily coding problem and checks submissions on Codeforces and AtCoder.

<img src="./assets/caixa.svg" width="26" alt="" align="absmiddle"> **[De Lá do Pará](https://github.com/Gaalbu/de-la-do-para)** · [View test](https://github.com/Gaalbu/de-la-do-para/blob/0a9b5c5c3f224aebe92d2e19db3168cc582d6fdc/backend/src/test/java/br/com/deladopara/inventory/application/StockReservationIT.java#L166-L198)<br>
What happens when two shoppers try to buy the last item? I wrote a PostgreSQL integration test for this store’s checkout to verify that only one reservation goes through.

<img src="./assets/tokidachi.svg" width="26" alt="" align="absmiddle"> **[Tokidachi](https://github.com/Gaalbu/tokidachi)** · [Releases](https://github.com/Gaalbu/tokidachi/releases)<br>
I built a GNOME Shell extension and a Java collector to keep an eye on Claude Code and Codex usage limits from my Linux desktop.

<img src="./assets/ponte.svg" width="26" alt="" align="absmiddle"> **[LocalBridge](https://github.com/Gaalbu/LocalBridge)** · [Discovery](https://github.com/Gaalbu/LocalBridge/blob/b17c436187b42bb836a69698bf037bde118ad3e4/lib/data/network/discovery/lan_discovery.dart#L34-L65)<br>
I built a Flutter app for transferring files between Android and Linux on a local network. Devices find each other over mDNS and send files directly, without cloud storage.

## Open source contributions

- **[TabNews](https://github.com/filipedeschamps/tabnews.com.br/pull/2078)** · Fixed relative timestamps when a reader’s device clock is off.
- **[T3 Code](https://github.com/pingdotgg/t3code/pull/53561)** · Added timeouts so stalled Homebrew downloads don’t block updates indefinitely.
- **[ai-memory](https://github.com/akitaonrails/ai-memory/pull/597)** · Fixed a Windows migration crash caused by the process holding a lock on its own file.

[View merged pull requests](https://github.com/search?q=author%3AGaalbu+is%3Apr+is%3Amerged+is%3Apublic+-user%3AGaalbu&type=pullrequests)

## Pingo’s challenge

Pingo has five independent tests that take **2, 2, 2, 3 and 3 seconds**. Two machines can run in parallel, each running one test at a time. Can they finish in **6 seconds**?

<details>
<summary>Show the answer</summary>

**Yes.** One machine runs both 3-second tests while the other runs all three 2-second tests. That splits 12 seconds of work evenly. Starting both machines with a 3-second test would take 7 seconds instead.

<img src="./assets/testes.svg" width="360" alt="A runs 3 + 3 seconds. B runs 2 + 2 + 2 seconds.">

</details>
