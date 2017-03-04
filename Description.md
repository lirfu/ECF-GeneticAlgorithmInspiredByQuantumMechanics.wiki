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
Kut Θ je realni broj
a = cos(Θ)
b = sin(Θ)
```
Normalizacija je zadovoljena:
```
|a|```<sup>2</sup>``` + |b|^2 = cos^2(Θ) + sin^2(Θ) = 1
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
[ Θ1 | Θ2 | ... | Θi | ... | Θn ]
```

# Algorithm (QIGA)

**START**
1. Initialize the population (qRAM qbits are set into superposition)
2. Measure the qRAMs (generate classical bit strings)
3. Evaluate the measurements (bit strings)
4. Keep the best (elitism)
5. Update the rest of population with quantum gates
6. Measure the qRAMs (generate classical bit strings)
7. Evaluate the measurements (bit strings)
8. **CHECK CONDITION**
9. if condition isn't satisfied
    * Jump to **4.**
**END**

#### 1.
