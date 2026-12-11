# Docker Sakila25 (MariaDB)

Ambiente Docker pronto all'uso con il database **Sakila25** (versione moderna di Sakila dedicata a film e piattaforme di streaming) su **MariaDB 11**, pensato per esercitazioni di **SQL e Basi di Dati (5ª superiore ITIA)**.

Il dump SQL è già adattato per MariaDB e viene importato automaticamente al primo avvio del container, senza bisogno di chiavi API TMDB.

## Prerequisiti

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (oppure Docker Engine + Docker Compose)

## Avvio rapido

1. Clona il repository e spostati nella cartella:
   ```bash
   git clone https://github.com/<tuo-username>/docker-sakila25.git
   cd docker-sakila25
   ```
2. Costruisci l'immagine e avvia il container:
   ```bash
   docker compose up -d --build
   ```
3. Verifica che il container sia `healthy`:
   ```bash
   docker compose ps
   ```

## Connessione al database

### Da terminale (client MariaDB integrato)
```bash
docker compose exec db mariadb -u sakila -psakila_password sakila25
```

### Da client grafico (DBeaver, HeidiSQL, DataGrip, ecc.)
| Parametro | Valore |
| :--- | :--- |
| **Host** | `localhost` |
| **Porta** | `3306` |
| **Database** | `sakila25` |
| **Utente** | `sakila` |
| **Password** | `sakila_password` |
| **Password root** | `root_password` |

## Reset del database

Per ricreare il database da zero (rieseguendo lo script di inizializzazione):

```bash
docker compose down -v
docker compose up -d --build
```

## Struttura del database `sakila25`

- **Catalogo film:** `film`, `actor`, `film_actor`, `category`, `film_category`, `language`
- **Piattaforme e inventario:** `provider`, `inventory`
- **Clienti e indirizzi:** `customer`, `address`, `city`, `country`, `cards`
- **Abbonamenti e pagamenti:** `subscription`, `payment`
- **Viste:** `actor_info`, `customer_list`, `film_list`, `revenue_by_provider`

## Esercizi SQL

Il file [ESERCIZI.pdf](ESERCIZI.pdf) contiene **75 esercizi SQL progressivi** (dal livello base fino a CTE, Window Functions e report stile Esame di Stato).

## Crediti e licenza

Il dataset di base deriva dal progetto [lilhuss26/sakila25](https://github.com/lilhuss26/sakila25) (Copyright © 2025 Hussam ElNemr, rilasciato con licenza **MIT**), adattato in `db/sakila25_mariadb.sql` per piena compatibilità con MariaDB 11 (`utf8mb4_unicode_ci` e viste con `SQL SECURITY INVOKER`).
