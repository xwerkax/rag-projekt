# rag-projekt

Generowanie wspomagane wyszukiwaniem (RAG) dla języka polskiego: kontrolowane porównanie komponentów potoku RAG (wyszukiwanie, opcjonalny reranking, generacja) na polskich danych.

Projekt zaliczeniowy, grupa nr 10 (Weronika Krauz, Michał Szewczyk, Adam Krawczyk).

## Pytania badawcze

- **RQ1:** Jak różne metody wyszukiwania (BM25 z lematyzacją i bez, wielojęzyczne i polskie embeddingi, hybryda) wypadają na polskich danych?
- **RQ2:** Czy polskie modele językowe (np. Bielik, PLLuM) generują w RAG lepsze odpowiedzi niż modele wielojęzyczne o podobnej wielkości, przy tym samym kontekście?
- **RQ3:** Jak różne rodzaje kontekstu (poprawny, nieistotny, sprzeczny z prawidłową odpowiedzią, pusty) wpływają na jakość odpowiedzi i skłonność do odmowy oraz czy wpływają na wszystkie modele w ten sam sposób?

## Eksperymenty

| Nr | RQ | Co zmieniamy | Miary |
|---|---|---|---|
| E0 | – | baseline: BM25 + jeden model generatywny | Recall@k, poprawność |
| E1 | RQ1 | metoda wyszukiwania (BM25 bez/z lematyzacją, embeddingi, hybryda) | Recall@k, MRR, nDCG@10 |
| E2 | RQ1 | reranking cross-encoderem (opcjonalnie) | jak w E1 |
| E3 | RQ2 | model generatywny (polskie i wielojęzyczne) | poprawność, wierność kontekstowi |
| E4 | RQ3 | rodzaj kontekstu (poprawny, nieistotny, sprzeczny, pusty) | poprawność, wierność, odsetek odmów |
| E5 | – | ocena ręczna vs. LLM-as-a-judge | κ Cohena |

## Struktura repozytorium

```
rag-projekt/
├── configs/          # konfiguracje eksperymentów (YAML)
├── data/             # dane (poza gitem)
├── results/          # wyniki przebiegów (JSONL/CSV)
├── scripts/          # skrypty uruchamiające eksperymenty (run_e0.py, ...)
├── src/ragpl/
│   ├── types.py      # wspólne struktury danych
│   ├── config.py     # wczytywanie konfiguracji
│   ├── data.py       # wczytywanie PolQA, podkorpus, podzbiory
│   ├── retrieval/    # bm25, lemmatize, dense, hybrid, rerank
│   ├── perturb.py    # warianty kontekstu dla E4
│   ├── generation.py # prompt i backend LLM
│   ├── eval/         # metryki wyszukiwania i generacji, judge, zgodność
│   └── logging_utils.py
├── requirements.txt
└── README.md
```

## Instalacja

Wymagania: Python 3.11+, Git.

```bash
git clone https://github.com/xwerkax/rag-projekt.git
cd rag-projekt

python -m venv .venv
source .venv/bin/activate          # macOS/Linux
# .venv\Scripts\Activate.ps1       # Windows PowerShell

pip install -r requirements.txt
```

Test środowiska:

```bash
python -c "import datasets, sentence_transformers, faiss, rank_bm25, spacy; print('OK')"
```

Opcjonalnie (lematyzacja i modele lokalne):

```bash
python -m spacy download pl_core_news_md   # lematyzacja spaCy
# Ollama: instalacja ze strony ollama.com, następnie np. `ollama pull <model>`
```

Uwaga: biblioteki (zwłaszcza PyTorch) zajmują kilka GB, a modele językowe 7B kolejne kilka do kilkunastu GB każdy. Przed instalacją sprawdź wolne miejsce na dysku (`df -h /`).

## Dane

Podstawą eksperymentów jest zbiór **PolQA** (polskie pytania, fragmenty tekstu i odpowiedzi), pobierany z Hugging Face przez bibliotekę `datasets`.

```python
from datasets import load_dataset
ds = load_dataset("ipipan/polqa")   # nazwę i konfigurację zbioru potwierdzić na Hugging Face
```

Dane nie są przechowywane w repozytorium (katalog `data/` jest w `.gitignore`). Eksperymenty działają na podkorpusie i podzbiorach pytań losowanych ze stałym ziarnem.

## Uruchamianie eksperymentów

Parametry każdego eksperymentu (model, k, ziarno losowości, rozmiar podzbioru) są zapisane w pliku konfiguracyjnym w `configs/`.

```bash
python scripts/run_e0.py configs/e0.yaml
python scripts/run_e1.py configs/e1_bm25_lemma.yaml
```

Wyniki zapisywane są do `results/` w formacie JSONL/CSV. Generacja odbywa się z temperaturą 0 i wspólnym promptem dla wszystkich modeli.

*Stan implementacji: w trakcie realizacji. Skrypty i konfiguracje będą dodawane w miarę postępu prac.*

## Praca w zespole

- Każdy pracuje na własnej gałęzi (`git checkout -b nazwa-galezi`), zmiany trafiają do `main` przez Pull Request.
- Przed rozpoczęciem pracy: `git pull origin main`.
- Dane, klucze API (`.env`) i duże pliki wyników nie są commitowane.

## Literatura i sprawozdanie

Przegląd literatury i opis projektu eksperymentów znajdują się w sprawozdaniu (plik `.tex`).
