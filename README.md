<p align="center">
<a href="https://itsnjstyle27.github.io"><picture>
<source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/banner-phone-dark.svg">
<source media="(max-width: 600px)" srcset="assets/banner-phone-light.svg">
<source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
<img src="assets/banner-light.svg" width="100%" alt="Neerav Mishra. I build software that proves it works. Results from my projects: ticketforge, 200 buyers, 1 seat: 1 winner; loomcart, 154 tests, unit to end-to-end; darkrai, held-out tool choice: 100%; healthsync, 200+ backend tests; squirtle, 2,000 buyers, 100 units: 0 oversold; moraine, lake ranked 3rd of 570 before it burst.">
</picture></a>
</p>

<p align="center">
<a href="https://itsnjstyle27.github.io"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/button-portfolio-dark.svg"><img src="assets/button-portfolio-light.svg" height="32" alt="Portfolio"></picture></a>&nbsp;
<a href="https://itsnjstyle27.github.io/assets/Neerav-Mishra-Resume.pdf"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/button-resume-dark.svg"><img src="assets/button-resume-light.svg" height="32" alt="Resume"></picture></a>&nbsp;
<a href="https://www.linkedin.com/in/neerav-mishra-39a779323"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/button-linkedin-dark.svg"><img src="assets/button-linkedin-light.svg" height="32" alt="LinkedIn"></picture></a>&nbsp;
<a href="mailto:itsnjstyle27@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/button-email-dark.svg"><img src="assets/button-email-light.svg" height="32" alt="Email"></picture></a>
</p>

I'm Neerav, a student at ABV-IIITM Gwalior. I build backend systems and applied machine learning, and I like problems where being almost right isn't enough: selling a seat once, charging a card once, or knowing when an AI answer is wrong. Each number below links to the test or benchmark it came from.

I'm looking for a remote internship in software or backend engineering: [itsnjstyle27@gmail.com](mailto:itsnjstyle27@gmail.com)

## Featured projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/itsnjstyle27/ticketforge"><img src="assets/ticketforge.webp" alt="TicketForge seat map with two seats selected"></a>

### [TicketForge](https://github.com/itsnjstyle27/ticketforge)

Ticket sales for the minute a big event opens, when hundreds of people want the same seat. PostgreSQL row locks, always taken in the same order, decide who gets it.

**200 simultaneous claims on one seat: 1 won and 199 were refused cleanly.** 500 overlapping group bookings ran without a deadlock. [Race tests](https://github.com/itsnjstyle27/ticketforge#how-it-is-shown-to-be-correct)

`TypeScript` `Fastify` `PostgreSQL` `Redis` `Socket.IO` `React`

</td>
<td width="50%" valign="top">
<a href="https://github.com/itsnjstyle27/loomcart"><img src="assets/loomcart.webp" alt="LoomCart fashion store home page"></a>

### [LoomCart](https://github.com/itsnjstyle27/loomcart)

A fashion store that learns each shopper's taste and says why it picked every item. It has Razorpay checkout, a back office, and A/B tests that compare the recommendations with plain popularity.

**154 automated tests**: 86 unit, 46 integration on a real PostgreSQL, 22 end to end in a browser. [Tests](https://github.com/itsnjstyle27/loomcart/tree/main/tests)

`TypeScript` `Next.js` `PostgreSQL` `Prisma` `Redis`

</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/itsnjstyle27/darkrai"><img src="assets/darkrai.webp" alt="Darkrai answering a revenue question with a checked result"></a>

### [Darkrai](https://github.com/itsnjstyle27/darkrai)

An AI agent that checks every answer before showing it, and learns from experience which tool to use. It runs offline on its own fine-tuned 22M-parameter model.

**Right tool on the first try in 100% of held-out tasks**, up from 89.7% before training. Wrong answers marked as verified fell from 16.2% to 2.0%. [Results](https://github.com/itsnjstyle27/darkrai#results)

`Python` `PyTorch` `FastAPI` `React` `TypeScript`

</td>
<td width="50%" valign="top">
<a href="https://github.com/itsnjstyle27/HealthSync"><img src="assets/healthsync.webp" alt="HealthSync follow-ups read from scanned reports"></a>

### [HealthSync](https://github.com/itsnjstyle27/HealthSync)

One place for a patient's records from different hospitals, shared with a doctor by QR code or OTP. I built sign-in, the dashboards, the scanner that reads reports offline, and the follow-up reminders it creates.

**200+ backend tests.** Made with [Ayush Pratap Singh](https://github.com/AYUSH-P-SINGH), who built insurance claims and the AI assistant. [Tests](https://github.com/itsnjstyle27/HealthSync/tree/main/Backend/tests)

`Node.js` `Express` `MongoDB` `React` `Tesseract.js`

</td>
</tr>
</table>

## More projects

<a href="https://itsnjstyle27.github.io/moraine/"><img src="assets/moraine-map.webp" width="100%" alt="Moraine's live map of Himalayan glacial lakes, coloured by flood risk"></a>

<sub>Moraine's live map: each dot is a glacial lake, coloured by flood risk. Satellite image: Sentinel-2 cloudless 2024 by EOX IT Services GmbH (contains modified Copernicus Sentinel data 2024).</sub>

| Project | What it does | Result |
|:--|:--|:--|
| **[Squirtle](https://github.com/itsnjstyle27/squirtle)**<br>Go, gRPC, Kafka | 10-minute grocery delivery split into 9 services | 2,000 simulated buyers raced for 100 units and [none were oversold](https://github.com/itsnjstyle27/squirtle#tests-and-results). [Killing the payment service](https://github.com/itsnjstyle27/squirtle/blob/main/tests/chaos/kill_payment.py) mid-checkout never charged anyone twice |
| **[Moraine](https://github.com/itsnjstyle27/moraine)**<br>Python, LightGBM, React | Maps 599 Himalayan glacial lakes from satellite images and ranks their flood risk. **[Open the live map](https://itsnjstyle27.github.io/moraine/)** | Using only earlier data, it ranked South Lhonak [3rd of 570 lakes](https://github.com/itsnjstyle27/moraine#results) before it burst |
| **[counterfact](https://github.com/itsnjstyle27/counterfact)**<br>Python, PyTorch | Estimates how a new recommender would perform from the logs of an old one | On [26.9M real recommendation logs](https://github.com/itsnjstyle27/counterfact#findings), telling its model which item was shown cut the error from 15.0% to 6.7% |
| **[DIGI-SUSTAIN](https://github.com/SK8-infi/digi-sustain-2026)**<br>React, Vite | Website for ABV-IIITM's international conference, made with [@aayuxsh326](https://github.com/aayuxsh326) and [@SK8-infi](https://github.com/SK8-infi) | [Live on the institute's domain](https://digisustain.iiitm.ac.in) |

## Open source

**60 merged pull requests in 15 repositories**, all reviewed by the projects' maintainers.

| Project | Merged | One of them |
|:--|:--|:--|
| **Kubescape**, Kubernetes security scanner | [26](https://github.com/search?type=pullrequests&q=org%3Akubescape+author%3Aitsnjstyle27+is%3Apr+is%3Amerged) | [Stopped scans from printing the credentials in a repository link](https://github.com/kubescape/kubescape/pull/7284) |
| **SageMath**, mathematics software | [11](https://github.com/sagemath/sage/pulls?q=is%3Apr+author%3Aitsnjstyle27+is%3Amerged) | [Fixed a crash when drawing from an empty distribution](https://github.com/sagemath/sage/pull/43423) |
| **PipeCD**, continuous delivery | [7](https://github.com/pipe-cd/pipecd/pulls?q=is%3Apr+author%3Aitsnjstyle27+is%3Amerged) | [Showed why Terraform failed in plan previews and drift detection](https://github.com/pipe-cd/pipecd/pull/7868) |
| **OpenMRS**, medical records | [5](https://github.com/search?type=pullrequests&q=org%3Aopenmrs+author%3Aitsnjstyle27+is%3Apr+is%3Amerged) | [Kept the value 0 in a numeric search](https://github.com/openmrs/openmrs-esm-cohortbuilder-app/pull/777) |

The other 11 are in Headlamp, Qwik, MDN Web Docs, Music Blocks, Nuxt UI and two AOSSIE projects. [See every pull request](https://github.com/search?type=pullrequests&q=author%3Aitsnjstyle27+is%3Apr+is%3Amerged+-user%3Aitsnjstyle27+-user%3ASK8-infi+-user%3Asinghsrijan46) or [read my notes on them](https://github.com/itsnjstyle27/open-source-contributions).

## Stack

<table>
<tr><td><b>Languages</b></td><td><img src="https://img.shields.io/badge/Go-21262d?style=flat-square&logo=go&logoColor=00ADD8" alt="Go"> <img src="https://img.shields.io/badge/TypeScript-21262d?style=flat-square&logo=typescript&logoColor=3178C6" alt="TypeScript"> <img src="https://img.shields.io/badge/Python-21262d?style=flat-square&logo=python&logoColor=4B8BBE" alt="Python"> <img src="https://img.shields.io/badge/JavaScript-21262d?style=flat-square&logo=javascript&logoColor=F7DF1E" alt="JavaScript"></td></tr>
<tr><td><b>Backend</b></td><td><img src="https://img.shields.io/badge/Node.js-21262d?style=flat-square&logo=nodedotjs&logoColor=5FA04E" alt="Node.js"> <img src="https://img.shields.io/badge/Fastify-21262d?style=flat-square&logo=fastify&logoColor=FFFFFF" alt="Fastify"> <img src="https://img.shields.io/badge/Express-21262d?style=flat-square&logo=express&logoColor=FFFFFF" alt="Express"> <img src="https://img.shields.io/badge/FastAPI-21262d?style=flat-square&logo=fastapi&logoColor=05998B" alt="FastAPI"> <img src="https://img.shields.io/badge/Socket.IO-21262d?style=flat-square&logo=socketdotio&logoColor=FFFFFF" alt="Socket.IO"> <img src="https://img.shields.io/badge/Kafka-21262d?style=flat-square&logo=apachekafka&logoColor=FFFFFF" alt="Kafka"></td></tr>
<tr><td><b>Data</b></td><td><img src="https://img.shields.io/badge/PostgreSQL-21262d?style=flat-square&logo=postgresql&logoColor=6A9BE8" alt="PostgreSQL"> <img src="https://img.shields.io/badge/Redis-21262d?style=flat-square&logo=redis&logoColor=FF4438" alt="Redis"> <img src="https://img.shields.io/badge/MongoDB-21262d?style=flat-square&logo=mongodb&logoColor=47A248" alt="MongoDB"> <img src="https://img.shields.io/badge/Prisma-21262d?style=flat-square&logo=prisma&logoColor=FFFFFF" alt="Prisma"></td></tr>
<tr><td><b>Frontend</b></td><td><img src="https://img.shields.io/badge/React-21262d?style=flat-square&logo=react&logoColor=61DAFB" alt="React"> <img src="https://img.shields.io/badge/Next.js-21262d?style=flat-square&logo=nextdotjs&logoColor=FFFFFF" alt="Next.js"> <img src="https://img.shields.io/badge/Tailwind%20CSS-21262d?style=flat-square&logo=tailwindcss&logoColor=06B6D4" alt="Tailwind CSS"> <img src="https://img.shields.io/badge/Vite-21262d?style=flat-square&logo=vite&logoColor=9499FF" alt="Vite"></td></tr>
<tr><td><b>Machine learning</b></td><td><img src="https://img.shields.io/badge/PyTorch-21262d?style=flat-square&logo=pytorch&logoColor=EE4C2C" alt="PyTorch"> <img src="https://img.shields.io/badge/Hugging%20Face-21262d?style=flat-square&logo=huggingface&logoColor=FFD21E" alt="Hugging Face"> <img src="https://img.shields.io/badge/scikit--learn-21262d?style=flat-square&logo=scikitlearn&logoColor=F7931E" alt="scikit-learn"> <img src="https://img.shields.io/badge/NumPy-21262d?style=flat-square&logo=numpy&logoColor=4DABCF" alt="NumPy"></td></tr>
<tr><td><b>Tests and operations</b></td><td><img src="https://img.shields.io/badge/Docker-21262d?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker"> <img src="https://img.shields.io/badge/GitHub%20Actions-21262d?style=flat-square&logo=githubactions&logoColor=2088FF" alt="GitHub Actions"> <img src="https://img.shields.io/badge/Vitest-21262d?style=flat-square&logo=vitest&logoColor=6E9F18" alt="Vitest"> <img src="https://img.shields.io/badge/Jest-21262d?style=flat-square&logo=jest&logoColor=C21325" alt="Jest"> <img src="https://img.shields.io/badge/pytest-21262d?style=flat-square&logo=pytest&logoColor=0A9EDC" alt="pytest"> <img src="https://img.shields.io/badge/OpenTelemetry-21262d?style=flat-square&logo=opentelemetry&logoColor=F5A800" alt="OpenTelemetry"> <img src="https://img.shields.io/badge/Prometheus-21262d?style=flat-square&logo=prometheus&logoColor=E6522C" alt="Prometheus"> <img src="https://img.shields.io/badge/Grafana-21262d?style=flat-square&logo=grafana&logoColor=F46800" alt="Grafana"></td></tr>
</table>
