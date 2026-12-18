<p align="center">
  <img src="assets/icon.png" alt="ZeroLINC" width="150">
</p>

<h1 align="center">ZeroLINC</h1>

<p align="center">
  <b>Training-free local classification of security incident reports.</b><br>
  Built at <a href="https://ai-horizon-labs.github.io/">AI Horizon Labs</a>.
</p>

Security operations centers must classify large volumes of incident reports. Recent work automates this by prompting commercial large language models, which charge per call and receive sensitive incident data, or locally hosted models with billions of parameters, which demand a GPU server.

ZeroLINC is an open-source tool that lets a SOC or CSIRT analyst assign each incoming report to one of 12 NIST categories on a single local GPU, with no gradient training and no external API. Its instance-memory engine labels each ticket by similarity to the nearest already-labeled tickets, and a second engine works with no labeled data at all.

## What the evaluation measured

| | |
|---|---|
| Mean test accuracy with 89 labeled tickets | 90.8%, in a range of 89.2 to 92.5% over five splits |
| With only 10 labeled tickets | 77.6%, above the best run with no labels (70.9%) |
| Training the model instead | 89.5% with a contrastive fine-tune, 76.1% with full fine-tuning |
| Classifying the 182 expert-labeled tickets | 8.0 s, 0.35 Wh and 0.9 GB of VRAM with the default zero-shot engine |

The tool was presented at SBSeg 2026, in the tools track (Salão de Ferramentas).

## The paper page

The project page has the findings as animated figures, the abstract, the links and the citation.

<p align="center">
  <a href="https://zerolinc-br.github.io/">
    <img src="assets/page.png" alt="Project page of ZeroLINC" width="720">
  </a>
</p>

## Repositories

<table>
<tr>
<td width="300" valign="middle">
<a href="https://github.com/CristhianKapelinski/zerolinc"><img src="assets/icon.png" alt="zerolinc" width="120"></a>
</td>
<td valign="middle">
<a href="https://github.com/CristhianKapelinski/zerolinc"><b>zerolinc</b></a><br>
The tool and the experiments of the paper. It stays at its original address because the published paper cites it.
</td>
</tr>
<tr>
<td width="300" valign="middle">
<a href="https://github.com/ZeroLINC-BR/zerolinc-br.github.io"><img src="assets/page.png" alt="zerolinc-br.github.io" width="280"></a>
</td>
<td valign="middle">
<a href="https://github.com/ZeroLINC-BR/zerolinc-br.github.io"><b>zerolinc-br.github.io</b></a><br>
The source of the project page, in English, Portuguese and Spanish.
</td>
</tr>
</table>

## People

We work at [AI Horizon Labs](https://ai-horizon-labs.github.io/), a research group on
artificial intelligence and software engineering at the Universidade Federal do Pampa
(UNIPAMPA), on the Alegrete campus in Rio Grande do Sul, Brazil.

<table>
<tr>
<td width="140" valign="top" align="center">
<a href="https://github.com/CristhianKapelinski"><img src="https://github.com/CristhianKapelinski.png?size=200" width="120" alt="Cristhian Kapelinski"></a>
</td>
<td valign="top">
<b>CRISTHIAN KAPELINSKI</b> works on security, privacy, and machine learning at AI Horizon Labs, Universidade Federal do Pampa (UNIPAMPA). He has held research fellowships with the Brazilian National Research and Education Network (RNP), where he led the AnonShield and AnonLFI pseudonymization frameworks, with the Instituto Tecnológico de Aeronáutica (ITA), and with the LARC laboratory of the University of São Paulo (USP). His interests include privacy and memorization in language models, their use in security operations and the attacks against them, and large-scale measurement of software ecosystems.
<br><br>
<a href="https://orcid.org/0009-0005-5750-022X">ORCID</a> ·
<a href="http://lattes.cnpq.br/0100277568164430">Lattes</a> ·
<a href="https://scholar.google.com/citations?user=lV1lq-0AAAAJ">Scholar</a> ·
<a href="https://github.com/CristhianKapelinski">GitHub</a> ·
<a href="https://www.linkedin.com/in/cristhiankapelinski">LinkedIn</a>
</td>
</tr>
<tr>
<td width="140" valign="top" align="center">
<a href="https://github.com/inari18"><img src="https://github.com/inari18.png?size=200" width="120" alt="Beatriz Machado"></a>
</td>
<td valign="top">
<b>BEATRIZ MACHADO</b> works on cybersecurity research at AI Horizon Labs, Universidade Federal do Pampa (UNIPAMPA), on vulnerability analysis, data anonymization, and the use of language models to automate security work. She was a research fellow with the Brazilian National Research and Education Network (RNP), and wrote MulitaMiner, which turns the heterogeneous reports of security scanners into structured records with the help of language models. That work received second place for best paper at WRSeg 2025.
<br><br>
<a href="https://orcid.org/0009-0002-2750-0323">ORCID</a> ·
<a href="http://lattes.cnpq.br/6591374203213574">Lattes</a> ·
<a href="https://github.com/inari18">GitHub</a> ·
<a href="https://www.linkedin.com/in/beatriz18/">LinkedIn</a>
</td>
</tr>
<tr>
<td width="140" valign="top" align="center">
<a href="https://github.com/diegokreutz"><img src="https://github.com/diegokreutz.png?size=200" width="120" alt="Diego Kreutz"></a>
</td>
<td valign="top">
<b>DIEGO KREUTZ</b> is a professor and researcher at AI Horizon Labs, Universidade Federal do Pampa (UNIPAMPA), where he has taught since 2008 and coordinates the group. He received the B.S. degree in computer science and the M.Sc. degrees in production engineering and in informatics from the Universidade Federal de Santa Maria (UFSM), and the Ph.D. degree in computing, and has carried out research at the University of Lisbon, the University of Luxembourg and Monash University. His interests include cybersecurity and adversarial AI, language models, AutoML, distributed systems and networks, and software artifact engineering.
<br><br>
<a href="https://orcid.org/0000-0003-0830-0238">ORCID</a> ·
<a href="http://lattes.cnpq.br/2781747995973774">Lattes</a> ·
<a href="https://scholar.google.com/citations?user=JcL8biEAAAAJ">Scholar</a> ·
<a href="https://github.com/diegokreutz">GitHub</a> ·
<a href="https://www.linkedin.com/in/diegokreutz/">LinkedIn</a>
</td>
</tr>
</table>

Lattes is the Brazilian national registry of researcher CVs, maintained by CNPq, the federal
research council.

## Citing

```bibtex
@inproceedings{kapelinski2026zerolinc,
  author    = {Cristhian Kapelinski and Beatriz Machado and Diego Kreutz},
  title     = {ZeroLINC: Training-Free Local Classification of Security Incident Reports},
  booktitle = {Anais Estendidos do XXVI Simp{\'o}sio Brasileiro de Ciberseguran{\c{c}}a},
  location  = {Arma{\c{c}}{\~a}o dos B{\'u}zios/RJ},
  year      = {2026},
  pages     = {270--279},
  publisher = {SBC},
  address   = {Porto Alegre, RS, Brasil},
  doi       = {10.5753/sbseg_estendido.2026.33502},
  url       = {https://sol.sbc.org.br/index.php/sbseg_estendido/article/view/44474}
}
```
