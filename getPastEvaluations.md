## Razred
```java
import tk.thesuperlab.jea.JEAClient;
```

## Uporaba
Metoda ```getPastEvaluations``` se uporablja za pridobivanje preteklih ocenjevanj uporabnika.

## Zgradba
```java
jeaclient.getPastEvaluations();
```

## Primer
```java
JEAToken token = new JEAToken("uporabniskoime", "geslo");
JEAClient client = new JEAClient(token);

//Izpišemo ocenjevanja
System.out.println(client.getPastEvaluations());
```

## Vrne
Metoda vrne JSON String preteklih ocenjevanj.