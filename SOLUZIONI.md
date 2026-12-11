# 75 Soluzioni SQL Spiegate — Sakila25 (MariaDB) — 5ª Superiore ITIA

Guida completa alle soluzioni dei **75 esercizi SQL** di [ESERCIZI.pdf](ESERCIZI.pdf) sul database **Sakila25**. Per ogni esercizio sono riportati la query verificata su **MariaDB 11** e una spiegazione didattica dei concetti SQL utilizzati.

---

## Livello 1 — Query di base (`SELECT`, `DISTINCT`, `ORDER BY`, `LIMIT`)

### 1. Elenco completo delle categorie
```sql
SELECT category_id, name
FROM category
ORDER BY name ASC;
```
**Spiegazione:** `SELECT` seleziona le colonne richieste dalla tabella `category`; `ORDER BY name ASC` ordina i risultati in ordine alfabetico crescente (`ASC` è il valore predefinito ma renderlo esplicito migliora la leggibilità).

### 2. Titoli e valutazioni dei film
```sql
SELECT title, rating, runtime
FROM film;
```
**Spiegazione:** Proiezione semplice (operazione $\pi$ dell'algebra relazionale) delle tre colonne richieste dalla tabella `film`, senza filtri né ordinamenti.

### 3. I 10 film con valutazione più alta
```sql
SELECT title, rating
FROM film
ORDER BY rating DESC, title ASC
LIMIT 10;
```
**Spiegazione:** `ORDER BY rating DESC, title ASC` ordina per valutazione decrescente e usa il titolo come criterio secondario in caso di parità. `LIMIT 10` tronca l'output alle prime 10 righe dopo l'ordinamento.

### 4. I 5 film con maggiore incasso
```sql
SELECT title, release_date, revenue
FROM film
ORDER BY revenue DESC
LIMIT 5;
```
**Spiegazione:** Ordina tutti i film per `revenue` (incasso al botteghino) dal maggiore al minore e restituisce solo i primi 5.

### 5. Tipologie distinte di carte di credito
```sql
SELECT DISTINCT card_type
FROM cards
ORDER BY card_type;
```
**Spiegazione:** `DISTINCT` elimina i duplicati dalla proiezione su `card_type`, restituendo ogni circuito una sola volta in ordine alfabetico.

### 6. Provider ordinati per tipo e nome
```sql
SELECT provider_name, type, country
FROM provider
ORDER BY type ASC, provider_name ASC;
```
**Spiegazione:** Ordinamento multi-colonna: i record vengono prima raggruppati visivamente per `type` (`flatrate`, poi `rent`) e all'interno di ciascun tipo ordinati alfabeticamente per `provider_name`.

### 7. I 10 pagamenti più recenti
```sql
SELECT payment_id, customer_id, amount, payment_date
FROM payment
ORDER BY payment_date DESC
LIMIT 10;
```
**Spiegazione:** Le colonne `DATETIME` sono ordinabili cronologicamente: `DESC` posiziona le date più recenti in cima.

---

## Livello 2 — Filtri e operatori (`WHERE`, `AND/OR`, `BETWEEN`, `IN`, `LIKE`, `IS NULL`)

### 8. Film lunghi oltre due ore e mezza
```sql
SELECT title, runtime
FROM film
WHERE runtime > 150
ORDER BY runtime DESC;
```
**Spiegazione:** `WHERE runtime > 150` applica una selezione ($\sigma$) sulle sole righe che superano strettamente 150 minuti, poi le ordina dalla durata maggiore alla minore.

### 9. Film con valutazione in un intervallo
```sql
SELECT title, rating
FROM film
WHERE rating BETWEEN 8.5 AND 8.7
ORDER BY rating DESC;
```
**Spiegazione:** L'operatore `BETWEEN a AND b` equivale a `rating >= 8.5 AND rating <= 8.7` (entrambi gli estremi sono inclusi).

### 10. Clienti di genere femminile registrati su specifici provider
```sql
SELECT first_name, last_name, email, provider_id
FROM customer
WHERE gender = 'female'
  AND provider_id IN (1, 2, 3);
```
**Spiegazione:** Combina due condizioni con `AND`. L'operatore `IN (1, 2, 3)` è una forma più compatta e leggibile rispetto a `(provider_id = 1 OR provider_id = 2 OR provider_id = 3)`.

### 11. Ricerca per pattern sul titolo
```sql
SELECT title, release_date
FROM film
WHERE title LIKE 'The %'
   OR title LIKE '%Star%'
ORDER BY title;
```
**Spiegazione:** Con `LIKE`, il carattere jolly `%` rappresenta zero o più caratteri qualsiasi: `'The %'` trova i titoli che iniziano con `"The "` (lo spazio evita parole come `"There"`), mentre `'%Star%'` trova `"Star"` in qualsiasi posizione. Con la collation `utf8mb4_unicode_ci` il confronto è case-insensitive.

### 12. Attori con cognome che inizia per 'M' o 'S'
```sql
SELECT first_name, last_name
FROM actor
WHERE last_name LIKE 'M%'
   OR last_name LIKE 'S%'
ORDER BY last_name, first_name;
```
**Spiegazione:** Due pattern `LIKE` uniti da `OR` filtrano i cognomi che cominciano per `M` oppure `S`.

### 13. Abbonamenti di tipo noleggio (`rent`)
```sql
SELECT subscription_id, customer_id, start_date, end_date
FROM subscription
WHERE type = 'rent'
ORDER BY start_date DESC;
```
**Spiegazione:** Filtro esatto su stringa (`type = 'rent'`) con ordinamento cronologico inverso sulla data di inizio.

### 14. Indirizzi senza seconda riga (`address2`)
```sql
SELECT address, state, postal_code
FROM address
WHERE address2 IS NULL OR address2 = '';
```
**Spiegazione:** In SQL il valore `NULL` non si confronta mai con `=` (che restituirebbe `UNKNOWN`), ma sempre con `IS NULL`. Aggiungere `OR address2 = ''` gestisce anche eventuali stringhe vuote.

### 15. Film non in inglese con alta popolarità
```sql
SELECT title, language_iso_639_1, popularity
FROM film
WHERE language_iso_639_1 <> 'en'
  AND popularity > 10
ORDER BY popularity DESC;
```
**Spiegazione:** `<>` (equivalente a `!=`) è l'operatore standard SQL di disuguaglianza. Entrambe le condizioni devono risultare vere (`AND`).

---

## Livello 3 — Funzioni su stringhe, date e logica condizionale

### 16. Nome completo degli attori
```sql
SELECT actor_id,
       CONCAT(UPPER(last_name), ', ', first_name) AS attore
FROM actor
ORDER BY last_name, first_name;
```
**Spiegazione:** `UPPER()` trasforma il cognome in maiuscolo, `CONCAT()` unisce più stringhe in un'unica colonna calcolata e `AS attore` le assegna un alias leggibile.

### 17. Film usciti dal 2000 in poi
```sql
SELECT title, YEAR(release_date) AS anno_uscita
FROM film
WHERE YEAR(release_date) >= 2000
ORDER BY release_date DESC;
```
**Spiegazione:** `YEAR(release_date)` estrae l'anno intero da una colonna `DATETIME`. Nota: su tabelle molto grandi, scrivere `release_date >= '2000-01-01'` permette al DBMS di sfruttare eventuali indici sulla colonna data.

### 18. Durata in giorni di ogni sottoscrizione
```sql
SELECT subscription_id,
       type,
       start_date,
       end_date,
       DATEDIFF(end_date, start_date) AS durata_giorni
FROM subscription
ORDER BY durata_giorni DESC, subscription_id ASC;
```
**Spiegazione:** `DATEDIFF(data1, data2)` calcola `data1 - data2` in giorni interi (ignorando l'orario). È possibile ordinare usando direttamente l'alias `durata_giorni` perché `ORDER BY` viene valutato dopo `SELECT`.

### 19. Classificazione dei film per durata (`CASE WHEN`)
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
**Spiegazione:** L'espressione `CASE WHEN ... THEN ... ELSE ... END` valuta le condizioni in ordine dall'alto verso il basso e si ferma alla prima vera. Poiché la prima clausola cattura `< 90`, la seconda (`<= 140`) copre automaticamente l'intervallo `[90, 140]`.

### 20. Dominio email dei clienti
```sql
SELECT first_name,
       last_name,
       email,
       SUBSTRING_INDEX(email, '@', -1) AS dominio_email
FROM customer
LIMIT 20;
```
**Spiegazione:** `SUBSTRING_INDEX(str, delim, count)` con `count = -1` restituisce tutto ciò che si trova a destra dell'ultima occorrenza del delimitatore `'@'`, isolando così il dominio.

### 21. Età approssimativa dei clienti
```sql
SELECT first_name,
       last_name,
       DATE(date_of_birth) AS data_nascita,
       TIMESTAMPDIFF(YEAR, date_of_birth, CURDATE()) AS eta
FROM customer
ORDER BY eta ASC, last_name ASC;
```
**Spiegazione:** `TIMESTAMPDIFF(YEAR, inizio, fine)` calcola gli anni compiuti tra due date tenendo conto del mese e del giorno (molto più preciso di `YEAR(CURDATE()) - YEAR(date_of_birth)`). `DATE()` mostra solo la parte data senza l'orario.

---

## Livello 4 — Aggregazioni e raggruppamenti (`GROUP BY`, `HAVING`)

### 22. Statistiche globali sui film
```sql
SELECT COUNT(*) AS totale_film,
       MIN(runtime) AS durata_min,
       MAX(runtime) AS durata_max,
       ROUND(AVG(runtime), 1) AS durata_media,
       SUM(revenue) AS incasso_totale
FROM film;
```
**Spiegazione:** Senza `GROUP BY`, le funzioni di aggregazione (`COUNT`, `MIN`, `MAX`, `AVG`, `SUM`) collassano l'intera tabella in una sola riga di riepilogo. `ROUND(valore, 1)` arrotonda la media a una cifra decimale.

### 23. Numero di clienti per genere
```sql
SELECT gender, COUNT(*) AS numero_clienti
FROM customer
GROUP BY gender;
```
**Spiegazione:** `GROUP BY gender` partiziona la tabella per valore distinto di `gender`, e `COUNT(*)` conta le righe di ciascun gruppo.

### 24. Numero di carte per circuito
```sql
SELECT card_type, COUNT(*) AS totale_carte
FROM cards
GROUP BY card_type
ORDER BY totale_carte DESC;
```
**Spiegazione:** Raggruppa per `card_type`, conta le carte per circuito e ordina i gruppi dal più numeroso al meno numeroso usando l'alias `totale_carte`.

### 25. Sottoscrizioni e durata media per tipologia
```sql
SELECT type,
       COUNT(*) AS totale_sottoscrizioni,
       ROUND(AVG(DATEDIFF(end_date, start_date)), 1) AS durata_media_giorni
FROM subscription
GROUP BY type;
```
**Spiegazione:** È possibile annidare una funzione scalare (`DATEDIFF`) dentro una funzione di aggregazione (`AVG`): prima viene calcolata la durata di ogni singola riga, poi viene calcolata la media per ciascun gruppo `type`.

### 26. Incassi mensili del 2025
```sql
SELECT MONTH(payment_date) AS mese,
       COUNT(*) AS numero_pagamenti,
       SUM(amount) AS totale_incassato
FROM payment
WHERE YEAR(payment_date) = 2025
GROUP BY MONTH(payment_date)
ORDER BY mese ASC;
```
**Spiegazione:** `WHERE` filtra le singole righe **prima** del raggruppamento (solo anno 2025); `GROUP BY MONTH(payment_date)` aggrega per numero del mese (`1`–`12`).

### 27. Lingue con almeno 3 film
```sql
SELECT language_iso_639_1,
       COUNT(*) AS numero_film,
       ROUND(AVG(rating), 2) AS rating_medio
FROM film
GROUP BY language_iso_639_1
HAVING COUNT(*) >= 3
ORDER BY numero_film DESC;
```
**Spiegazione:** Differenza chiave tra `WHERE` e `HAVING`: `WHERE` filtra singole righe prima del `GROUP BY`, mentre `HAVING` filtra i **gruppi già aggregati** (qui manteniamo solo le lingue con almeno 3 film).

### 28. Clienti con spesa totale superiore a 50
```sql
SELECT customer_id,
       COUNT(*) AS num_pagamenti,
       SUM(amount) AS spesa_totale
FROM payment
GROUP BY customer_id
HAVING SUM(amount) > 50
ORDER BY spesa_totale DESC;
```
**Spiegazione:** Raggruppa i pagamenti per `customer_id`, calcola la somma degli importi e usa `HAVING SUM(amount) > 50` per escludere i clienti che non superano la soglia.

### 29. Decenni di uscita dei film
```sql
SELECT FLOOR(YEAR(release_date) / 10) * 10 AS decennio,
       COUNT(*) AS numero_film,
       ROUND(AVG(rating), 2) AS rating_medio
FROM film
GROUP BY decennio
ORDER BY decennio ASC;
```
**Spiegazione:** Dividendo l'anno per `10`, prendendo la parte intera con `FLOOR()` e moltiplicando di nuovo per `10`, qualunque anno tra `1990` e `1999` diventa `1990`. MariaDB consente di raggruppare direttamente per l'alias calcolato `decennio`.

---

## Livello 5 — Join tra più tabelle (`INNER JOIN`, `LEFT JOIN`, join N:M)

### 30. Film con il nome della lingua originale
```sql
SELECT f.title, l.english_name AS lingua
FROM film f
INNER JOIN language l ON f.language_iso_639_1 = l.language_iso_639_1
ORDER BY f.title;
```
**Spiegazione:** `INNER JOIN` collega la chiave esterna `film.language_iso_639_1` alla chiave primaria `language.language_iso_639_1`. Gli alias di tabella (`f`, `l`) rendono la query più breve e disambiguano le colonne con lo stesso nome.

### 31. Clienti con città e nazione di residenza
```sql
SELECT c.first_name, c.last_name, ci.city, co.country
FROM customer c
INNER JOIN address a ON c.address_id = a.address_id
INNER JOIN city ci ON a.city_id = ci.city_id
INNER JOIN country co ON ci.country_id = co.country_id
ORDER BY co.country, ci.city, c.last_name;
```
**Spiegazione:** Catena di tre `INNER JOIN` che risale la gerarchia normalizzata degli indirizzi: `customer → address → city → country`.

### 32. Numero di clienti per nazione
```sql
SELECT co.country, COUNT(c.customer_id) AS numero_clienti
FROM country co
LEFT JOIN city ci ON co.country_id = ci.country_id
LEFT JOIN address a ON ci.city_id = a.city_id
LEFT JOIN customer c ON a.address_id = c.address_id
GROUP BY co.country_id, co.country
ORDER BY numero_clienti DESC;
```
**Spiegazione:** Usare `LEFT JOIN` a partire da `country` garantisce che compaiano anche eventuali nazioni senza clienti (con conteggio `0`). Nota fondamentale: si usa `COUNT(c.customer_id)` e **non** `COUNT(*)`, perché `COUNT(*)` conterebbe `1` anche per le righe con `c.customer_id IS NULL`.

### 33. Film appartenenti alla categoria 'Drama'
```sql
SELECT f.title, YEAR(f.release_date) AS anno, f.rating
FROM film f
INNER JOIN film_category fc ON f.film_id = fc.film_id
INNER JOIN category c ON fc.category_id = c.category_id
WHERE c.name = 'Drama'
ORDER BY f.rating DESC;
```
**Spiegazione:** Per attraversare una relazione molti-a-molti (N:M) si passa attraverso la tabella associativa `film_category`, che contiene le chiavi esterne verso `film` e `category`.

### 34. Numero di film e durata media per categoria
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
**Spiegazione:** `LEFT JOIN` da `category` include tutte le categorie; `COUNT(fc.film_id)` conta i film effettivamente associati e `AVG(f.runtime)` ignora automaticamente eventuali `NULL`.

### 35. Cast completo con ruolo interpretato
```sql
SELECT f.title,
       CONCAT(a.first_name, ' ', a.last_name) AS attore,
       fa.`character` AS personaggio
FROM actor a
INNER JOIN film_actor fa ON a.actor_id = fa.actor_id
INNER JOIN film f ON fa.film_id = f.film_id
WHERE a.first_name = 'Tom' AND a.last_name = 'Hanks';
```
**Spiegazione:** Join N:M tra `actor` e `film` tramite `film_actor`. La colonna `` `character` `` è racchiusa tra backtick perché `CHARACTER` è una parola riservata in SQL/MariaDB.

### 36. Attori presenti in più di un film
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
**Spiegazione:** È buona norma includere `a.actor_id` nel `GROUP BY` (oltre a nome e cognome) per evitare di fondere per errore due attori omonimi.

### 37. Catalogo film disponibili per provider
```sql
SELECT p.provider_name,
       p.type,
       COUNT(i.inventory_id) AS film_in_catalogo
FROM provider p
LEFT JOIN inventory i ON p.provider_id = i.provider_id
GROUP BY p.provider_id, p.provider_name, p.type
ORDER BY film_in_catalogo DESC, p.provider_name ASC;
```
**Spiegazione:** Il `LEFT JOIN` tra `provider` e `inventory` preserva anche i provider con catalogo vuoto (`0` film), contati correttamente tramite `COUNT(i.inventory_id)`.

### 38. Spesa totale per cliente e circuito di carta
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
**Spiegazione:** Partendo dalla tabella dei fatti `payment`, collega sia il cliente (`customer`) sia la carta usata (`cards`), poi aggrega per coppia `(cliente, circuito)`.

---

## Livello 6 — Sottoquery (`IN`, `NOT IN`, `EXISTS`, scalari e correlate) e `UNION`

### 39. Film con durata superiore alla media
```sql
SELECT title, runtime
FROM film
WHERE runtime > (SELECT AVG(runtime) FROM film)
ORDER BY runtime DESC;
```
**Spiegazione:** Poiché non è consentito usare funzioni di aggregazione direttamente nella `WHERE` (`WHERE runtime > AVG(runtime)` dà errore), si usa una **sottoquery scalare** che restituisce un unico valore numerico (la durata media).

### 40. Film con il rating massimo assoluto
```sql
SELECT title, rating, YEAR(release_date) AS anno
FROM film
WHERE rating = (SELECT MAX(rating) FROM film);
```
**Spiegazione:** A differenza di `ORDER BY rating DESC LIMIT 1`, confrontare `rating = (SELECT MAX(rating) FROM film)` restituisce **tutti** gli eventuali film a pari merito al primo posto.

### 41. Film non presenti nell'inventario di alcun provider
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
**Spiegazione:** `NOT EXISTS` esegue un *anti-join*: per ogni film `f`, verifica che non esista alcuna riga in `inventory` con lo stesso `film_id`. È preferibile a `NOT IN` perché è immune dai problemi causati da eventuali valori `NULL` nella sottoquery.

### 42. Clienti che hanno effettuato almeno un noleggio (`rent`)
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
**Spiegazione:** `EXISTS` esegue un *semi-join*: si ferma appena trova la prima sottoscrizione `'rent'` del cliente, senza duplicare le righe del cliente (cosa che invece avverrebbe con un `INNER JOIN` senza `DISTINCT`).

### 43. Clienti con spesa superiore alla spesa media per cliente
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
**Spiegazione:** In SQL non si possono annidare due aggregazioni direttamente (`AVG(SUM(amount))` è invalido). Si usa quindi una **tabella derivata** (sottoquery nella `FROM` con alias obbligatorio `spese_clienti`) per calcolare prima la spesa di ciascun cliente, poi la media di quei totali, e confrontarla nella `HAVING`.

### 44. Film con il rating più alto per ciascuna lingua (subquery correlata)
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
**Spiegazione:** È una **sottoquery correlata** perché fa riferimento alla riga corrente della query esterna (`f.language_iso_639_1`). Per ogni film `f`, calcola il `MAX(rating)` limitato alla sua stessa lingua e tiene solo i film che raggiungono quel massimo.

### 45. Elenco unificato di attori e clienti (`UNION`)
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
**Spiegazione:** `UNION` concatena verticalmente i risultati di due query che devono avere lo **stesso numero di colonne** e tipi compatibili. `UNION` elimina eventuali righe identiche (mentre `UNION ALL` le mantiene). La clausola `ORDER BY` finale si applica all'intero risultato unificato.

---

## Livello 7 — Viste, CTE (`WITH`) e Window Functions (`RANK`, `ROW_NUMBER`, `OVER`)

### 46. Interrogare le viste esistenti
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
**Spiegazione:** Una **vista** (`VIEW`) è una query salvata nel database che si interroga esattamente come una tabella fisica, incapsulando join e aggregazioni complesse (`revenue_by_provider` e `film_list` sono già definite in `sakila25`).

### 47. Classifica dei provider per fatturato con percentuale sul totale (CTE)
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
**Spiegazione:** La **CTE** (*Common Table Expression*, introdotta da `WITH`) definisce un risultato intermedio nominato (`fatturato_provider`) riutilizzabile più volte nella query principale: qui viene letto sia per elencare i provider sia per calcolare il denominatore `SUM(fatturato)`. Moltiplicare per `100.0` garantisce la divisione decimale.

### 48. Classifica dei top 3 film più votati per ogni categoria (`ROW_NUMBER`)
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
**Spiegazione:** Classico problema *"Top-N per gruppo"*. `ROW_NUMBER() OVER (PARTITION BY c.category_id ORDER BY f.rating DESC, f.title ASC)` assegna un numero progressivo `1, 2, 3, ...` che riparte da `1` per ogni categoria. Poiché le window functions non possono comparire nella `WHERE`, si racchiude il calcolo in una CTE e si filtra `WHERE posizione <= 3` all'esterno.

### 49. Andamento cumulativo degli incassi mensili (`SUM() OVER`)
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
**Spiegazione:** Prima la CTE aggrega i pagamenti per mese; poi la window function `SUM(incasso_mese) OVER (ORDER BY mese)` calcola la **somma progressiva** (*running total*) dall'inizio dell'anno fino al mese corrente senza collassare le righe.

### 50. Analisi completa dei clienti migliori per nazione (`RANK` + CTE + Multi-JOIN)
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
**Spiegazione:** Pipeline a due CTE concatenate: la prima aggrega spesa e abbonamenti distinti per `(nazione, cliente)`, la seconda calcola la classifica per nazione con `RANK()` (che assegna la stessa posizione in caso di pari merito), e la `SELECT` finale filtra i primi 2 classificati per ciascuna nazione.

---

## Livello 8 — Aggregazioni condizionali (`CASE WHEN`), `GROUP_CONCAT` e analisi multi-tabella

### 51. Pivot degli abbonamenti `flatrate` e `rent` per cliente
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
**Spiegazione:** Tecnica di **aggregazione condizionale (pivot)**: inserendo `CASE WHEN ... THEN 1 ELSE 0 END` dentro `SUM()`, si contano selettivamente due categorie diverse su colonne affiancate in un'unica scansione della tabella.

### 52. Fatturato per nazione e genere del cliente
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
**Spiegazione:** Raggruppamento su due dimensioni (`country` e `gender`), utile per analisi incrociate del fatturato per segmento demografico e geografico.

### 53. Categorie di ogni film aggregate su una sola riga (`GROUP_CONCAT`)
```sql
SELECT f.title,
       GROUP_CONCAT(c.name ORDER BY c.name SEPARATOR ', ') AS categorie
FROM film f
INNER JOIN film_category fc ON f.film_id = fc.film_id
INNER JOIN category c ON fc.category_id = c.category_id
GROUP BY f.film_id, f.title
ORDER BY f.title;
```
**Spiegazione:** `GROUP_CONCAT()` è una funzione di aggregazione di MariaDB/MySQL che concatena in una singola stringa tutti i valori di un gruppo, consentendo di specificare sia l'ordinamento interno (`ORDER BY`) sia il separatore (`SEPARATOR ', '`).

### 54. Film disponibili su più di un provider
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
**Spiegazione:** Combina `COUNT(DISTINCT ...)` nella `HAVING` per filtrare i film presenti su almeno 2 piattaforme distinte e `GROUP_CONCAT(DISTINCT ...)` per elencare in modo leggibile i nomi dei provider.

### 55. Statistiche di pagamento per circuito di carta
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
**Spiegazione:** Unisce `cards` e `payment` su `card_id` e calcola un pannello completo di indicatori statistici (conteggio, minimo, massimo, media e somma) per ciascun circuito.

### 56. Clienti con carte in scadenza in un determinato anno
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
**Spiegazione:** Poiché `card_expiry_date` è memorizzata come stringa `MM/YY` (`CHAR`), `RIGHT(card_expiry_date, 2)` estrae gli ultimi due caratteri corrispondenti all'anno di scadenza.

### 57. Incasso medio per sottoscrizione di ciascun provider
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
**Spiegazione:** Attraversa 4 tabelle (`provider → inventory → subscription → payment`). Dividere `SUM(p.amount)` per `COUNT(DISTINCT s.subscription_id)` (invece di `AVG(p.amount)`) calcola correttamente la media per *sottoscrizione* anche qualora una sottoscrizione avesse più pagamenti associati.

### 58. Abbonamenti attivi in una specifica data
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
**Spiegazione:** Verifica l'appartenenza di una data fissa a un intervallo temporale `[start_date, end_date]` usando `BETWEEN`. Usare `DATE()` evita imprecisioni dovute all'orario memorizzato nel `DATETIME`.

### 59. Le 10 città con il maggior fatturato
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
**Spiegazione:** Risale dai pagamenti fino a `city` e `country`, raggruppa per `city_id` (per distinguere eventuali città omonime in nazioni diverse) e seleziona le prime 10 per fatturato.

### 60. Distribuzione dei film per fascia di incasso al botteghino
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
**Spiegazione:** Discretizza una variabile numerica continua (`revenue`) in fasce tramite `CASE WHEN` e raggruppa direttamente per la fascia calcolata.

---

## Livello 9 — Self-Join, operatori `ALL`/`ANY` e sottoquery avanzate

### 61. Coppie di film usciti nello stesso anno e nella stessa lingua (`SELF JOIN`)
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
**Spiegazione:** Un **SELF JOIN** mette in join una tabella con sé stessa usando due alias distinti (`f1`, `f2`). La condizione `f1.film_id < f2.film_id` è fondamentale: evita sia di accoppiare un film con sé stesso (`f1 = f2`), sia di produrre due volte la stessa coppia in ordine invertito (`(A, B)` e `(B, A)`).

### 62. Film più lunghi di tutti i film di categoria 'Animation' (`> ALL`)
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
**Spiegazione:** L'operatore `> ALL (subquery)` è vero solo se `runtime` supera **ogni singolo valore** restituito dalla sottoquery (equivalente a `runtime > (SELECT MAX(...) ...)` purché la sottoquery non restituisca `NULL`).

### 63. Coppie di clienti residenti nella stessa città (`SELF JOIN`)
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
**Spiegazione:** Poiché la città è collegata al cliente tramite `address`, si fa un doppio self-join passando per `a1.city_id = a2.city_id` e usando `c1.customer_id < c2.customer_id` per evitare duplicati simmetrici.

### 64. Provider con catalogo più ampio di almeno un provider `'rent'` (`> ANY`)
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
**Spiegazione:** `> ANY (subquery)` è vero se il valore supera **almeno uno** dei valori restituiti dalla sottoquery (cioè supera il minimo tra i cataloghi dei provider `'rent'`).

### 65. Clienti con sia abbonamenti `'flatrate'` sia noleggi `'rent'`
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
**Spiegazione:** Pattern classico di **intersezione relazionale**: si filtrano le sole tipologie di interesse con `WHERE s.type IN ('flatrate', 'rent')`, si raggruppa per cliente e si richiede `HAVING COUNT(DISTINCT s.type) = 2` (cioè devono comparire **entrambe** le tipologie distinte).

### 66. Clienti che hanno pagato ma non hanno mai noleggiato (`rent`)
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
**Spiegazione:** L'`INNER JOIN` con `payment` garantisce che il cliente abbia effettuato almeno un pagamento, mentre `WHERE NOT EXISTS (...)` esclude chiunque abbia anche una sola sottoscrizione di tipo `'rent'`.

### 67. Categorie con `rating` medio superiore alla media globale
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
**Spiegazione:** Confronta la media del gruppo (`AVG(f.rating)` nella `HAVING`) con la media scalare dell'intera tabella `film`.

---

## Livello 10 — Window Functions avanzate e sfide stile Esame di Stato

### 68. Classifica dei film per incasso con `DENSE_RANK`
```sql
SELECT DENSE_RANK() OVER (ORDER BY revenue DESC) AS posizione,
       title,
       revenue,
       rating
FROM film
ORDER BY posizione, title
LIMIT 15;
```
**Spiegazione:** Differenza tra funzioni di ranking:
- `ROW_NUMBER()`: `1, 2, 3, 4` (sempre univoco)
- `RANK()`: `1, 2, 2, 4` (salta il 3 dopo un pari merito)
- `DENSE_RANK()`: `1, 2, 2, 3` (nessun buco nella numerazione).

### 69. Suddivisione dei clienti in 4 fasce di spesa (`NTILE`)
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
**Spiegazione:** `NTILE(4)` divide l'insieme ordinato dei clienti in 4 gruppi di dimensione il più possibile uguale (quartili), dal quartile `1` (top 25% per spesa) al quartile `4` (bottom 25%).

### 70. Variazione mensile degli incassi nel 2025 (`LAG`)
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
**Spiegazione:** `LAG(colonna) OVER (ORDER BY mese)` legge il valore della riga **precedente** nell'ordinamento (per il mese `1` restituisce `NULL`). La variazione percentuale segue la formula $\frac{\text{attuale} - \text{precedente}}{\text{precedente}} \times 100$.

### 71. Media mobile a 3 mesi degli incassi del 2025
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
**Spiegazione:** La clausola di frame `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` limita la finestra di `AVG()` alla riga corrente e alle 2 righe precedenti (finestra scorrevole di 3 mesi), attenuando le oscillazioni mensili.

### 72. Scostamento del `rating` di ogni film rispetto alla media della propria categoria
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
**Spiegazione:** `AVG(f.rating) OVER (PARTITION BY c.category_id)` calcola la media di categoria mantenendo il dettaglio di ogni singolo film; sottraendola a `f.rating` si ottiene subito lo scostamento positivo o negativo rispetto alla media del genere.

### 73. Primo e ultimo pagamento per cliente con finestra temporale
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
**Spiegazione:** `MIN(payment_date)` e `MAX(payment_date)` individuano rispettivamente la prima e l'ultima transazione del cliente; `DATEDIFF()` tra i due estremi misura l'arco temporale di attività (fedeltà) in giorni.

### 74. Penetrazione clienti per provider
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
**Spiegazione:** `COUNT(DISTINCT p.customer_id)` evita di contare più volte lo stesso cliente che ha fatto più pagamenti sullo stesso provider; la sottoquery scalare `(SELECT COUNT(*) FROM customer)` fornisce il denominatore totale per la quota di penetrazione.

### 75. Report completo per categoria (stile Esame di Stato)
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
**Spiegazione:** Query di sintesi strutturata in **tre CTE indipendenti** (strategia *divide et impera* molto apprezzata all'Esame di Stato per evitare esplosioni cartesiane nei join multipli):
1. `top_film_categoria` individua il film con incasso massimo per ogni categoria (`rn = 1`);
2. `conteggio_categoria` conta i film per categoria senza farsi distorcere dal numero di pagamenti;
3. `fatturato_categoria` somma i pagamenti legati ai film di ogni categoria;
4. la query finale unisce le tre viste logiche (usando `LEFT JOIN` + `COALESCE(..., 0)` così da mostrare `0` per eventuali categorie senza abbonamenti pagati).
