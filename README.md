# PWM Avalon-MM Interface — Contrôle de moteurs DC

## Description

Ce projet implémente une interface **Avalon Memory-Mapped (Avalon-MM)** pour un générateur PWM pilotant deux moteurs DC (gauche et droit) via un processeur **Nios II** intégré dans **Intel Qsys / Platform Designer**.


---

## Architecture

### Fichiers VHDL

| Fichier | Rôle |
|---|---|
| `PWM_generation.vhd` | Générateur PWM 16 kHz, 2 canaux (gauche/droit) |
| `PWM_avalon_interface.vhd` | Interface Avalon-MM slave encapsulant le PWM |
| `TOP_LEVEL.vhd` | Top-level connectant le système Nios II au FPGA |

### Schéma d'intégration

```
Nios II (data master)
        │
        ▼ Bus Avalon-MM (16 bits)
PWM_avalon_interface
  ├── reg_R (14 bits) ──► PWM_generation ──► MTRR_P / MTRR_N
  └── reg_L (14 bits) ──► PWM_generation ──► MTRL_P / MTRL_N
```

---

## Format des registres de commande (14 bits)

```
 Bit 13  │  Bit 12  │  Bits 11 à 0
─────────┼──────────┼───────────────────────────
  GO     │  DIR     │  Vitesse (0 à 4095)
  1=GO   │  0=AVANT │  Nombre de ticks PWM haut
  0=STOP │  1=ARRIÈRE│  (période totale = 3125)
```

### Calcul du duty cycle

```
Fréquence FPGA  : 50 000 000 Hz
Fréquence PWM   : 16 000 Hz
Période (ticks) : 50 000 000 / 16 000 = 3125 ticks

Duty cycle (%) = vitesse / 3125 × 100
```

---

## Carte mémoire Avalon

| Adresse maître | Signal `address` | Registre |
|---|---|---|
| `0x00001040` | `'0'` | Moteur **DROIT** |
| `0x00001042` | `'1'` | Moteur **GAUCHE** |

> Le pas est de **2 octets** car l'interface est 16 bits.

---

## Valeurs de commande prêtes à l'emploi

```
0x2xxx → GO=1, FORWARD
0x3xxx → GO=1, BACKWARD
0x0000 → STOP
```

### Tableau de référence (valeurs issues de la caractérisation moteur)

| Commande | Valeur HEX | Duty cycle |
|---|---|---|
| Démarrage AVANT (avec piles) | `0x2800` | 65.5% |
| Vitesse min sol DROIT | `0x2700` | 57.3% |
| Vitesse min sol GAUCHE | `0x2700` | 57.3% |
| Démarrage AVANT (sans piles) DROIT | `0x2850` | 68.1% |
| Démarrage AVANT (sans piles) GAUCHE | `0x2900` | 73.7% |
| Vitesse min sol (sans piles) | `0x2750` | 60.2% |
| ARRIÈRE moyen | `0x3800` | 65.5% |
| STOP | `0x0000` | 0% |

---

## Intégration dans Qsys / Platform Designer

### Configuration du composant

| Paramètre | Valeur |
|---|---|
| Interface | Avalon Memory-Mapped Slave |
| Data width | 16 bits |
| Address width | 1 bit (2 registres) |
| Adresse de base | `0x0000_1040` |
| Plage | `0x0000_1040` à `0x0000_1043` |

### Exports des conduits (dans Platform Designer)

| Conduit | Signal | Broche FPGA |
|---|---|---|
| `conduit_end_2` (pwm1) | `dc_motor_p_L` | `MTRL_P` |
| `conduit_end_3` (pwm2) | `dc_motor_n_L` | `MTRL_N` |
| `conduit_end_4` (pwm3) | `dc_motor_p_R` | `MTRR_P` |
| `conduit_end_5` (pwm4) | `dc_motor_n_R` | `MTRR_N` |

### Mapping dans le TOP_LEVEL

```vhdl
u0: nios_system
PORT MAP (
    ...
    pwm1_writeresponsevalid_n => MTRL_P,  -- dc_motor_p_L
    pwm2_writeresponsevalid_n => MTRL_N,  -- dc_motor_n_L
    pwm3_writeresponsevalid_n => MTRR_P,  -- dc_motor_p_R
    pwm4_writeresponsevalid_n => MTRR_N   -- dc_motor_n_R
);
```

---

## Test depuis Altera Monitor Program

### Procédure

1. Compiler et programmer le FPGA dans Quartus
2. Ouvrir **Altera Monitor Program**
3. Aller dans **Actions → Memory**
4. Saisir l'adresse `0x00001040`, mode **16-bit (Half-word)**
5. Écrire les valeurs de commande


---

## Caractérisation des moteurs

Tests réalisés hors sol et sur sol, avec et sans piles, pour déterminer les seuils de démarrage et de vitesse minimale en mouvement.

### Avec piles

| Roue | Démarrage (hors sol) | Min hors sol | Démarrage (sol) | Min sol |
|---|---|---|---|---|
| Droite | `0x2800` (65.5%) | `0x2600` | `0x2800` (65.5%) | `0x2700` |
| Gauche | `0x2800` (65.5%) | `0x2550` | `0x2800` (65.5%) | `0x2700` |

### Sans piles

| Roue | Démarrage (hors sol) | Min hors sol | Démarrage (sol) | Min sol |
|---|---|---|---|---|
| Droite | `0x2850` (68.1%) | `0x2700` | `0x2850` (68.1%) | `0x2750` |
| Gauche | `0x2900` (73.7%) | `0x2750` | `0x2850` (68.1%) | `0x2750` |

---

## Dépendances

- Intel Quartus Prime 13.0 SP1 (ou supérieur)
- Nios II EDS
- Kit DE1-SoC ou carte compatible (Cyclone V / Cyclone II)
- Composant PLL `pll_2freqs` (généré par MegaWizard)
