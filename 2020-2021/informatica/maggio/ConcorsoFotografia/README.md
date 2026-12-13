# Concorso Fotografico

Sito in PHP e MySQL per gestire un concorso fotografico: iscrizione con verifica via email, caricamento delle foto, voti, commenti, moderazione e classifica finale in PDF.

Progetto scolastico dell'anno 2020-2021, senza framework: PHP procedurale, MySQL, Bootstrap.

## Requisiti

- PHP 8 con le estensioni `mysqli`, `gd` e `mbstring`
- MySQL 5.7 o superiore (servono colonne generate ed eventi)
- Un account SMTP per inviare le email di verifica

## Avvio

1. Creare il database e importare lo schema:

   ```bash
   mysql -u root -e "CREATE DATABASE db_auth"
   mysql -u root db_auth < php/sql/db_auth.sql
   ```

2. Compilare `php/config.ini` con i dati del database e del server SMTP:

   ```ini
   [database]
   host = localhost
   username = root
   password =
   db = db_auth

   [mail]
   server = smtp.example.com
   port = 587
   auth = 1
   encryption = tls
   username = tu@example.com
   password = la-tua-password
   ```

   Le credenziali non vanno committate. In un progetto vero userei variabili d'ambiente.

3. Avviare il server di sviluppo dalla cartella `php/`:

   ```bash
   cd php
   php -S 127.0.0.1:8000
   ```

4. Aprire <http://127.0.0.1:8000/newLogin.php>.

## Primo utente

La registrazione manda un token via email, che va inserito al primo accesso. Per provare il sito senza configurare la posta, si può creare un utente già verificato dal database:

```sql
INSERT INTO members
  (member_surname, member_name, member_password, member_email, member_token,
   member_profile_picture, member_verified, is_admin, is_locked)
VALUES
  ('Test', 'User', '<hash>', 'test@example.com', 'aaaa', 'default.png', 1, 1, 0);
```

`<hash>` si genera con `php -r 'echo password_hash("Test1234", PASSWORD_DEFAULT);'`.

## Come è fatto

- `php/classes/DBController.php`: connessione e query, con prepared statement per i dati dell'utente.
- `php/classes/Auth.php` e `authCookieSessionValidate.php`: token di sessione, cookie "ricordami" con selettore e validatore hashati.
- `php/classes/Member.php`: utenti, foto, voti, commenti, blocco temporaneo.
- `php/sql/db_auth.sql`: schema completo, con colonna generata per la media, trigger di log e indice per le conversazioni.
- `php/scaricapdf.php`: classifica in PDF con TCPDF.
- `php/mail/`: PHPMailer, incluso nel progetto.

## Funzioni principali

- Registrazione con token di verifica via email
- Login, logout e "ricordami" a 30 giorni
- Caricamento foto con descrizione, modifica, eliminazione e segnalazione
- Un voto per utente per foto, media calcolata dal database
- Commenti e messaggi tra utenti
- Pannello admin: membri, foto segnalate, votazioni, blocco di 24 ore
- Classifica esportata in PDF

## Note

`php/config.ini` contiene ancora credenziali reali, ed è nel repository dal 2021: vanno considerate compromesse e cambiate. In un progetto nuovo quel file non entrerebbe in git.
