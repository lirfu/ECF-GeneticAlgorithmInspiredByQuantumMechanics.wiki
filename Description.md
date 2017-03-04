# Components

## qBIT:

Superpozicija je pojava u kojoj se elementarna čestica može nalaziti u dva ili više različitih 'kvantnih stanja' istovremeno, fokusiramo se na binarni sustav sa 2 stanja.

Superpozicija jednog qBita opisana je vjerojatnostima mjerenja qBita u jednom od stanja:
```
|q> = a |0> + b |1> ,  a,b su kompleksni brojevi
```
uz normalizaciju:
```
|a|^2 + |b|^2 = 1
```

Prostor stanja jednog qBita prikazuje se sferom radijusa 1, gdje nasuprotne točke (polovi) predstavljaju klasična stanja.<br>
Kvantno stanje jednog qBita prikazuje se jednim vektorom iz središta sfere do točke na njenoj površini.

Pojednostavljenje opisa qBita može se izvesti uklanjanjem 3. dimenzije, na slijedeći način:
```
|q> = a |0> + b |1> ,  a,b su realni brojevi
```
uz normalizaciju:
```
|a|^2 + |b|^2 = 1
```

Prostor stanja jednog qBita prikazuje se kružnicom radijusa 1, gdje nasuprotne točke (polovi) predstavljaju klasična stanja.<br>
Kvantno stanje jednog qBita prikazuje se jednim vektorom iz središta kružnice do točke na njenoj površini.

Sada se otvara mogućnost jednostavnog opisa kvantnog stanja, samo jednom varijablom i to kutom vektora:
```
Kut θ je realni broj
a = cos(θ)
b = sin(θ)
```
Normalizacija je zadovoljena:
```
|a|^2 + |b|^2 = cos^2(θ) + sin^2(θ) = 1
```

## qRAM (kvantni registar)

Kvantni registar pohranjuje više qBita u zadanom redoslijedu, te omogućuje ne-destruktivno čitanje i zapisivanje istih.
```
[ q1 | q2 | ... | qi | ... | qn ] , qi je i-ti qBit
```

Simulacija kvantnog registra pohranjuje vjerojatnosti npr. pojednostavljenih kvantnih stanja:
```
 a1 | a2 | ... | ai | ... | an
 b1 | b2 | ... | bi | ... | bn , a,b su realni brojevi
```

Uz dodatno pojednostavljenje opisa kvantnih stanja, registar pohranjuje samo kutove kvantnih stanja:
```
[ θ1 | θ2 | ... | θi | ... | θn ]
```

# Algorithm (QIGA)

**START**
1.  Inicijaliziraj populaciju
2.  Izmjeri qRAM (pretvorba qBita u klasični bit)
3.  Evaluiraj klasična mjerenja (niz bitova)
4.  Pohrani najboljeg (elitizam)
5.  Ostatak populacije izmijeni kvantnim vratima
6.  Izmjeri qRAM (pretvorba qBita u klasični bit)
7.  Evaluiraj klasična mjerenja (niz bitova)
8.  **PROVJERI UVIJET**
9.  Ako uvijet nije zadovoljen
    * Skoči na **4.**

**KRAJ**

## 1. Inicijaliziraj populaciju

Stvori se zadan broj kvantnih registara veličine *n*.

Svaki qBit svakog registra postavi se u stanje superpozicije:
```
|q> = (|0> + |1>) / sqrt(2)
```
Na taj način ostvarujemo jednaku vjerojatnost mjerenja qBita u svakom od stanja (50% : 50%).

## 2. Izmjeri qRAM (pretvorba qBita u klasični bit) 

Svaki qBit svakog qRAMa pretvori se u klasični bit.<br>Time svaki qRAM postaje registrom klasičnih bitova (sadrži niz bitova).

Mjerenje qBita vrši se nasumičnim odabirom boolean vrijednosti na temelju vjerojatnosti qBita:

```
Random r = new Random(0, 1)  // Stvori generator nasumičnih realnih brojeva iz intervala (0, 1)

bool bit = r.next() > cos^2(θ)
```

Vrijednosti klasičnih bitova pohranjuju se u klasični registar i proslijeđuju evaluacijskoj funkciji za izračun fitnessa.

## 5. Ostatak populacije izmijeni kvantnim vratima

Korištenjem kvantnih vrata ostatak populacije (dakle bez najbolje jedinke) se umjerava s najboljom jedinkom. Na taj način ostatak populacije teži k najboljoj jedinci, tj. umjerava svoje osobine s njome.<br>U konačnici ostvaruje se koncentracija populacije oko najbolje jedinke.

Brzina 'učenja' (konvergencije) određena je kutom zakreta (δθ) koji se isčitava iz look-up tablice.<br>Look-up tablicu zadajemo sami, ovisno o problemu za koji ju koristimo.



Rezultat se šalje na ponovno mjerenje i evaluiranje.