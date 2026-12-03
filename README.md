# Norze777

Sklep internetowy **e-commerce** z ubraniami w stylu alternatywnym.

Projekt zrealizowany w 3-osobowym zespole (październik 2024 – styczeń 2025).

**Technologie:** React · Inertia · Laravel · PHP · MySQL

---

## Wymagania

- [Git](https://git-scm.com/)
- [PHP](https://www.php.net/) i [Composer](https://getcomposer.org/)
- [Node.js](https://nodejs.org/) z npm
- [XAMPP](https://www.apachefriends.org/) (lub inny lokalny serwer MySQL)

## Instalacja

1. Sklonuj repozytorium do wybranego folderu:

   ```bash
   git clone https://github.com/Matyniu430/norze777.git
   cd norze777
   ```

2. Zainstaluj zależności:

   ```bash
   composer install
   npm install
   ```

3. Utwórz plik konfiguracyjny i wygeneruj klucz aplikacji:

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

## Baza danych

1. Otwórz **XAMPP Control Panel** i kliknij **Start** przy **MySQL** (oraz przy **Apache**, jeśli chcesz używać phpMyAdmin).

2. Utwórz pustą bazę danych o nazwie **`norze`** – np. w phpMyAdmin pod adresem [http://localhost/phpmyadmin](http://localhost/phpmyadmin) → **Nowa** → nazwa `norze` → kodowanie `utf8mb4_unicode_ci` → **Utwórz**.

3. Sprawdź dane połączenia w pliku `.env` (poniżej domyślne ustawienia XAMPP):

   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=norze
   DB_USERNAME=root
   DB_PASSWORD=
   ```

4. Utwórz wszystkie tabele i wypełnij je danymi:

   ```bash
   php artisan migrate --seed
   ```

   `migrate` tworzy tabele na podstawie plików z `database/migrations`, a `--seed` dodaje do nich przykładowe dane.

## Uruchomienie

Upewnij się, że **MySQL w XAMPP jest uruchomiony**, a następnie otwórz **dwa terminale** i w każdym uruchom jedno polecenie:

| Terminal 1 | Terminal 2 |
|---|---|
| `npm run dev` | `php artisan serve` |

Aplikacja będzie dostępna pod adresem [http://localhost:8000](http://localhost:8000).

## Rozwiązywanie problemów

- **`composer install` zgłasza niezgodną wersję PHP** – użyj PHP 8.1–8.4 albo zainstaluj zależności z pominięciem tego wymagania:

  ```bash
  composer install --ignore-platform-req=php
  ```

- **Błąd `SQLSTATE[HY000] [2002]` lub `Connection refused`** – MySQL nie jest uruchomiony. Włącz go w XAMPP Control Panel.

- **Błąd `Unknown database 'norze'`** – baza nie została utworzona. Wróć do kroku 2 w sekcji „Baza danych”.
