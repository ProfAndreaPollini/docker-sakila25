# 75 Esercizi SQL su Sakila25 (MariaDB) — 5ª Superiore ITIA

Raccolta di **75 esercizi SQL** di difficoltà crescente pensata per studenti di **quinta superiore (Informatica / ITIA)** sul database **Sakila25** (versione moderna di Sakila dedicata a film e piattaforme di streaming).

## Come connettersi al database

Avvia il container (se non è già in esecuzione) e apri la shell MariaDB:

```bash
docker compose up -d
docker compose exec db mariadb -u sakila -psakila_password sakila25
```

### Panoramica dello schema `sakila25`

- **Catalogo film:** `film`, `actor`, `film_actor`, `category`, `film_category`, `language`
- **Piattaforme e catalogo disponibile:** `provider`, `inventory`
- **Clienti e indirizzi:** `customer`, `address`, `city`, `country`, `cards`
- **Abbonamenti e pagamenti:** `subscription`, `payment`
- **Viste pronte:** `actor_info`, `customer_list`, `film_list`, `revenue_by_provider`

---

## Livello 1 — Query di base (`SELECT`, `DISTINCT`, `ORDER BY`, `LIMIT`)

### 1. Elenco completo delle categorie
Visualizza tutte le categorie di film presenti nel database, ordinate alfabeticamente per nome.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT category_id, name
FROM category
ORDER BY name ASC;
```
</details>

### 2. Titoli e valutazioni dei film
Elenca titolo (`title`), valutazione (`rating`) e durata in minuti (`runtime`) di tutti i film.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT title, rating, runtime
FROM film;
```
</details>

### 3. I 10 film con valutazione più alta
Mostra i 10 film con `rating` più elevato, ordinati in modo decrescente (a parità di `rating`, ordina per titolo crescente).

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT title, rating
FROM film
ORDER BY rating DESC, title ASC
LIMIT 10;
```
</details>

### 4. I 5 film con maggiore incasso
Visualizza titolo, data di uscita (`release_date`) e incasso (`revenue`) dei 5 film che hanno incassato di più.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT title, release_date, revenue
FROM film
ORDER BY revenue DESC
LIMIT 5;
```
</details>

### 5. Tipologie distinte di carte di credito
Elenca senza duplicati tutti i circuiti/tipi di carta (`card_type`) presenti nella tabella `cards`, in ordine alfabetico.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT DISTINCT card_type
FROM cards
ORDER BY card_type;
```
</details>

### 6. Provider ordinati per tipo e nome
Visualizza nome del provider (`provider_name`), tipo (`type`) e paese (`country`), ordinando prima per `type` e poi per `provider_name`.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT provider_name, type, country
FROM provider
ORDER BY type ASC, provider_name ASC;
```
</details>

### 7. I 10 pagamenti più recenti
Mostra `payment_id`, `customer_id`, `amount` e `payment_date` dei 10 pagamenti effettuati più di recente.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT payment_id, customer_id, amount, payment_date
FROM payment
ORDER BY payment_date DESC
LIMIT 10;
```
</details>

---

## Livello 2 — Filtri e operatori (`WHERE`, `AND/OR`, `BETWEEN`, `IN`, `LIKE`, `IS NULL`)

### 8. Film lunghi oltre due ore e mezza
Trova titolo e durata dei film con `runtime` superiore a 150 minuti, ordinati dal più lungo al più corto.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT title, runtime
FROM film
WHERE runtime > 150
ORDER BY runtime DESC;
```
</details>

### 9. Film con valutazione in un intervallo
Elenca i film con `rating` compreso tra `8.5` e `8.7` (estremi inclusi).

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT title, rating
FROM film
WHERE rating BETWEEN 8.5 AND 8.7
ORDER BY rating DESC;
```
</details>

### 10. Clienti di genere femminile registrati su specifici provider
Mostra nome, cognome ed email dei clienti con `gender = 'female'` associati a `provider_id` 1, 2 o 3.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT first_name, last_name, email, provider_id
FROM customer
WHERE gender = 'female'
  AND provider_id IN (1, 2, 3);
```
</details>

### 11. Ricerca per pattern sul titolo
Trova tutti i film il cui titolo inizia con `'The '` oppure contiene la parola `'Star'`.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT title, release_date
FROM film
WHERE title LIKE 'The %'
   OR title LIKE '%Star%'
ORDER BY title;
```
</details>

### 12. Attori con cognome che inizia per 'M' o 'S'
Elenca nome e cognome degli attori il cui `last_name` inizia con la lettera `M` oppure `S`.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT first_name, last_name
FROM actor
WHERE last_name LIKE 'M%'
   OR last_name LIKE 'S%'
ORDER BY last_name, first_name;
```
</details>

### 13. Abbonamenti di tipo noleggio (`rent`)
Visualizza `subscription_id`, `customer_id`, `start_date` ed `end_date` di tutte le sottoscrizioni di tipo `'rent'`.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT subscription_id, customer_id, start_date, end_date
FROM subscription
WHERE type = 'rent'
ORDER BY start_date DESC;
```
</details>

### 14. Indirizzi senza seconda riga (`address2`)
Trova gli indirizzi (`address`, `state`, `postal_code`) in cui il campo `address2` è `NULL` oppure stringa vuota.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT address, state, postal_code
FROM address
WHERE address2 IS NULL OR address2 = '';
```
</details>

### 15. Film non in inglese con alta popolarità
Elenca titolo, lingua (`language_iso_639_1`) e popolarità (`popularity`) dei film con lingua diversa da `'en'` e popolarità maggiore di `10`.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT title, language_iso_639_1, popularity
FROM film
WHERE language_iso_639_1 <> 'en'
  AND popularity > 10
ORDER BY popularity DESC;
```
</details>

---

## Livello 3 — Funzioni su stringhe, date e logica condizionale

### 16. Nome completo degli attori
Visualizza `actor_id` e il nome completo nel formato `COGNOME, Nome` (cognome tutto in maiuscolo) con alias `attore`.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT actor_id,
       CONCAT(UPPER(last_name), ', ', first_name) AS attore
FROM actor
ORDER BY last_name, first_name;
```
</details>

### 17. Film usciti dal 2000 in poi
Elenca titolo e anno di uscita (estratto con `YEAR()`) dei film usciti a partire dal `2000`, ordinati dal più recente.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT title, YEAR(release_date) AS anno_uscita
FROM film
WHERE YEAR(release_date) >= 2000
ORDER BY release_date DESC;
```
</details>

### 18. Durata in giorni di ogni sottoscrizione
Mostra `subscription_id`, `type`, `start_date`, `end_date` e la durata in giorni (`DATEDIFF`) di ciascuna sottoscrizione.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT subscription_id,
       type,
       start_date,
       end_date,
       DATEDIFF(end_date, start_date) AS durata_giorni
FROM subscription
ORDER BY durata_giorni DESC, subscription_id ASC;
```
</details>

### 19. Classificazione dei film per durata (`CASE WHEN`)
Classifica ogni film in base a `runtime`:
- `'Corto'` se `< 90` minuti
- `'Medio'` se tra `90` e `140` minuti
- `'Lungo'` se `> 140` minuti

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT title,
       runtime,
       CASE
           WHEN runtime < 90 THEN 'Corto'
           WHEN runtime <= 140 THEN 'Medio'
           ELSE 'Lungo'
       END AS fascia_durata
FROM film
ORDER BY runtime DESC;
```
</details>

### 20. Dominio email dei clienti
Estrai il dominio dell'indirizzo email (la parte dopo `@`) per ogni cliente usando `SUBSTRING_INDEX`.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT first_name,
       last_name,
       email,
       SUBSTRING_INDEX(email, '@', -1) AS dominio_email
FROM customer
LIMIT 20;
```
</details>

### 21. Età approssimativa dei clienti
Calcola l'età in anni di ciascun cliente a partire da `date_of_birth` usando `TIMESTAMPDIFF`, ordinando dal cliente più giovane al più anziano.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT first_name,
       last_name,
       DATE(date_of_birth) AS data_nascita,
       TIMESTAMPDIFF(YEAR, date_of_birth, CURDATE()) AS eta
FROM customer
ORDER BY eta ASC, last_name ASC;
```
</details>

---

## Livello 4 — Aggregazioni e raggruppamenti (`GROUP BY`, `HAVING`)

### 22. Statistiche globali sui film
Calcola in un'unica query: numero totale di film, durata minima, durata massima, durata media (arrotondata a 1 decimale) e incasso totale.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT COUNT(*) AS totale_film,
       MIN(runtime) AS durata_min,
       MAX(runtime) AS durata_max,
       ROUND(AVG(runtime), 1) AS durata_media,
       SUM(revenue) AS incasso_totale
FROM film;
```
</details>

### 23. Numero di clienti per genere
Conta quanti clienti appartengono a ciascun `gender`.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT gender, COUNT(*) AS numero_clienti
FROM customer
GROUP BY gender;
```
</details>

### 24. Numero di carte per circuito
Conta quante carte sono registrate per ogni `card_type`, ordinando dal circuito più diffuso al meno diffuso.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT card_type, COUNT(*) AS totale_carte
FROM cards
GROUP BY card_type
ORDER BY totale_carte DESC;
```
</details>

### 25. Sottoscrizioni e durata media per tipologia
Per ogni `type` nella tabella `subscription`, calcola il numero di sottoscrizioni e la durata media in giorni.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT type,
       COUNT(*) AS totale_sottoscrizioni,
       ROUND(AVG(DATEDIFF(end_date, start_date)), 1) AS durata_media_giorni
FROM subscription
GROUP BY type;
```
</details>

### 26. Incassi mensili del 2025
Calcola il numero di pagamenti e l'importo totale incassato per ogni mese dell'anno `2025`, ordinando per mese crescente.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT MONTH(payment_date) AS mese,
       COUNT(*) AS numero_pagamenti,
       SUM(amount) AS totale_incassato
FROM payment
WHERE YEAR(payment_date) = 2025
GROUP BY MONTH(payment_date)
ORDER BY mese ASC;
```
</details>

### 27. Lingue con almeno 3 film
Mostra il codice lingua (`language_iso_639_1`), il numero di film e il `rating` medio solo per le lingue che hanno almeno 3 film nel database.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT language_iso_639_1,
       COUNT(*) AS numero_film,
       ROUND(AVG(rating), 2) AS rating_medio
FROM film
GROUP BY language_iso_639_1
HAVING COUNT(*) >= 3
ORDER BY numero_film DESC;
```
</details>

### 28. Clienti con spesa totale superiore a 50
Elenca `customer_id`, numero di pagamenti e spesa totale dei clienti che hanno speso complessivamente più di `50`, ordinando per spesa decrescente.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT customer_id,
       COUNT(*) AS num_pagamenti,
       SUM(amount) AS spesa_totale
FROM payment
GROUP BY customer_id
HAVING SUM(amount) > 50
ORDER BY spesa_totale DESC;
```
</details>

### 29. Decenni di uscita dei film
Raggruppa i film per decennio di uscita (es. `1990`, `2000`, `2010`, ...) e mostra quanti film appartengono a ciascun decennio e il loro `rating` medio.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT FLOOR(YEAR(release_date) / 10) * 10 AS decennio,
       COUNT(*) AS numero_film,
       ROUND(AVG(rating), 2) AS rating_medio
FROM film
GROUP BY decennio
ORDER BY decennio ASC;
```
</details>

---

## Livello 5 — Join tra più tabelle (`INNER JOIN`, `LEFT JOIN`, join N:M)

### 30. Film con il nome della lingua originale
Visualizza titolo del film e nome in inglese della lingua (`language.english_name`), ordinati per titolo.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT f.title, l.english_name AS lingua
FROM film f
INNER JOIN language l ON f.language_iso_639_1 = l.language_iso_639_1
ORDER BY f.title;
```
</details>

### 31. Clienti con città e nazione di residenza
Elenca nome, cognome, città (`city.city`) e nazione (`country.country`) di tutti i clienti.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT c.first_name, c.last_name, ci.city, co.country
FROM customer c
INNER JOIN address a ON c.address_id = a.address_id
INNER JOIN city ci ON a.city_id = ci.city_id
INNER JOIN country co ON ci.country_id = co.country_id
ORDER BY co.country, ci.city, c.last_name;
```
</details>

### 32. Numero di clienti per nazione
Conta quanti clienti risiedono in ciascuna nazione (`country`), ordinando dalla nazione con più clienti.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT co.country, COUNT(c.customer_id) AS numero_clienti
FROM country co
LEFT JOIN city ci ON co.country_id = ci.country_id
LEFT JOIN address a ON ci.city_id = a.city_id
LEFT JOIN customer c ON a.address_id = c.address_id
GROUP BY co.country_id, co.country
ORDER BY numero_clienti DESC;
```
</details>

### 33. Film appartenenti alla categoria 'Drama'
Trova titolo, anno di uscita e `rating` di tutti i film che appartengono alla categoria `'Drama'`.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT f.title, YEAR(f.release_date) AS anno, f.rating
FROM film f
INNER JOIN film_category fc ON f.film_id = fc.film_id
INNER JOIN category c ON fc.category_id = c.category_id
WHERE c.name = 'Drama'
ORDER BY f.rating DESC;
```
</details>

### 34. Numero di film e durata media per categoria
Per ogni categoria, visualizza il nome della categoria, quanti film contiene e la loro durata media (arrotondata a 1 decimale).

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT c.name AS categoria,
       COUNT(fc.film_id) AS numero_film,
       ROUND(AVG(f.runtime), 1) AS durata_media
FROM category c
LEFT JOIN film_category fc ON c.category_id = fc.category_id
LEFT JOIN film f ON fc.film_id = f.film_id
GROUP BY c.category_id, c.name
ORDER BY numero_film DESC;
```
</details>

### 35. Cast completo con ruolo interpretato
Mostra titolo del film, nome e cognome dell'attore e personaggio interpretato (`film_actor.character`) per tutti i film in cui ha recitato `'Tom Hanks'`.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT f.title,
       CONCAT(a.first_name, ' ', a.last_name) AS attore,
       fa.`character` AS personaggio
FROM actor a
INNER JOIN film_actor fa ON a.actor_id = fa.actor_id
INNER JOIN film f ON fa.film_id = f.film_id
WHERE a.first_name = 'Tom' AND a.last_name = 'Hanks';
```
</details>

### 36. Attori presenti in più di un film
Elenca nome, cognome e numero di film degli attori che compaiono in almeno 2 film nel database, ordinati per numero di film decrescente.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT a.first_name,
       a.last_name,
       COUNT(fa.film_id) AS numero_film
FROM actor a
INNER JOIN film_actor fa ON a.actor_id = fa.actor_id
GROUP BY a.actor_id, a.first_name, a.last_name
HAVING COUNT(fa.film_id) >= 2
ORDER BY numero_film DESC, a.last_name ASC;
```
</details>

### 37. Catalogo film disponibili per provider
Mostra per ogni provider (`provider_name`, `type`) quanti film ha nel proprio inventario (`inventory`), includendo anche i provider con 0 film (`LEFT JOIN`).

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT p.provider_name,
       p.type,
       COUNT(i.inventory_id) AS film_in_catalogo
FROM provider p
LEFT JOIN inventory i ON p.provider_id = i.provider_id
GROUP BY p.provider_id, p.provider_name, p.type
ORDER BY film_in_catalogo DESC, p.provider_name ASC;
```
</details>

### 38. Spesa totale per cliente e circuito di carta
Per ogni cliente (nome e cognome) e circuito di carta (`card_type`), calcola il numero di pagamenti e l'importo totale pagato.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT c.first_name,
       c.last_name,
       ca.card_type,
       COUNT(p.payment_id) AS num_pagamenti,
       SUM(p.amount) AS totale_speso
FROM payment p
INNER JOIN customer c ON p.customer_id = c.customer_id
INNER JOIN cards ca ON p.card_id = ca.card_id
GROUP BY c.customer_id, c.first_name, c.last_name, ca.card_type
ORDER BY totale_speso DESC
LIMIT 20;
```
</details>

---

## Livello 6 — Sottoquery (`IN`, `NOT IN`, `EXISTS`, scalari e correlate) e `UNION`

### 39. Film con durata superiore alla media
Trova titolo e durata dei film la cui `runtime` è strettamente maggiore della durata media di tutti i film.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT title, runtime
FROM film
WHERE runtime > (SELECT AVG(runtime) FROM film)
ORDER BY runtime DESC;
```
</details>

### 40. Film con il rating massimo assoluto
Trova titolo, `rating` e anno di uscita dei film che hanno il `rating` più alto dell'intero database (senza usare `LIMIT 1`, così da includere eventuali pari merito).

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT title, rating, YEAR(release_date) AS anno
FROM film
WHERE rating = (SELECT MAX(rating) FROM film);
```
</details>

### 41. Film non presenti nell'inventario di alcun provider
Usa `NOT EXISTS` (oppure `NOT IN`) per trovare i film che non compaiono mai nella tabella `inventory`.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT f.film_id, f.title
FROM film f
WHERE NOT EXISTS (
    SELECT 1
    FROM inventory i
    WHERE i.film_id = f.film_id
)
ORDER BY f.title;
```
</details>

### 42. Clienti che hanno effettuato almeno un noleggio (`rent`)
Usa `EXISTS` per elencare nome, cognome ed email dei clienti che hanno almeno una sottoscrizione con `type = 'rent'`.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT c.first_name, c.last_name, c.email
FROM customer c
WHERE EXISTS (
    SELECT 1
    FROM subscription s
    WHERE s.customer_id = c.customer_id
      AND s.type = 'rent'
)
ORDER BY c.last_name, c.first_name;
```
</details>

### 43. Clienti con spesa superiore alla spesa media per cliente
Trova nome, cognome e spesa totale dei clienti che hanno speso più della spesa media complessiva dei clienti (subquery nella `FROM` / `HAVING`).

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT c.first_name,
       c.last_name,
       SUM(p.amount) AS spesa_totale
FROM customer c
INNER JOIN payment p ON c.customer_id = p.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name
HAVING SUM(p.amount) > (
    SELECT AVG(totale_cliente)
    FROM (
        SELECT SUM(amount) AS totale_cliente
        FROM payment
        GROUP BY customer_id
    ) AS spese_clienti
)
ORDER BY spesa_totale DESC;
```
</details>

### 44. Film con il rating più alto per ciascuna lingua (subquery correlata)
Trova per ogni lingua (`language_iso_639_1`) il film (o i film) che possiede il `rating` massimo tra tutti i film in quella stessa lingua.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT f.language_iso_639_1, f.title, f.rating
FROM film f
WHERE f.rating = (
    SELECT MAX(f2.rating)
    FROM film f2
    WHERE f2.language_iso_639_1 = f.language_iso_639_1
)
ORDER BY f.rating DESC, f.language_iso_639_1;
```
</details>

### 45. Elenco unificato di attori e clienti (`UNION`)
Crea un elenco unico contenente nome, cognome e una colonna `'ruolo'` valorizzata a `'Attore'` o `'Cliente'` per tutte le persone il cui cognome inizia con `'B'`, ordinato alfabeticamente per cognome e nome.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT first_name, last_name, 'Attore' AS ruolo
FROM actor
WHERE last_name LIKE 'B%'
UNION
SELECT first_name, last_name, 'Cliente' AS ruolo
FROM customer
WHERE last_name LIKE 'B%'
ORDER BY last_name, first_name;
```
</details>

---

## Livello 7 — Viste, CTE (`WITH`) e Window Functions (`RANK`, `ROW_NUMBER`, `OVER`)

### 46. Interrogare le viste esistenti
Usa la vista `revenue_by_provider` per trovare i provider che hanno generato più di `200` di vendite totali, e la vista `film_list` per cercare i film di categoria `'Animation'`.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT provider, total_sales
FROM revenue_by_provider
WHERE total_sales > 200
ORDER BY total_sales DESC;

SELECT FID, title, length, rating, actors
FROM film_list
WHERE category = 'Animation'
ORDER BY rating DESC;
```
</details>

### 47. Classifica dei provider per fatturato con percentuale sul totale (CTE)
Usa una CTE (`WITH`) per calcolare, per ciascun provider, il fatturato totale generato dai pagamenti e la percentuale rispetto al fatturato complessivo di tutti i provider.

<details>
<summary>Mostra soluzione</summary>

```sql
WITH fatturato_provider AS (
    SELECT pr.provider_name,
           SUM(p.amount) AS fatturato
    FROM payment p
    INNER JOIN subscription s ON p.subscription_id = s.subscription_id
    INNER JOIN inventory i ON s.inventory_id = i.inventory_id
    INNER JOIN provider pr ON i.provider_id = pr.provider_id
    GROUP BY pr.provider_id, pr.provider_name
)
SELECT provider_name,
       fatturato,
       ROUND(100.0 * fatturato / (SELECT SUM(fatturato) FROM fatturato_provider), 2) AS quota_percentuale
FROM fatturato_provider
ORDER BY fatturato DESC;
```
</details>

### 48. Classifica dei top 3 film più votati per ogni categoria (`ROW_NUMBER`)
Usa una CTE e la window function `ROW_NUMBER() OVER (PARTITION BY ...)` per estrarre i 3 film con `rating` più alto all'interno di ciascuna categoria.

<details>
<summary>Mostra soluzione</summary>

```sql
WITH classifica_categoria AS (
    SELECT c.name AS categoria,
           f.title,
           f.rating,
           ROW_NUMBER() OVER (
               PARTITION BY c.category_id
               ORDER BY f.rating DESC, f.title ASC
           ) AS posizione
    FROM category c
    INNER JOIN film_category fc ON c.category_id = fc.category_id
    INNER JOIN film f ON fc.film_id = f.film_id
)
SELECT categoria, posizione, title, rating
FROM classifica_categoria
WHERE posizione <= 3
ORDER BY categoria, posizione;
```
</details>

### 49. Andamento cumulativo degli incassi mensili (`SUM() OVER`)
Calcola per ogni mese del `2025` l'incasso del mese e il **totale cumulativo** da inizio anno usando `SUM(...) OVER (ORDER BY mese)`.

<details>
<summary>Mostra soluzione</summary>

```sql
WITH incassi_mensili AS (
    SELECT MONTH(payment_date) AS mese,
           SUM(amount) AS incasso_mese
    FROM payment
    WHERE YEAR(payment_date) = 2025
    GROUP BY MONTH(payment_date)
)
SELECT mese,
       incasso_mese,
       SUM(incasso_mese) OVER (ORDER BY mese) AS incasso_cumulativo
FROM incassi_mensili
ORDER BY mese;
```
</details>

### 50. Analisi completa dei clienti migliori per nazione (`RANK` + CTE + Multi-JOIN)
Trova, per ciascuna nazione (`country`), i 2 clienti che hanno speso di più complessivamente, mostrando nazione, posizione in classifica (`RANK()`), nome completo del cliente, numero di abbonamenti distinti e spesa totale.

<details>
<summary>Mostra soluzione</summary>

```sql
WITH spesa_clienti AS (
    SELECT co.country,
           c.customer_id,
           CONCAT(c.first_name, ' ', c.last_name) AS cliente,
           COUNT(DISTINCT p.subscription_id) AS abbonamenti_pagati,
           SUM(p.amount) AS spesa_totale
    FROM customer c
    INNER JOIN address a ON c.address_id = a.address_id
    INNER JOIN city ci ON a.city_id = ci.city_id
    INNER JOIN country co ON ci.country_id = co.country_id
    INNER JOIN payment p ON c.customer_id = p.customer_id
    GROUP BY co.country, c.customer_id, c.first_name, c.last_name
),
classifica_nazione AS (
    SELECT country,
           cliente,
           abbonamenti_pagati,
           spesa_totale,
           RANK() OVER (
               PARTITION BY country
               ORDER BY spesa_totale DESC
           ) AS posizione
    FROM spesa_clienti
)
SELECT country, posizione, cliente, abbonamenti_pagati, spesa_totale
FROM classifica_nazione
WHERE posizione <= 2
ORDER BY country ASC, posizione ASC, spesa_totale DESC;
```
</details>

---

## Livello 8 — Aggregazioni condizionali (`CASE WHEN`), `GROUP_CONCAT` e analisi multi-tabella

### 51. Pivot degli abbonamenti `flatrate` e `rent` per cliente
Per ogni cliente che ha almeno una sottoscrizione, mostra nome, cognome, numero di abbonamenti `'flatrate'` e numero di noleggi `'rent'` su colonne separate usando `SUM(CASE WHEN ...)`.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT c.first_name,
       c.last_name,
       SUM(CASE WHEN s.type = 'flatrate' THEN 1 ELSE 0 END) AS num_flatrate,
       SUM(CASE WHEN s.type = 'rent' THEN 1 ELSE 0 END) AS num_rent
FROM customer c
INNER JOIN subscription s ON c.customer_id = s.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name
ORDER BY num_rent DESC, num_flatrate DESC
LIMIT 20;
```
</details>

### 52. Fatturato per nazione e genere del cliente
Calcola il numero di pagamenti e il fatturato totale suddivisi per nazione (`country`) e genere (`gender`) del cliente.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT co.country,
       c.gender,
       COUNT(p.payment_id) AS num_pagamenti,
       SUM(p.amount) AS fatturato_totale
FROM payment p
INNER JOIN customer c ON p.customer_id = c.customer_id
INNER JOIN address a ON c.address_id = a.address_id
INNER JOIN city ci ON a.city_id = ci.city_id
INNER JOIN country co ON ci.country_id = co.country_id
GROUP BY co.country, c.gender
ORDER BY co.country, c.gender;
```
</details>

### 53. Categorie di ogni film aggregate su una sola riga (`GROUP_CONCAT`)
Per ciascun film, mostra il titolo e l'elenco di tutte le sue categorie separate da `', '` in ordine alfabetico.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT f.title,
       GROUP_CONCAT(c.name ORDER BY c.name SEPARATOR ', ') AS categorie
FROM film f
INNER JOIN film_category fc ON f.film_id = fc.film_id
INNER JOIN category c ON fc.category_id = c.category_id
GROUP BY f.film_id, f.title
ORDER BY f.title;
```
</details>

### 54. Film disponibili su più di un provider
Elenca titolo del film, numero di provider su cui è presente ed elenco dei nomi dei provider (`GROUP_CONCAT`) per i film presenti su almeno 2 piattaforme.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT f.title,
       COUNT(DISTINCT i.provider_id) AS num_provider,
       GROUP_CONCAT(DISTINCT pr.provider_name ORDER BY pr.provider_name SEPARATOR ', ') AS piattaforme
FROM film f
INNER JOIN inventory i ON f.film_id = i.film_id
INNER JOIN provider pr ON i.provider_id = pr.provider_id
GROUP BY f.film_id, f.title
HAVING COUNT(DISTINCT i.provider_id) >= 2
ORDER BY num_provider DESC, f.title ASC;
```
</details>

### 55. Statistiche di pagamento per circuito di carta
Per ogni `card_type`, calcola numero di transazioni, importo minimo, importo massimo, importo medio (2 decimali) e totale transato.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT ca.card_type,
       COUNT(p.payment_id) AS num_transazioni,
       MIN(p.amount) AS importo_min,
       MAX(p.amount) AS importo_max,
       ROUND(AVG(p.amount), 2) AS importo_medio,
       SUM(p.amount) AS totale_transato
FROM cards ca
INNER JOIN payment p ON ca.card_id = p.card_id
GROUP BY ca.card_type
ORDER BY totale_transato DESC;
```
</details>

### 56. Clienti con carte in scadenza in un determinato anno
Trova nome, cognome, tipo di carta e data di scadenza (`card_expiry_date`, formato `MM/YY`) per le carte che scadono nell'anno `'28'` oppure `'29'`.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT c.first_name,
       c.last_name,
       ca.card_type,
       ca.card_expiry_date
FROM customer c
INNER JOIN cards ca ON c.customer_id = ca.owner_id
WHERE RIGHT(ca.card_expiry_date, 2) IN ('28', '29')
ORDER BY ca.card_expiry_date, c.last_name;
```
</details>

### 57. Incasso medio per sottoscrizione di ciascun provider
Per ogni provider, calcola il numero di sottoscrizioni pagate, l'incasso totale e l'incasso medio per singola sottoscrizione.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT pr.provider_name,
       COUNT(DISTINCT s.subscription_id) AS num_sottoscrizioni,
       SUM(p.amount) AS incasso_totale,
       ROUND(SUM(p.amount) / COUNT(DISTINCT s.subscription_id), 2) AS incasso_medio_sub
FROM provider pr
INNER JOIN inventory i ON pr.provider_id = i.provider_id
INNER JOIN subscription s ON i.inventory_id = s.inventory_id
INNER JOIN payment p ON s.subscription_id = p.subscription_id
GROUP BY pr.provider_id, pr.provider_name
ORDER BY incasso_totale DESC;
```
</details>

### 58. Abbonamenti attivi in una specifica data
Trova tutte le sottoscrizioni attive il `1° luglio 2025` (`'2025-07-01'` compreso tra `start_date` e `end_date`), mostrando nome del cliente, titolo del film, provider e tipo di sottoscrizione.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT CONCAT(c.first_name, ' ', c.last_name) AS cliente,
       f.title AS film,
       pr.provider_name AS provider,
       s.type,
       DATE(s.start_date) AS inizio,
       DATE(s.end_date) AS fine
FROM subscription s
INNER JOIN customer c ON s.customer_id = c.customer_id
INNER JOIN inventory i ON s.inventory_id = i.inventory_id
INNER JOIN film f ON i.film_id = f.film_id
INNER JOIN provider pr ON i.provider_id = pr.provider_id
WHERE '2025-07-01' BETWEEN DATE(s.start_date) AND DATE(s.end_date)
ORDER BY s.start_date;
```
</details>

### 59. Le 10 città con il maggior fatturato
Calcola le 10 città (`city`, `country`) che hanno generato il maggior importo totale di pagamenti.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT ci.city,
       co.country,
       COUNT(p.payment_id) AS num_pagamenti,
       SUM(p.amount) AS fatturato
FROM payment p
INNER JOIN customer c ON p.customer_id = c.customer_id
INNER JOIN address a ON c.address_id = a.address_id
INNER JOIN city ci ON a.city_id = ci.city_id
INNER JOIN country co ON ci.country_id = co.country_id
GROUP BY ci.city_id, ci.city, co.country
ORDER BY fatturato DESC
LIMIT 10;
```
</details>

### 60. Distribuzione dei film per fascia di incasso al botteghino
Raggruppa i film in 3 fasce di `revenue`:
- `'Sotto 100M'` (`revenue < 100000000`)
- `'Tra 100M e 500M'` (`100000000 <= revenue <= 500000000`)
- `'Oltre 500M'` (`revenue > 500000000`)

e conta quanti film ricadono in ciascuna fascia con il loro `rating` medio.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT CASE
           WHEN revenue < 100000000 THEN 'Sotto 100M'
           WHEN revenue <= 500000000 THEN 'Tra 100M e 500M'
           ELSE 'Oltre 500M'
       END AS fascia_incasso,
       COUNT(*) AS numero_film,
       ROUND(AVG(rating), 2) AS rating_medio
FROM film
GROUP BY fascia_incasso
ORDER BY numero_film DESC;
```
</details>

---

## Livello 9 — Self-Join, operatori `ALL`/`ANY` e sottoquery avanzate

### 61. Coppie di film usciti nello stesso anno e nella stessa lingua (`SELF JOIN`)
Trova tutte le coppie distinte di film (`film_1`, `film_2`) usciti nello stesso anno e nella stessa lingua originale (`language_iso_639_1`), evitando duplicati e abbinamenti di un film con sé stesso.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT YEAR(f1.release_date) AS anno,
       f1.language_iso_639_1 AS lingua,
       f1.title AS film_1,
       f2.title AS film_2
FROM film f1
INNER JOIN film f2
        ON YEAR(f1.release_date) = YEAR(f2.release_date)
       AND f1.language_iso_639_1 = f2.language_iso_639_1
       AND f1.film_id < f2.film_id
ORDER BY anno DESC, lingua, film_1, film_2;
```
</details>

### 62. Film più lunghi di tutti i film di categoria 'Animation' (`> ALL`)
Elenca titolo e durata dei film la cui `runtime` è strettamente maggiore della durata di **tutti** i film della categoria `'Animation'`.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT title, runtime
FROM film
WHERE runtime > ALL (
    SELECT f.runtime
    FROM film f
    INNER JOIN film_category fc ON f.film_id = fc.film_id
    INNER JOIN category c ON fc.category_id = c.category_id
    WHERE c.name = 'Animation'
)
ORDER BY runtime DESC;
```
</details>

### 63. Coppie di clienti residenti nella stessa città (`SELF JOIN`)
Trova le coppie distinte di clienti che risiedono nella stessa città, visualizzando il nome della città e i due nominativi.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT ci.city,
       CONCAT(c1.first_name, ' ', c1.last_name) AS cliente_1,
       CONCAT(c2.first_name, ' ', c2.last_name) AS cliente_2
FROM customer c1
INNER JOIN address a1 ON c1.address_id = a1.address_id
INNER JOIN address a2 ON a1.city_id = a2.city_id
INNER JOIN customer c2
        ON c2.address_id = a2.address_id
       AND c1.customer_id < c2.customer_id
INNER JOIN city ci ON a1.city_id = ci.city_id
ORDER BY ci.city, cliente_1, cliente_2;
```
</details>

### 64. Provider con catalogo più ampio di almeno un provider `'rent'` (`> ANY`)
Trova i provider di tipo `'flatrate'` che hanno in inventario più film rispetto ad almeno un provider di tipo `'rent'`.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT pr.provider_name,
       COUNT(i.inventory_id) AS num_film
FROM provider pr
INNER JOIN inventory i ON pr.provider_id = i.provider_id
WHERE pr.type = 'flatrate'
GROUP BY pr.provider_id, pr.provider_name
HAVING COUNT(i.inventory_id) > ANY (
    SELECT COUNT(i2.inventory_id)
    FROM provider pr2
    INNER JOIN inventory i2 ON pr2.provider_id = i2.provider_id
    WHERE pr2.type = 'rent'
    GROUP BY pr2.provider_id
)
ORDER BY num_film DESC;
```
</details>

### 65. Clienti con sia abbonamenti `'flatrate'` sia noleggi `'rent'`
Trova nome, cognome e numero totale di sottoscrizioni dei clienti che possiedono **entrambe** le tipologie (`'flatrate'` e `'rent'`) nella tabella `subscription`.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT c.first_name,
       c.last_name,
       COUNT(s.subscription_id) AS totale_sottoscrizioni
FROM customer c
INNER JOIN subscription s ON c.customer_id = s.customer_id
WHERE s.type IN ('flatrate', 'rent')
GROUP BY c.customer_id, c.first_name, c.last_name
HAVING COUNT(DISTINCT s.type) = 2
ORDER BY totale_sottoscrizioni DESC, c.last_name ASC;
```
</details>

### 66. Clienti che hanno pagato ma non hanno mai noleggiato (`rent`)
Trova nome, cognome e spesa totale dei clienti che compaiono in `payment` ma non possiedono alcuna sottoscrizione con `type = 'rent'`.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT c.first_name,
       c.last_name,
       SUM(p.amount) AS spesa_totale
FROM customer c
INNER JOIN payment p ON c.customer_id = p.customer_id
WHERE NOT EXISTS (
    SELECT 1
    FROM subscription s
    WHERE s.customer_id = c.customer_id
      AND s.type = 'rent'
)
GROUP BY c.customer_id, c.first_name, c.last_name
ORDER BY spesa_totale DESC;
```
</details>

### 67. Categorie con `rating` medio superiore alla media globale
Elenca le categorie il cui `rating` medio dei film è strettamente superiore al `rating` medio di tutti i film nel database.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT c.name AS categoria,
       COUNT(f.film_id) AS num_film,
       ROUND(AVG(f.rating), 3) AS rating_medio_cat
FROM category c
INNER JOIN film_category fc ON c.category_id = fc.category_id
INNER JOIN film f ON fc.film_id = f.film_id
GROUP BY c.category_id, c.name
HAVING AVG(f.rating) > (SELECT AVG(rating) FROM film)
ORDER BY rating_medio_cat DESC;
```
</details>

---

## Livello 10 — Window Functions avanzate e sfide stile Esame di Stato

### 68. Classifica dei film per incasso con `DENSE_RANK`
Visualizza i primi 15 film per `revenue` aggiungendo la posizione calcolata con `DENSE_RANK() OVER (ORDER BY revenue DESC)`.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT DENSE_RANK() OVER (ORDER BY revenue DESC) AS posizione,
       title,
       revenue,
       rating
FROM film
ORDER BY posizione, title
LIMIT 15;
```
</details>

### 69. Suddivisione dei clienti in 4 fasce di spesa (`NTILE`)
Calcola la spesa totale di ciascun cliente e assegna ogni cliente a un quartile (`1` = spesa più alta, `4` = spesa più bassa) usando `NTILE(4)`.

<details>
<summary>Mostra soluzione</summary>

```sql
WITH spesa_per_cliente AS (
    SELECT c.customer_id,
           CONCAT(c.first_name, ' ', c.last_name) AS cliente,
           SUM(p.amount) AS spesa_totale
    FROM customer c
    INNER JOIN payment p ON c.customer_id = p.customer_id
    GROUP BY c.customer_id, c.first_name, c.last_name
)
SELECT cliente,
       spesa_totale,
       NTILE(4) OVER (ORDER BY spesa_totale DESC) AS quartile
FROM spesa_per_cliente
ORDER BY quartile, spesa_totale DESC;
```
</details>

### 70. Variazione mensile degli incassi nel 2025 (`LAG`)
Per ogni mese del `2025`, mostra l'incasso del mese, l'incasso del mese precedente (`LAG`) e la variazione percentuale rispetto al mese precedente.

<details>
<summary>Mostra soluzione</summary>

```sql
WITH incassi_mensili AS (
    SELECT MONTH(payment_date) AS mese,
           SUM(amount) AS incasso
    FROM payment
    WHERE YEAR(payment_date) = 2025
    GROUP BY MONTH(payment_date)
)
SELECT mese,
       incasso,
       LAG(incasso) OVER (ORDER BY mese) AS incasso_mese_prec,
       ROUND(
           100.0 * (incasso - LAG(incasso) OVER (ORDER BY mese))
           / LAG(incasso) OVER (ORDER BY mese),
           2
       ) AS variazione_pct
FROM incassi_mensili
ORDER BY mese;
```
</details>

### 71. Media mobile a 3 mesi degli incassi del 2025
Calcola per ciascun mese del `2025` l'incasso mensile e la **media mobile su finestra di 3 mesi** (mese corrente + 2 mesi precedenti).

<details>
<summary>Mostra soluzione</summary>

```sql
WITH incassi_mensili AS (
    SELECT MONTH(payment_date) AS mese,
           SUM(amount) AS incasso
    FROM payment
    WHERE YEAR(payment_date) = 2025
    GROUP BY MONTH(payment_date)
)
SELECT mese,
       incasso,
       ROUND(
           AVG(incasso) OVER (
               ORDER BY mese
               ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
           ),
           2
       ) AS media_mobile_3m
FROM incassi_mensili
ORDER BY mese;
```
</details>

### 72. Scostamento del `rating` di ogni film rispetto alla media della propria categoria
Per ogni coppia `(categoria, film)`, mostra il `rating` del film, il `rating` medio della categoria calcolato con `AVG() OVER (PARTITION BY ...)` e lo scostamento (`differenza`).

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT c.name AS categoria,
       f.title,
       f.rating,
       ROUND(AVG(f.rating) OVER (PARTITION BY c.category_id), 3) AS media_categoria,
       ROUND(f.rating - AVG(f.rating) OVER (PARTITION BY c.category_id), 3) AS scostamento
FROM category c
INNER JOIN film_category fc ON c.category_id = fc.category_id
INNER JOIN film f ON fc.film_id = f.film_id
ORDER BY c.name, scostamento DESC;
```
</details>

### 73. Primo e ultimo pagamento per cliente con finestra temporale
Per ciascun cliente, mostra nome completo, data del primo pagamento, data dell'ultimo pagamento, numero di pagamenti e numero di giorni trascorsi tra il primo e l'ultimo pagamento.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT CONCAT(c.first_name, ' ', c.last_name) AS cliente,
       COUNT(p.payment_id) AS num_pagamenti,
       DATE(MIN(p.payment_date)) AS primo_pagamento,
       DATE(MAX(p.payment_date)) AS ultimo_pagamento,
       DATEDIFF(MAX(p.payment_date), MIN(p.payment_date)) AS giorni_attivita
FROM customer c
INNER JOIN payment p ON c.customer_id = p.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name
ORDER BY giorni_attivita DESC, num_pagamenti DESC
LIMIT 20;
```
</details>

### 74. Penetrazione clienti per provider
Per ciascun provider, calcola quanti **clienti distinti** hanno pagato almeno una sottoscrizione su quel provider e la percentuale rispetto al totale dei clienti nel database.

<details>
<summary>Mostra soluzione</summary>

```sql
SELECT pr.provider_name,
       COUNT(DISTINCT p.customer_id) AS clienti_unici,
       ROUND(
           100.0 * COUNT(DISTINCT p.customer_id) / (SELECT COUNT(*) FROM customer),
           2
       ) AS pct_clienti_totali
FROM provider pr
INNER JOIN inventory i ON pr.provider_id = i.provider_id
INNER JOIN subscription s ON i.inventory_id = s.inventory_id
INNER JOIN payment p ON s.subscription_id = p.subscription_id
GROUP BY pr.provider_id, pr.provider_name
ORDER BY clienti_unici DESC, pr.provider_name ASC;
```
</details>

### 75. Report completo per categoria (stile Esame di Stato)
Per ogni categoria di film, produci un report che mostri:
1. il nome della categoria;
2. il numero totale di film nella categoria;
3. il titolo e l'incasso (`revenue`) del film con maggiore incasso nella categoria;
4. il fatturato totale generato dai pagamenti sugli abbonamenti legati ai film di quella categoria.

<details>
<summary>Mostra soluzione</summary>

```sql
WITH top_film_categoria AS (
    SELECT c.category_id,
           c.name AS categoria,
           f.title AS film_top_incasso,
           f.revenue AS max_revenue,
           ROW_NUMBER() OVER (
               PARTITION BY c.category_id
               ORDER BY f.revenue DESC, f.title ASC
           ) AS rn
    FROM category c
    INNER JOIN film_category fc ON c.category_id = fc.category_id
    INNER JOIN film f ON fc.film_id = f.film_id
),
conteggio_categoria AS (
    SELECT category_id,
           COUNT(DISTINCT film_id) AS num_film
    FROM film_category
    GROUP BY category_id
),
fatturato_categoria AS (
    SELECT fc.category_id,
           ROUND(SUM(p.amount), 2) AS fatturato_abbonamenti
    FROM film_category fc
    INNER JOIN inventory i ON fc.film_id = i.film_id
    INNER JOIN subscription s ON i.inventory_id = s.inventory_id
    INNER JOIN payment p ON s.subscription_id = p.subscription_id
    GROUP BY fc.category_id
)
SELECT t.categoria,
       cc.num_film,
       t.film_top_incasso,
       t.max_revenue,
       COALESCE(fcat.fatturato_abbonamenti, 0) AS fatturato_abbonamenti
FROM top_film_categoria t
INNER JOIN conteggio_categoria cc ON t.category_id = cc.category_id
LEFT JOIN fatturato_categoria fcat ON t.category_id = fcat.category_id
WHERE t.rn = 1
ORDER BY fatturato_abbonamenti DESC;
```
</details>
