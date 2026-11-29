# 🏦 FileBank

**Schowaj swoje pliki za hasłem. Zero zależności, jeden plik w Pythonie.**

[English](README.md) · [Polski](README.pl.md)

![Python](https://img.shields.io/badge/python-3.8%2B-blue)
![Zależności](https://img.shields.io/badge/zale%C5%BCno%C5%9Bci-brak-brightgreen)
![Platforma](https://img.shields.io/badge/platforma-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey)
![Licencja](https://img.shields.io/badge/licencja-MIT-green)

FileBank to mała aplikacja desktopowa, która działa jak bank na Twoje pliki. Tworzysz **konto z hasłem**, wrzucasz do niego pliki i od tej chwili **nie ma ich ani na pulpicie, ani w żadnym folderze**. Zobaczyć, otworzyć, zmienić nazwę, wyeksportować albo usunąć je można tylko po zalogowaniu w aplikacji.

<!-- Dodaj tu zrzut ekranu: ![Zrzut ekranu FileBank](docs/screenshot.png) -->

## ✨ Funkcje

- 👤 **Wiele kont**, każde z własnym hasłem i własnymi prywatnymi plikami
- 🔒 **Szyfrowane przechowywanie**: pliki są zaszyfrowane i zapisane pod losowymi nazwami, a prawdziwe nazwy trzyma zaszyfrowany indeks
- 🙈 **Ukryty folder z danymi**, na który nie trafisz przypadkiem
- ➕ **Dodawanie, otwieranie, zmiana nazwy, eksport i usuwanie** plików, wszystko po zalogowaniu
- 💾 **Automatyczny zapis**: edytujesz otwarty plik w jego programie, a zmiany same wracają do banku
- 🔤 **Sortowanie kolumn**: kliknij *Nazwa*, *Rozmiar* lub *Dodano*, żeby posortować (drugie kliknięcie odwraca kolejność)
- 📦 **Eksport hurtowy**: przy więcej niż 2 plikach trafiają one do jednego nowego folderu, bez klikania OK przy każdym
- 🧹 **Opcjonalne usuwanie oryginałów** zaraz po dodaniu
- 🌍 **Interfejs po polsku i angielsku**
- 🌗 **Tryb jasny i ciemny**, oba zapamiętywane między uruchomieniami
- 📎 **Brak zależności**: tylko biblioteka standardowa Pythona

## 🚀 Szybki start

Potrzebujesz Pythona 3.8 lub nowszego z Tkinterem (na Windowsie i macOS jest w standardzie).

```bash
git clone https://github.com/TWOJ-LOGIN/filebank.git
cd filebank
python filebank.py
```

Na Debianie/Ubuntu może trzeba najpierw doinstalować Tkintera:

```bash
sudo apt install python3-tk
```

Potem:

1. Wejdź w zakładkę **Nowe konto** i załóż konto.
2. Zaloguj się i kliknij **Dodaj pliki**.
3. Kliknij plik dwa razy, żeby go otworzyć. Zmiany zapiszą się same.

## 🔐 Jak to działa

| Co | Jak |
|---|---|
| Sprawdzanie hasła | `scrypt` (N=2¹⁴, r=8, p=1) z losową solą dla każdego konta |
| Szyfrowanie plików | strumień klucza SHAKE-256 z losowym nonce, w blokach po 1 MB |
| Integralność | HMAC-SHA256 z całego pliku (encrypt-then-MAC), więc manipulacja zostanie wykryta |
| Nazwy plików | tylko w zaszyfrowanym indeksie; na dysku pliki mają losowe nazwy, np. `3fa9c1….dat` |
| Lokalizacja danych | Windows: `%LOCALAPPDATA%\BankPlikow` · Linux/macOS: `~/.bankplikow` |

Gdy otwierasz plik, jest on rozszyfrowany do folderu tymczasowego, żeby zwykłe programy mogły go odczytać. Folder jest czyszczony przy wylogowaniu lub zamknięciu aplikacji.

## ⚠️ Uwagi o bezpieczeństwie

Przeczytaj to, zanim powierzysz FileBankowi coś ważnego.

- **Hasła nie da się odzyskać.** Zapomnisz je i pliki przepadają na zawsze.
- **Kryptografia jest zbudowana ręcznie z elementów biblioteki standardowej i nie była audytowana.** Do ukrycia plików przed rodziną, współlokatorami i przypadkowym ciekawskim wystarczy. Do naprawdę wrażliwych danych użyj sprawdzonego narzędzia, takiego jak [VeraCrypt](https://www.veracrypt.fr/) lub [age](https://github.com/FiloSottile/age).
- Dopóki plik jest otwarty, jego rozszyfrowana kopia leży w folderze tymczasowym.
- Wyeksportowane pliki to zwykłe, niezaszyfrowane kopie.
- *Usuń oryginały* robi zwykłe usunięcie, a nie bezpieczne wymazanie, więc oryginał teoretycznie można jeszcze odzyskać z dysku specjalistycznymi narzędziami.
- Nazwy kont, liczba plików i ich przybliżone rozmiary nie są ukryte.
- FileBank nie chroni przed złośliwym oprogramowaniem, keyloggerami ani kimś, kto już przejął Twój komputer.

## 🗂️ Struktura projektu

```
filebank/
├── filebank.py      # cała aplikacja
├── README.md
├── README.pl.md
└── LICENSE
```

## 🛣️ Pomysły na przyszłość

- Zmiana hasła
- Foldery wewnątrz konta
- Przeciąganie i upuszczanie plików
- Wyszukiwanie i filtrowanie
- Opcjonalne użycie biblioteki `cryptography` (AES-GCM)

Pull requesty, zgłoszenia i pomysły są mile widziane.

## 📄 Licencja

[MIT](LICENSE)
