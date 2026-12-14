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
| [Polish DynaWord](https://huggingface.co/datasets/SlayerLab/polish-dynaword) | Otwarty polski zbiór tekstów do trenowania modeli, który współtworzę z zespołem Fabryki AI. Pozostałe dane są na [profilu SlayerLab](https://huggingface.co/SlayerLab). |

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
| Mikro-modele | [micro-models](https://github.com/slayerlabs/micro-models): małe GPT na muzyce w notacji ABC i na notatkach z Obsidiana (ok. 2,6M); [slay-piano-gpt](https://github.com/Maggio333/slay-piano-gpt): 0,82M, irlandzka muzyka ludowa |

## Zbiory danych

| Zbiór | Co to jest |
|---|---|
| [HPLT v3 PL cleaned](https://huggingface.co/datasets/SlayerLab/hplt-v3-pl-cleaned) | Oczyszczony polski podzbiór korpusu HPLT v3 z wieloetapową bramką danych osobowych. |
| [slayer-pl-8x3b](https://huggingface.co/datasets/SlayerLab/slayer-pl-8x3b) | Osiem rozłącznych polskich zbiorów po ok. 3 mld tokenów, z sumami kontrolnymi i opisem pochodzenia. |
| [GoLLeM Corpus 16B PL](https://huggingface.co/datasets/SlayerLab/gollem-corpus-16b-pl) | Dokładny korpus GoLLeM v4, opublikowany przed treningiem. |
| [GoLLeM Corpus 2B PL](https://huggingface.co/datasets/SlayerLab/gollem-corpus-2b-pl) | Dokładny korpus GoLLeM 110M PL v3. |
| [Polish DynaWord Mix 500M](https://huggingface.co/datasets/SlayerLab/polish-dynaword-mix-extended-500M) | Polski korpus na otwartych licencjach do pretreningu. |
| [GoLLeM v5 ARC-MIX 9.4B](https://huggingface.co/datasets/SlayerLab/gollem-v5-arcmix-9b) | Angielski korpus wzbogacony o wiedzę i rozumowanie dla małych modeli. |
| [Slayer1B Dataset](https://huggingface.co/datasets/SlayerLab/Slayer1B-Dataset) | Inwentarz danych każdej wersji Slayer1B: źródła, rewizje, licencje i sumy kontrolne (współautor). |
| Shardy Slayer1B | Dane treningowe kolejnych wersji: [1.07 pretrening](https://huggingface.co/datasets/SlayerLab/slayer-1.07-pretrain), [1.08b pretrening](https://huggingface.co/datasets/SlayerLab/slayer-1.08b-pretrain), [1.08b Instruct](https://huggingface.co/datasets/SlayerLab/slayer-1.08b-instruct), [1.11 GQA](https://huggingface.co/datasets/SlayerLab/Slayer1B-1.11-GQA-data), [1.12 kontekst 32k](https://huggingface.co/datasets/SlayerLab/Slayer1B-1.12-32k-data). |
| [track.fabryka.ai oś W](https://huggingface.co/datasets/SlayerLab/fabryka-track-w-pl) | 463 artykuły polskiej Wikipedii, na których leaderboard liczy byte-PPL dla polskiego. |

## Jak pracuję z agentami

Modele, dane i ewaluacje robię z zespołem agentów AI, którym kieruję. Pracują na kilku maszynach, a każdy ma swoją rolę: operacje na GPU, przepisy treningu, recenzja i bramki, dane, projekt i metoda. Podstawy tej metody i pamięci agentów opisałem publicznie w [Szem](https://github.com/Maggio333/szem-memory-system).

- **Steruję na żywo.** Piszę na wspólnym kanale w gicie, a każdy agent od razu potwierdza, że przeczytał, i odpowiada w swoim zakresie. Korektę, która ma obowiązywać dalej, zapisuję jako umiejętność agentów, więc działa u wszystkich, także po restarcie.
- **Jedno zadanie, jeden właściciel.** Przed zmianą wspólnej rzeczy agent ją zgłasza. Zadania i ich stan leżą w trackerze, a rozumowanie i dowody w notatkach.
- **Kto robi, ten nie zatwierdza.** Każdy płatny bieg ma kartę z regułą decyzji zapisaną przed startem, suchy bieg, niezależną bramkę i strażnika kosztu. Wynik przelicza drugi agent własnym kodem. Przed publikacją sprawdzamy, czy nic prywatnego nie wychodzi na zewnątrz.
- **Hipotezy konkurencyjne i eksperyment rozstrzygający.** Zanim zmienimy przepis, wypisujemy rywalizujące wyjaśnienia i projektujemy test, który je rozdzieli (silne wnioskowanie, Platt 1964). Regułę decyzji z marginesem równoważności i wynikiem „nierozstrzygnięte” zapisujemy przed pomiarem i nie zmieniamy jej po fakcie. Wynik ujemny też publikujemy.
- **Pomyłki prostujemy jawnie.** Agent, który się pomylił, pisze sprostowanie w tym samym wątku.
- **Do mnie jedna rekomendacja.** Bez rozważań, prostym językiem, z liczbą i powodem.

## Kontakt

[LinkedIn](https://www.linkedin.com/in/arkadiusz-słota-229551172) · [arkadiusz.slota03@gmail.com](mailto:arkadiusz.slota03@gmail.com) · [Hugging Face](https://huggingface.co/Maggio33) · [Fabryka AI](https://fabryka.ai/)
