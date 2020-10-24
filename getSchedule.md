## Razred
```java
import tk.thesuperlab.jea.JEAClient;
```

## Uporaba
Metoda ```getSchedule``` se uporablja za pridobivanje urnika uporabnika.

## Zgradba
```java
jeaclient.getSchedule();
```

## Primer
```java
JEAToken token = new JEAToken("uporabniskoime", "geslo");
JEAClient client = new JEAClient(token);

//Izpišemo urnik
System.out.println(client.getSchedule());
```

## Vrne
Metoda vrne JSON String urnika.