## Razred
```java
import tk.thesuperlab.jea.JEAToken;
```

## Uporaba
Objekt ```JEAToken``` je uporabljen za avtentikacijo uporabnika v eAsistentovo omrežje.
> :warning: **POZOR**: Ključ za dostop uporabnika se spremeni vsake 24 ur, zato je priporočljivo, da se objekt deklarira pred vsako deklaracijo JEAClient-a.

## Zgradba
```java
JEAToken token = new JEAToken("uporabniskoime", "geslo");
```