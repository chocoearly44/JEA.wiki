## Razred
```java
import tk.thesuperlab.jea.JEAClient;
```

## Uporaba
Metoda ```getGrades``` se uporablja za pridobivanje ocen uporabnika.

## Zgradba
```java
jeaclient.getGrades();
```

## Primer
```java
JEAToken token = new JEAToken("uporabniskoime", "geslo");
JEAClient client = new JEAClient(token);

//Izpišemo ocene
System.out.println(client.getGrades());
```

## Vrne
Metoda vrne JSON String ocen.