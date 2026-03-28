# Backlog wykonawczy: API Auth + CRUD Platform

> Source Plan: `plans/api-auth-crud-implementation-plan.md`
> Source PRD: `docs/prd-api-auth-crud.md`

## Zasady priorytetyzacji

- Priorytet realizacji: `P0` (blokujace), `P1` (wysokie), `P2` (uzupelniajace).
- Kolejnosc wykonania respektuje zaleznosci techniczne i wartosc biznesowa.
- Kazde zadanie jest zamkniete dopiero po przejsciu testow jednostkowych/integracyjnych, jesli wymagane.

---

## Kolejnosc realizacji (high-level)

1. EPIC-1 Fundament i baseline runtime
2. EPIC-2 Auth: rejestracja, weryfikacja, logowanie, profil
3. EPIC-3 Sesje i odzyskiwanie konta
4. EPIC-4 Publiczny odczyt katalogu
5. EPIC-5 CRUD kategorii (tree + ownership)
6. EPIC-6 CRUD produktow (ownership + walidacje domenowe)
7. EPIC-7 Admin users + hardening i gotowosc release

---

## EPIC-1: Fundament i baseline runtime

**Cel**: uruchamialny szkielet API z wersjonowaniem, Prisma i wspolnymi middleware.

| ID    | Zadanie                                                                                                            | Priorytet | Zaleznosci | Wynik                                       |
| ----- | ------------------------------------------------------------------------------------------------------------------ | --------- | ---------- | ------------------------------------------- |
| B-001 | Zainicjalizowac projekt Node.js + TypeScript + Express z wersjonowaniem `/api/v1`                                  | P0        | -          | Dzialajace API z bazowym routingiem         |
| B-002 | Skonfigurowac Prisma + SQLite oraz bazowe migracje modeli `User`, `Session`, `OneTimeToken`, `Category`, `Product` | P0        | B-001      | Pierwsza migracja i klient Prisma           |
| B-003 | Wdrozyc globalny error handler i standard odpowiedzi bledow HTTP                                                   | P0        | B-001      | Spojny kontrakt bledow 4xx/5xx              |
| B-004 | Dodac walidacje payloadow requestow (warstwa schematow)                                                            | P0        | B-001      | Odrzucanie niepoprawnych danych wejsciowych |
| B-005 | Skonfigurowac CORS dla cross-domain + `credentials=true` i cookies policy                                          | P0        | B-001      | Poprawna komunikacja frontend <-> API       |
| B-006 | Dodac test harness (`Vitest`, `Supertest`) i test smoke endpointu health                                           | P0        | B-001      | Zielony baseline testowy                    |

---

## EPIC-2: Auth (register -> verify -> login -> me)

**Cel**: minimalny pion auth dzialajacy end-to-end.

| ID    | Zadanie                                                                                 | Priorytet | Zaleznosci                        | Wynik                                      |
| ----- | --------------------------------------------------------------------------------------- | --------- | --------------------------------- | ------------------------------------------ |
| B-101 | Zaadaptowac model `User` pod role, status weryfikacji i bezpieczne przechowywanie hasla | P0        | B-002                             | Uzytkownik gotowy pod auth                 |
| B-102 | Zaimplementowac `POST /auth/register` z domyslna rola `User`                            | P0        | B-101, B-004                      | Tworzenie konta zgodne z kontraktem        |
| B-103 | Zaimplementowac issuing tokena weryfikacyjnego (one-time, TTL 15 min, hash)             | P0        | B-101                             | Bezpieczny token verify                    |
| B-104 | Zintegrowac Resend dla wysylki maila weryfikacyjnego                                    | P1        | B-103                             | Mail weryfikacyjny wysylany po rejestracji |
| B-105 | Zaimplementowac `POST /auth/verify-email` i oznaczanie `emailVerified=true`             | P0        | B-103                             | Aktywacja konta przez token                |
| B-106 | Zaimplementowac `POST /auth/login` (blokada dla nieweryfikowanych) + cookies JWT        | P0        | B-101, B-005                      | Logowanie zgodne z polityka                |
| B-107 | Zaimplementowac `GET /auth/me`                                                          | P1        | B-106                             | Odczyt tozsamosci zalogowanego usera       |
| B-108 | Testy integracyjne przeplywu register -> verify -> login -> me                          | P0        | B-102, B-105, B-106, B-107, B-006 | Zielony pion auth                          |
| B-109 | Testy jednostkowe serwisu auth (hasla, walidacje, scenariusze bledow)                   | P1        | B-101, B-102, B-106               | Stabilna logika auth                       |

---

## EPIC-3: Sesje i odzyskiwanie konta

**Cel**: bezpieczny lifecycle sesji i recovery.

| ID    | Zadanie                                                                      | Priorytet | Zaleznosci                        | Wynik                               |
| ----- | ---------------------------------------------------------------------------- | --------- | --------------------------------- | ----------------------------------- |
| B-201 | Zaimplementowac serwis sesji z hash refresh tokena i metadanymi logowania    | P0        | B-002, B-106                      | Trwale sesje usera                  |
| B-202 | Zaimplementowac `POST /auth/refresh` z rotacja refresh tokena                | P0        | B-201                             | Odswiezanie sesji zgodne z polityka |
| B-203 | Dodac wykrywanie reuse refresh tokena i uniewaznienie wszystkich sesji usera | P1        | B-202                             | Ochrona przed przejeciem tokena     |
| B-204 | Zaimplementowac `POST /auth/logout-all`                                      | P0        | B-201                             | Globalne wylogowanie                |
| B-205 | Zaimplementowac lockout konta po 5 nieudanych logowaniach na 30 min          | P0        | B-106                             | Ochrona brute-force                 |
| B-206 | Dodac rate limiting dla `login/register/forgot-password/resend-verification` | P0        | B-001                             | Ograniczenie naduzyc                |
| B-207 | Zaimplementowac `POST /auth/forgot-password` (one-time token + TTL)          | P0        | B-103, B-104                      | Start recovery flow                 |
| B-208 | Zaimplementowac `POST /auth/reset-password` (jednorazowosc tokena)           | P0        | B-207                             | Finalizacja recovery flow           |
| B-209 | Testy integracyjne i jednostkowe dla sesji, refresh, lockout, forgot/reset   | P0        | B-202, B-204, B-205, B-206, B-208 | Zielony security slice              |

---

## EPIC-4: Publiczny odczyt katalogu

**Cel**: publiczne endpointy list/detail dla kategorii i produktow z paginacja i sortowaniem.

| ID    | Zadanie                                                                            | Priorytet | Zaleznosci                 | Wynik                      |
| ----- | ---------------------------------------------------------------------------------- | --------- | -------------------------- | -------------------------- |
| B-301 | Zaimplementowac paginacje i sortowanie jako wspolny kontrakt list API              | P0        | B-003                      | Spojny model listowania    |
| B-302 | Zaimplementowac `GET /categories` (public) z odpowiedzia drzewiasta                | P0        | B-002, B-301               | Publiczny tree categories  |
| B-303 | Zaimplementowac `GET /categories/:idOrSlug` (public)                               | P1        | B-302                      | Publiczny detail kategorii |
| B-304 | Zaimplementowac `GET /products` (public) z filtrami (`categoryId`, cena, currency) | P0        | B-002, B-301               | Publiczna lista produktow  |
| B-305 | Zaimplementowac `GET /products/:idOrSlug` (public)                                 | P1        | B-304                      | Publiczny detail produktu  |
| B-306 | Testy integracyjne dla publicznego odczytu i metadanych paginacji                  | P0        | B-302, B-303, B-304, B-305 | Zielony read-only slice    |

---

## EPIC-5: CRUD kategorii (tree + ownership)

**Cel**: bezpieczny zapis kategorii z ownership i regula usuwania.

| ID    | Zadanie                                                                    | Priorytet | Zaleznosci                 | Wynik                                |
| ----- | -------------------------------------------------------------------------- | --------- | -------------------------- | ------------------------------------ |
| B-401 | Zaimplementowac middleware auth context + policy role/ownership            | P0        | B-106                      | Wspolna autoryzacja write endpointow |
| B-402 | Zaimplementowac `POST /categories` (owner z tokena, `parentId` opcjonalne) | P0        | B-401, B-004               | Tworzenie kategorii z ownership      |
| B-403 | Zaimplementowac `PATCH /categories/:id` z blokada zmiany `userId`          | P0        | B-402                      | Edycja zgodna z polityka             |
| B-404 | Zaimplementowac `DELETE /categories/:id` z blokada gdy istnieja produkty   | P0        | B-402                      | Integralnosc danych                  |
| B-405 | Egzekwowac mozliwosci admin/user zgodnie z ownership                       | P0        | B-401, B-402, B-403, B-404 | Poprawny model uprawnien             |
| B-406 | Testy integracyjne: ownership, role, blokada delete przy produktach        | P0        | B-403, B-404, B-405        | Zielony category write slice         |

---

## EPIC-6: CRUD produktow (ownership + reguly domenowe)

**Cel**: zapis produktow z walidacja ceny, waluty i stanu magazynowego.

| ID    | Zadanie                                                                      | Priorytet | Zaleznosci          | Wynik                               |
| ----- | ---------------------------------------------------------------------------- | --------- | ------------------- | ----------------------------------- |
| B-501 | Zaimplementowac `POST /products` (`price` decimal, `currency`, `stock >= 0`) | P0        | B-401, B-004, B-304 | Tworzenie produktow zgodne z domena |
| B-502 | Zaimplementowac `PATCH /products/:id` z blokada zmiany ownership             | P0        | B-501               | Edycja zgodna z ownership           |
| B-503 | Zaimplementowac `DELETE /products/:id` z policy owner/admin                  | P0        | B-501               | Usuwanie zgodne z RBAC              |
| B-504 | Egzekwowac relacje: produkt nalezy do jednej kategorii                       | P0        | B-501               | Poprawna integralnosc relacji       |
| B-505 | Testy integracyjne: role, ownership, walidacje domenowe produktow            | P0        | B-502, B-503, B-504 | Zielony product write slice         |

---

## EPIC-7: Admin users + hardening release

**Cel**: domkniecie panelu administracyjnego i jakosci produkcyjnej.

| ID    | Zadanie                                                                                   | Priorytet | Zaleznosci   | Wynik                       |
| ----- | ----------------------------------------------------------------------------------------- | --------- | ------------ | --------------------------- |
| B-601 | Zaimplementowac `GET /users` i `GET /users/:id` (admin only, paginacja)                   | P0        | B-401, B-301 | Read users dla admina       |
| B-602 | Zaimplementowac `PATCH /users/:id` i `DELETE /users/:id` (admin only / owner constraints) | P0        | B-601        | Write users dla admina      |
| B-603 | Ujednolicic kontrakt bledow i mapowanie kodow HTTP w calym API                            | P1        | B-003, B-602 | Spojne API contracts        |
| B-604 | Dodac logi audytowe dla flow auth (login, verify, reset, lockout, logout-all)             | P1        | B-209        | Podstawowa observability    |
| B-605 | Uruchomic pelna suite testow (unit + integration) i domknac regresje                      | P0        | B-606        | Stabilny release candidate  |
| B-606 | Rozszerzyc pokrycie testowe brakujacych scenariuszy krytycznych                           | P0        | B-602, B-603 | Brak luk w krytycznych flow |

---

## Kolejnosc realizacji (task-level, rekomendowana)

1. B-001
2. B-002
3. B-003
4. B-004
5. B-005
6. B-006
7. B-101
8. B-102
9. B-103
10. B-104
11. B-105
12. B-106
13. B-107
14. B-108
15. B-109
16. B-201
17. B-202
18. B-203
19. B-204
20. B-205
21. B-206
22. B-207
23. B-208
24. B-209
25. B-301
26. B-302
27. B-303
28. B-304
29. B-305
30. B-306
31. B-401
32. B-402
33. B-403
34. B-404
35. B-405
36. B-406
37. B-501
38. B-502
39. B-503
40. B-504
41. B-505
42. B-601
43. B-602
44. B-603
45. B-604
46. B-606
47. B-605

---

## Definition of Done dla kazdego zadania

- Kryteria akceptacyjne zadania sa spelnione i zweryfikowane.
- Walidacje i autoryzacja sa pokryte testami tam, gdzie dotyczy.
- Brak regresji w istniejacej suite testow.
- Dokumentacja kontraktu endpointu jest zgodna z implementacja.
- Zaleznosci zadania pozostaja w stanie stabilnym po mergu.
