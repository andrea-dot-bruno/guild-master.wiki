> [!NOTE]
> Tutte le formule riportate rispettano gli arrotondamenti dei tipi di dato utilizzati, anche se in questa appendice non sono riportati.
## Parametri di un dungeon
### Difficoltà
La difficoltà $D$ è un numero intero casuale tra $10$ e $80$.
### Durata
La durata in giorni del dungeon dipende dalla difficoltà:

```math
T = 1 + \frac{D - 10}{20}
```

### Ricompensa
La ricompensa del dungeon dipende dalla difficoltà:

```math
R_{\text{oro}} = 60T + 2D
```

La ricompensa in esperienza dipende dalla difficoltà.

```math
R_{\text{exp}} = 20 + 3D
```

## Generazione casuale di un eroe
### Armi
Le probabilità nell'assegnamento dell'arma destra sono uguali per entrambe le classi:

| Fascia | Knight | Mage | Probabilità |
| --- | --- | --- | --- |
| Base | Bronze Sword | Basic Wand | 60% |
| Intermedia | Iron Sword | Ember Wand | 30% |
| Avanzata | Steel Sword | Moonstone Scepter | 10% |

La mano sinistra invece ha una probabilità del 20% di ricevere uno scudo, altrimenti rimane vuota.
### Potenza degli equipaggiamenti
| Equipaggiamento | Potenza |
| --- | --- |
| Left Fist | 1 |
| Right Fist | 1 |
| Bronze Sword | 10 |
| Iron Sword | 15 |
| Steel Sword | 20 |
| Basic Wand | 10 |
| Ember Wand | 17 |
| Moonstone Scepter | 25 |
| Shield | 7 |
## Curve di livello degli eroi
### Knight

```math
E_{\text{Knight}}(L) = 100 + 50(L - 1)
```

### Mage

```math
E_{\text{Mage}}(L) = 150 + 35(L - 1)
```

## Esito di una spedizione
### Calcolo della potenza dell'equipaggiamento di un eroe
La potenza dell'equipaggiamento di un eroe è la somma della potenza dell'oggetto nella mano sinistra e nella mano destra:

```math
P_{\text{equip}} = P_{\text{sinistra}} + P_{\text{destra}}
```

### Calcolo della potenza di un eroe
La potenza di un eroe è determinata dalla somma della potenza del suo equipaggiamento, più un bonus di due punti per ogni livello successivo al primo:

```math
P_{\text{eroe}} = P_{\text{equip}} + 2(L - 1)
```

### Calcolo della potenza del party
La potenza del gruppo è la somma delle singole potenze degli eroi:

```math
P_{\text{gruppo}} = \sum P_{\text{eroe}}
```

### Calcolo della probabilità di vittoria
La probabilità di successo $p(\text{W})$ è calcolata semplicemente come il rapporto tra la potenza totale del gruppo e la difficoltà del dungeon:

```math
p(\text{W}) = \begin{cases}
\;\;\;\,1 & \text{se } P_{\text{gruppo}} \geq D\\
\frac{P_{\text{gruppo}}}{D} & \text{altrimenti}
\end{cases}
```

### Determinare la vittoria di una spedizione
Viene estratto un numero casuale $r$ con `Math.random()`. Se il numero è minore della probabilità di successo, allora la spedizione tornerà alla gilda vittoriosa:

```math
\begin{cases}
r < p(\text{W}) & \text{Vittoria} \\
r \geq p(\text{W}) & \text{Sconfitta}
\end{cases}
```

## Costo di un eroe
### Stipendio
Lo stipendio di ciascun eroe dipende dalla potenza del suo equipaggiamento:

```math
S_{\text{eroe}} = 5 + \frac{P_{\text{equip}}}{2}
```

### Reclutamento
Il costo di reclutamento è pari a cinque volte la potenza dell'equipaggiamento dell'eroe:

```math
C_{\text{rec}} = 5 \cdot P_{\text{equip}}
```
