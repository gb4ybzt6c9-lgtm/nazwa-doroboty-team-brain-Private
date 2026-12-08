---
working_language: pl
---
# Profil zespołu: DoRoboty.ai (case kursowy)

> **FIKCYJNY CASE KURSOWY (AIPH 3).** DoRoboty.ai, jej ludzie, firmy i liczby są wymyślone na potrzeby kursu. Stan danych: 1 października 2026 (dane zamknięte 30 września 2026). Pozycje oznaczone **[założenie]** nie pochodzą z briefu firmy, tylko są przyjęte na potrzeby pracy zespołu.

- **Zespół i produkt:** Pracujemy nad DoRoboty.ai, polskim portalem pracy dla osób pracujących z AI. Pracodawcy publikują ogłoszenia, kandydaci zakładają bezpłatny profil i aplikują.
- **Odbiorcy:** Pracodawcy (płacą: ogłoszenia na 30 dni, pakiety publikacji, dostęp No Limit) oraz kandydaci (nie płacą). Tych dwóch grup nie mieszamy w analizach.
- **Cel projektu:** Zbadać, dlaczego DoRoboty.ai przestał rosnąć (od czerwca do września 2026 miesięczne wpływy netto stoją na poziomie 420 000 zł, mimo wzrostu liczby kandydatów i aplikacji), i zaproponować rozwiązanie. Cel firmy: ponowny zakup pracodawców z 30% do 60% w ciągu 90 dni. To cel, nie obietnica ani wynik.
- **Jak poznamy postęp:** Canvas oparty na Opportunity Solution Tree i działający prototyp, powiązany z celem ponownego zakupu, z opisem, jak sprawdzić ten związek. **Ustalenie zespołu (2026-11-02):** ponowny zakup raportujemy zawsze także w podziale: nowe firmy (pierwszy zakup) vs wcześniejsi kupujący.
- **Zakres i ograniczenia:** Firma widzi tylko publikacje, aplikacje, zaproszenia, odpowiedzi i wynik pierwszej rozmowy (kontynuacja / odrzucenie). Nie zna decyzji o zatrudnieniu. Brak zdarzenia w eksporcie to brak obserwacji, a nie dowód, że nic się nie wydarzyło. Match Score to ocena tekstów przez LLM (`dr-match-1`), a nie prawdopodobieństwo zatrudnienia.
- **Narzędzia i źródła:** Brief firmy (DR-CTX) i przewodnik po materiałach (DR-GUIDE) z kursu AIPH 3; eksporty CSV (publikacje, aplikacje, zakupy); repozytorium prototypu `github.com/gb4ybzt6c9-lgtm/doroboty-ai`.

## Odpowiedzialności

| Kto | Rola | Odpowiada za |
| --- | --- | --- |
| Andrzej (fikcyjny) | CEO DoRoboty.ai | Zlecenie: zbadać, co zatrzymuje wzrost, i zaproponować rozwiązanie. Odbiór rekomendacji. |
| Dżasta (fikcyjna) | PMka DoRoboty.ai | Pracuje równolegle nad tym samym zadaniem. Jej analiza nie jest kopiowana do naszej pracy. |
| Agnieszka (`gb4ybzt6c9-lgtm`) | Product (uczestniczka kursu) | Discovery i analiza danych, Opportunity Solution Tree, decyzja, co zbudować, prototyp karty praktyka i test A/B. Stewardka tej bazy. |

**[założenie]** Agnieszka jest jedyną realną osobą w zespole, więc nie ma jeszcze drugiej osoby do review (backup). Zobacz [ownership](owners.md).

## Otwarte pytania

- Jak dokładnie liczony jest „ponowny zakup” (okno czasowe, co się liczy): brief podaje tylko 30% → 60%.
- Dlaczego pracodawcy nie kupują ponownie: do zbadania.
- Hipoteza (nie fakt): wzrost średniego Match Score z 68,1 (maj) do 75,9 (czerwiec 2026) po uruchomieniu asystentów może wynikać z pisania tekstów „pod ocenę”, a nie z lepszego dopasowania.

`working_language` ustala język nowych treści zespołu. Nie tłumaczy istniejących źródeł ani nie zmienia języka prywatnego Second Braina.

[Mapa kontekstu](context-entry.md) · [Ownership](owners.md)
