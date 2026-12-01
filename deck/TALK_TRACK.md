# TALK_TRACK — 2million.htb (PL, ~9 min)

Per-slide narration also lives in each slide's final HTML comment (shown in `/presenter`).
Reasoning-first: każdy krok mówi *dlaczego to następny ruch* i *co odrzucono*.

1. **Tytuł** (~30s) — Maszyna HTB. Cel: flaga user + root. Całość z jednej powłoki.
2. **Rozpoznanie** (~60s) — Dwa porty. SSH pyta o hasło/klucz (brak) → odpada. nginx ukrywa
   wersję, wymaga vhost `Host: 2million.htb`. Nieznane ścieżki → /404, więc fuzzing jałowy;
   czytamy API, nie zgadujemy. Wejście idzie przez web.
3. **Mapa łańcucha** (~50s) — Pełny obraz: 5 słabości, osobno drobnych, razem anon→root.
   Podkreśl: serwer egzekwuje każdy hop, nic nie da się pominąć (skip-testy).
4. **Krok 1 — zaproszenie** (~70s) — Słabość po stronie klienta: endpointy ukryte tylko w
   spakowanym JS. Rozpakuj → generate (ROT13) → kod → konto → sesja.
5. **Krok 2 — admin** (~70s) — GET /api/v1 to mapa tras. Pokaż przekreślone martwe obejścia.
   settings/update: brak kontroli roli + mass-assign is_admin. Jeden PUT.
6. **Krok 3 — RCE** (~80s) — Oracle: `;sleep 8` opóźnia odpowiedź → wykonanie poleceń przed
   payloadem. Exfil przez CN certyfikatu; potem reverse shell. Powłoka www-data.
7. **Krok 4 — user.txt** (~60s) — /home = tylko admin, www-data nie czyta flagi. .env world-
   readable w webroocie; hasło DB == unix. `su` ze stdin, bez tty.
8. **Krok 5 — root.txt** (~90s) — Lokalne misconfigi czyste → kernel. Mail + wersja 5.15.70.
   Mechanizm CVE-2023-0386 (copy-up zachowuje SUID). Build poza boxem, exploit odpala www-data.
9. **Podsumowanie** (~60s) — Obrona: packer to nie kontrola dostępu; nigdy mass-assign pól
   uprawnień; brak reużycia haseł DB↔system; aktualizuj kernel (fix w 5.15.90).
