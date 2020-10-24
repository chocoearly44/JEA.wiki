## Razred
```java
import tk.thesuperlab.jea.JEAClient;
```

## Uporaba
Metoda ```getFutureEvaluations``` se uporablja za pridobivanje prihodnjih ocenjevanj uporabnika.

## Zgradba
```java
jeaclient.getFutureEvaluations();
```

## Primer
```java
JEAToken token = new JEAToken("uporabniskoime", "geslo");
JEAClient client = new JEAClient(token);

//Izpišemo ocenjevanja
System.out.println(client.getFutureEvaluations());
```

## Vrne
Metoda vrne JSON String prihodnjih ocenjevanj.