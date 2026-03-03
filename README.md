# Archivum - System Archiwizacji

## Opis
Archivum to nowoczesny system archiwizacji i zarządzania plikami, stworzony jako część platformy ODS Auth.

## Funkcje

### Główne
- Przesyłanie plików
- Zarządzanie archiwami
- Statystyki użytkowania
- Integracja z systemem logowania ODS Auth

### Bezpieczeństwo
- Wymagane logowanie do przesyłania plików
- Szyfrowane sesje użytkowników
- Ochrona przed nieautoryzowanym dostępem

## Użycie

1. Otwórz `index.html` w przeglądarce
2. Zaloguj się lub zarejestruj nowe konto
3. Przesyłaj i zarządzaj plikami

## API

Punkt końcowy API: `https://VXnet0x0.github.io/Archive-API`

## Wymagania

- Przeglądarka internetowa z obsługą JavaScript
- LocalStorage do przechowywania danych

## Konfiguracja

Zmień ustawienia w pliku `archive.json`:
- `maxFileSize` - maksymalny rozmiar pliku w bajtach
- `maxFilesPerUser` - maksymalna liczba plików na użytkownika
- `maxStoragePerUser` - maksymalna przestrzeń dyskowa

## Styl

System używa tego samego stylu co ODS Auth - nowoczesny, jasny design czarno-szaro-biały.

## Licencja

Wszystkie prawa zastrzeżone © 2024 ODS Auth System
