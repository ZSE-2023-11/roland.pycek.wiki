## **Funkcje skrótu (hash):**
Funkcje skrótu, zwane również funkcjami haszującymi,
są to algorytmy kryptograficzne, które przekształcają dane wejściowe o dowolnej długości na stałą długość wyjściową, nazywaną skrótem. 
Każda zmiana w danych wejściowych powinna skutkować zupełnie innym skrótem. Funkcje skrótu są powszechnie używane do bezpiecznego przechowywania haseł.

## **Sól (salt):**
Sól to losowy dodatek, który jest dodawany do danych przed ich przetworzeniem przez funkcję skrótu. 
Celem soli jest zapobieganie atakom typu "ataki słownikowe" lub "ataki brute force". Każde hasło ma swoją unikalną sól, 
co oznacza, że nawet jeśli dwa użytkownicy mają identyczne hasła, to ich skróty będą różne ze względu na unikalne sole.

## **Funkcje derivacji klucza (Key Derivation Functions - KDF):**
Są one używane do generowania kluczy kryptograficznych na podstawie istniejącego klucza lub hasła. 
Pomagają one zwiększyć bezpieczeństwo kluczy poprzez dodatkowe operacje, utrudniając atakującym odgadnięcie oryginalnego klucza. 
Popularnym zastosowaniem KDF jest generowanie kluczy używanych w procesie uwierzytelniania.

## **Algorytmy szyfrowania:**
Są one używane do zakrywania danych w taki sposób, aby były one zrozumiałe tylko dla uprawnionych osób lub systemów. 
Istnieje wiele różnych algorytmów szyfrowania, takich jak AES (Advanced Encryption Standard) czy RSA (Rivest-Shamir-Adleman). 
Wybór konkretnego algorytmu zależy od kontekstu i wymagań bezpieczeństwa.

## **Protokoły autentykacji:**
Są to zbiory zasad i procedur, które służą do weryfikacji tożsamości użytkownika, urządzenia lub systemu. 
Przykłady to protokół OAuth używany w kontekście autoryzacji dostępu do zasobów online oraz protokół SSL/TLS wykorzystywany do zabezpieczania komunikacji internetowej.

***

# Przykłady:
```php
<?php
//Przedstawić przykłady kodu do zapisu zaszyfrowanych danych w bazie(pomijamy connect tylko zapis)
$username = "user";
$password = "password";
$hashedPassword = password_hash($password, PASSWORD_DEFAULT);
$query = "INSERT INTO users (username, password) VALUES ('$username', '$hashedPassword')";


//Przedstawić kod sprawdzający dane logowania z szyfrowaniem
$loginUsername = "user";
$loginPassword = "password";
$query = "SELECT password FROM users WHERE username='$loginUsername'";
$result = mysqli_query($conn, $query);
if ($result) {
    $row = mysqli_fetch_assoc($result);
    $storedPassword = $row['password'];

    if (password_verify($loginPassword, $storedPassword)) {
        echo "Logowanie powiodło się!";
    } else {
        echo "Błędne dane logowania.";
    }
} else {
    echo "Błąd podczas sprawdzania danych logowania: " . mysqli_error($conn);
}
?>
```
