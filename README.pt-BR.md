# ai-ad-disclosure

**Usou IA num anúncio? Veja se precisa avisar.** Um checklist em linguagem simples, frases de aviso prontas e uma skill pra sua IA revisar o anúncio antes de ele ir ao ar.

[English](README.md) · Português

> **Não é orientação jurídica.** É um resumo prático, escrito por quem anuncia, pra quem anuncia. Lei muda e detalhe importa. Confira o texto oficial, ou um advogado, antes de confiar nele.

---

## Por que agora

Desde **21 de dezembro de 2026**, a Pensilvânia exige que o anunciante avise quando usa conteúdo gerado ou modificado por IA que possa enganar sobre o que está sendo vendido. Nova York já exige aviso pra pessoa gerada por IA em anúncio desde **9 de junho de 2026**, e a regra da Califórnia sobre atores sintéticos começa em **1º de janeiro de 2027**.

Se você anuncia nos EUA com imagem, vídeo, voz ou avatar feito por IA, pelo menos uma dessas regras pode te alcançar.

## O que tem aqui

| Arquivo | Pra que serve |
|---|---|
| [`CHECKLIST.pt-BR.md`](CHECKLIST.pt-BR.md) | Dez perguntas pra responder antes de um anúncio com IA ir ao ar. ([EN](CHECKLIST.md)) |
| [`disclosure-lines.md`](disclosure-lines.md) | Frases de aviso prontas, por formato (em inglês, a língua do anúncio). |
| [`laws/`](laws/) | Uma página por lei: o que aciona, o que pede, multa e fontes (em inglês). |
| [`skills/ai-ad-disclosure/`](skills/ai-ad-disclosure/) | Uma skill pro Claude Code, Codex e outras IAs revisarem o anúncio pelo checklist. |

## Resumo

| | Pensilvânia | Nova York | Califórnia |
|---|---|---|---|
| Vale desde | 21/12/2026 | 09/06/2026 | 01/01/2027 |
| O que aciona | Imagem, vídeo ou áudio feito ou bem modificado por IA que dê impressão falsa sobre o produto, quando o anunciante age de propósito, com imprudência grave ou de forma deliberada (anúncio só de texto está fora) | Pessoa gerada por IA ("ator sintético") em anúncio visual, quando você sabe que ela está lá | Anúncio que destaca um ator gerado por IA, incluindo voz |
| O que fazer | Dizer que o anúncio tem conteúdo "modificado ou gerado por inteligência artificial", na primeira vez que ele aparece, no mesmo formato | Avisar de forma visível | Avisar de forma clara e visível |
| Multa máxima | Multa civil de até US$ 3.000 (o texto não diz "por violação") | US$ 1.000, depois US$ 5.000 | A lei não fixa valor; vale a lei californiana de propaganda falsa e de concorrência desleal |

## Começando

**Antes de publicar:** passe pelo [`CHECKLIST.pt-BR.md`](CHECKLIST.pt-BR.md). Leva dois minutos.

**Com uma IA:** copie `skills/ai-ad-disclosure/` pra pasta de skills da sua IA (no Claude Code, `.claude/skills/`) e peça: *"Revise este anúncio quanto ao aviso de IA."* Cole o texto, descreva as imagens e diga onde vai rodar.

## Licença

[MIT](LICENSE).

---

Parte do **ProStart Labs**, feito por **Annie Ramos** · [@annieramos.ai](https://www.instagram.com/annieramos.ai) · [annieramos.ai](https://annieramos.ai)

Eu rodo anúncio feito com IA pro mercado americano todo dia. Como eu monto essa operação é o que eu ensino em [annieramos.ai](https://annieramos.ai).

Se isso te poupou dor de cabeça, deixa uma ⭐ pra outros anunciantes acharem.
