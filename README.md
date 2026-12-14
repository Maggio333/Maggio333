# Arkadiusz Słota

Współzałożyciel [Fabryki AI](https://fabryka.ai/) (dawniej Slayer Labs), niezależnego laboratorium badań nad polskimi modelami językowymi. Odpowiadam za dane, ewaluację, infrastrukturę treningu i inżynierię systemów. Trenujemy modele od zera i publikujemy, co się da: wagi, dane, tokenizery i wyniki, także te, które nie wyszły.

13 lat programowania, w tym 6 komercyjnie (full-stack, .NET, Python).

## Teraz

| Projekt | Co to jest |
|---|---|
| [Slayer1B](https://huggingface.co/spaces/SlayerLab/Slayer1B) | Polsko-angielski model 1B trenowany od zera: wersje 1.00–1.12 i warianty Instruct. Na stronie są wagi, wyniki testów i dane treningowe. |
| [SlayLiq v2 1.7B](https://huggingface.co/SlayerLab/SlayLiq-v2-1.7B-checkpoints) | Model 1.7B w trakcie treningu od zera na naszym tokenizerze 128K. Checkpointy i logi są publiczne. Punktem odniesienia jest [wersja 1](https://huggingface.co/SlayerLab/SlayLiq-1.7B) na architekturze i tokenizerze LFM3. |
| [Slayer of Tokenizers](https://huggingface.co/spaces/SlayerLab/slayer-of-tokenizers-leaderboard) | Ranking tokenizerów na polskim tekście: ile bajtów mieści jeden token i ile to kosztuje. Przyjmuje zgłoszenia z zewnątrz. |
| [Tokenizery Slayer](https://huggingface.co/SlayerLab/slayer-tokenizer-v10-128k-pathpiece) | Nasze tokenizery PathPiece i BPE, od 32K do 256K tokenów. |
| [Polish DynaWord](https://huggingface.co/datasets/SlayerLab/polish-dynaword) | Otwarty polski zbiór tekstów do trenowania modeli. Pozostałe dane są na [profilu SlayerLab](https://huggingface.co/SlayerLab). |

## Mniejsze modele

Wszystkie trenowane od zera.

| Rodzina | Modele |
|---|---|
| GoLLeM 110M (polski) | [v1](https://huggingface.co/Maggio33/GoLLeM-110M-PL), [v2](https://huggingface.co/SlayerLab/GoLLeM-110M-PL-v2), [v3](https://huggingface.co/SlayerLab/GoLLeM-110M-PL-v3), [SFT](https://huggingface.co/SlayerLab/goLLeM-110M-PL-SFT-merged) |
| GoLLeM 45M (polski) | [GoLLeM-45M-PL](https://huggingface.co/SlayerLab/GoLLeM-45M-PL) |
| GoLLeM v4 250M (polski) | [gollem-v4-250m-pl](https://huggingface.co/SlayerLab/gollem-v4-250m-pl) |
| GoLLeM v5, badanie skalowania (angielski) | [16M](https://huggingface.co/Maggio33/GoLLeM-v5-16M), [32M](https://huggingface.co/Maggio33/GoLLeM-v5-32M), [64M](https://huggingface.co/Maggio33/GoLLeM-v5-64M), [128M](https://huggingface.co/Maggio33/GoLLeM-v5-128M), [64M Muon](https://huggingface.co/Maggio33/GoLLeM-v5-64M-Muon-v1), [128M Muon](https://huggingface.co/Maggio33/GoLLeM-v5-128M-Muon-v1) |
| GoLLeM v6 250M (polsko-angielski) | [base](https://huggingface.co/SlayerLab/GoLLeM-v6-250M), [Instruct v1](https://huggingface.co/SlayerLab/GoLLeM-v6-250M-Instruct-v1), [v2](https://huggingface.co/SlayerLab/GoLLeM-v6-250M-Instruct-v2), [v3](https://huggingface.co/SlayerLab/GoLLeM-v6-250M-Instruct-v3) |
| Slayer139 (angielski, 139M) | [base](https://huggingface.co/SlayerLab/Slayer139-base), [1.01](https://huggingface.co/SlayerLab/Slayer139-1.01), [1.01b](https://huggingface.co/SlayerLab/Slayer139-1.01b), [1.02](https://huggingface.co/SlayerLab/Slayer139-1.02) |
| Slayer140M | [A10-balwar](https://huggingface.co/SlayerLab/Slayer140M-A10-balwar) |
| Slayer16M (MoE kontra model gęsty) | [A1M](https://huggingface.co/SlayerLab/Slayer16M-A1M) |
| Slayer9 (9M) | [DQA-9M](https://huggingface.co/SlayerLab/Slayer9-DQA-9M) |
| TOK-AB 250M (trzy modele różniące się tylko tokenizerem) | [A](https://huggingface.co/SlayerLab/TokAB250M-A-slayer1b-tok), [B](https://huggingface.co/SlayerLab/TokAB250M-B-superbpe-v11.1-32k), [C](https://huggingface.co/SlayerLab/TokAB250M-C-bpe-v10-32k) |
| Pollock Mini LM 125M (współautor) | [pollock-mini-lm-125m](https://huggingface.co/SlayerLab/pollock-mini-lm-125m) |
| Mikro-modele | [micro-models](https://github.com/slayerlabs/micro-models): małe GPT na muzyce w notacji ABC i na notatkach z Obsidiana (ok. 2,6M); [slay-piano-gpt](https://github.com/Maggio333/slay-piano-gpt): 0,82M, irlandzka muzyka ludowa |

## Jak pracuję

- Przed eksperymentem zapisuję, jaki wynik zmieni decyzję. Po nim publikuję wynik, nawet gdy jest ujemny ([zasady](https://github.com/slayerlabs/slayer)).
- Zmieniam jedną rzecz naraz i porównuję z własnym, zmierzonym punktem odniesienia.
- Chcę rozumieć od środka: tokenizer, atencję i pętlę treningu najpierw rozbieram na małych modelach, potem skaluję.

## Wcześniej

- Certyfikowany trener Eskadry Bielika: warsztaty z budowy agentów AI (Bielik.AI, SpeakLeash, Google for Developers).
- AI dla budownictwa (2025–2026): systemy BIM/IFC dla konstrukcji stalowych.
- Systemy produkcyjne i ERP, bazy danych (Oracle, PostgreSQL).
- [Rust od zera](https://github.com/Maggio333/Rust-Od-Zera): nauka Rusta pokazana krok po kroku.

## Kontakt

[LinkedIn](https://www.linkedin.com/in/arkadiusz-słota-229551172) · [arkadiusz.slota03@gmail.com](mailto:arkadiusz.slota03@gmail.com) · [Hugging Face](https://huggingface.co/Maggio33) · [Fabryka AI](https://fabryka.ai/)
