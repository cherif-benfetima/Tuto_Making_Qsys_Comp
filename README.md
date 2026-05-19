# Capteurs Sol + Suivi de Ligne — Interface Avalon & Nios II

## Description

Ce module ajoute au système Nios II existant :
- Une **interface Avalon-MM** pour le bloc `capteurs_sol_seuil` (ADC LTC2308 via SPI)
- L'intégration dans **Platform Designer (Qsys)** et le **TOP_LEVEL VHDL**
- Un **code C HAL/BSP** pour lire les capteurs et piloter les moteurs
- Un **algorithme PID de suivi de ligne** avec récupération en cas de perte

---

## Architecture globale

```
CLOCK_50 (50 MHz)
    │
    ▼
capteurs_avalon_interface
    ├── pll_2freqs (interne)
    │       ├── clk_40MHz ──► capteurs_sol_seuil (horloge SPI)
    │       └── clk_2KHz  ──► data_capture (acquisition auto)
    │
    ├── SPI ──► LTC_ADC_CONVST / LTC_ADC_SCK / LTC_ADC_SDI / LTC_ADC_SDO
    │
    └── Bus Avalon-MM 32 bits ──► Nios II (lecture/écriture registres)
```

---

## Fichiers VHDL

| Fichier | Rôle |
|---|---|
| `capteurs_sol_seuil.vhd` | Driver SPI LTC2308, 7 capteurs IR, seuillage |
| `capteurs_avalon_interface.vhd` | Interface Avalon-MM encapsulant le capteur |
| `PWM_avalon_interface.vhd` | Interface Avalon-MM pour les moteurs DC |
| `TOP_LEVEL.vhd` | Connexion FPGA ↔ nios_system |

---

## Interface Avalon capteurs

### Pourquoi une interface Avalon ?

Sans interface Avalon, le Nios II ne peut pas accéder directement aux signaux VHDL. L'interface Avalon expose les registres du composant sur le bus mémoire du processeur — le Nios II lit et écrit comme en mémoire normale.

### Carte mémoire (bus 32 bits)

| Offset | Accès | Contenu |
|---|---|---|
| `0x00` | R/W | **W** bits 15:8 = NIVEAU (seuil) / **R** bit0 = data_ready, bits 7:1 = vect_capt |
| `0x04` | R | data3 \| data2 \| data1 \| data0 (8 bits chacun) |
| `0x08` | R | 0x00 \| data6 \| data5 \| data4 (8 bits chacun) |

### Choix : PLL intégrée dans l'interface

La PLL `pll_2freqs` est instanciée **à l'intérieur** de `capteurs_avalon_interface`. Cela simplifie le TOP_LEVEL — une seule entrée `clk` (50 MHz) suffit. La PLL génère en interne :
- `clk_40MHz` pour le driver SPI
- `clk_2KHz` branché sur `data_capture` → acquisition automatique toutes les 0.5ms

```vhdl
pll2freqs: pll_2freqs
PORT MAP (
    areset  => NOT reset_n,  -- actif haut
    inclk0  => clk,          -- 50 MHz entrant
    c0      => clk_40MHZ,
    c1      => clk_2KHZ
);
```

> ⚠️ `areset` est actif haut → il faut inverser `reset_n` (actif bas).

---

## Intégration dans Qsys / Platform Designer

### Composants ajoutés

| Composant | Type | Adresse base | Adresse fin |
|---|---|---|---|
| `capteurs_avalon_interface_0` | Avalon-MM Slave 32 bits | `0x0000_0000` | `0x0000_000F` |
| `PWM_avalon_interface_0` | Avalon-MM Slave 16 bits | `0x0000_1040` | `0x0000_1043` |

### Exports des conduits capteurs

| Conduit Qsys | Signal | Direction | Broche TOP_LEVEL |
|---|---|---|---|
| `conduit_end_1` (adc_convst) | `ADC_CONVST` | OUT | `LTC_ADC_CONVST` |
| `conduit_end_2` (adc_sck) | `ADC_SCK` | OUT | `LTC_ADC_SCK` |
| `conduit_end_3` (adc_sdi) | `ADC_SDI` | OUT | `LTC_ADC_SDI` |
| `conduit_end_4` (adc_sdo) | `ADC_SDO` | IN | `LTC_ADC_SDO` |

---

## TOP_LEVEL VHDL

```vhdl
u0: nios_system
PORT MAP (
    clk_clk          => CLOCK_50,
    reset_reset_n    => KEY(0),
    -- SDRAM
    sdram_clk_clk    => DRAM_CLK,
    sdram_wire_addr  => DRAM_ADDR,
    sdram_wire_ba    => DRAM_BA,
    sdram_wire_cas_n => DRAM_CAS_N,
    sdram_wire_cke   => DRAM_CKE,
    sdram_wire_cs_n  => DRAM_CS_N,
    sdram_wire_dq    => DRAM_DQ,
    sdram_wire_dqm   => DRAM_DQM,
    sdram_wire_ras_n => DRAM_RAS_N,
    sdram_wire_we_n  => DRAM_WE_N,
    -- PWM moteurs
    pwm1_writeresponsevalid_n => MTRL_P,  -- dc_motor_p_L
    pwm2_writeresponsevalid_n => MTRL_N,  -- dc_motor_n_L
    pwm3_writeresponsevalid_n => MTRR_P,  -- dc_motor_p_R
    pwm4_writeresponsevalid_n => MTRR_N,  -- dc_motor_n_R
    -- Capteurs SPI
    adc_sdo_export    => LTC_ADC_SDO,
    adc_sdi_export    => LTC_ADC_SDI,
    adc_convst_export => LTC_ADC_CONVST,
    adc_sck_export    => LTC_ADC_SCK
);
```

---

## Code C — HAL/BSP

### Pourquoi HAL/BSP ?

Le BSP (Board Support Package) généré par Nios II EDS contient `system.h` qui définit automatiquement les adresses de tous les composants. Si Qsys réassigne une adresse, `system.h` se met à jour sans modifier le code C.

```c
// system.h généré automatiquement par Qsys :
#define CAPTEURS_AVALON_INTERFACE_0_BASE  0x0000
#define PWM_AVALON_INTERFACE_0_BASE       0x1040

// io.h fournit les macros d'accès :
IOWR_32DIRECT(base, offset, valeur)   // écriture 32 bits
IORD_32DIRECT(base, offset)           // lecture  32 bits
IOWR_16DIRECT(base, offset, valeur)   // écriture 16 bits (PWM)
```

### Écriture du seuil

```c
// bits 15:8 = NIVEAU
IOWR_32DIRECT(CAPTEURS_AVALON_INTERFACE_0_BASE, 0x00, (50 & 0xFF) << 8);
```

### Lecture des capteurs

```c
unsigned int status = IORD_32DIRECT(CAPTEURS_AVALON_INTERFACE_0_BASE, 0x00);
unsigned char vect_capt = (status >> 1) & 0x7F;   // 7 bits capteurs
```

---

## Logique de polling

### Problème initial

`data_ready` est fugace (dure ~0.25ms à 2KHz). Le Nios II à 50MHz est trop rapide pour le catcher en polling. Solution retenue : **lire directement avec un délai suffisant**.

```
clk_2KHz → acquisition toutes les 0.5ms
                │
                ▼
delay_ms(5) → on est sûr d'avoir des données fraîches
                │
                ▼
lire directement les registres
```

```c
while (1) {
    delay_ms(5);   // laisser une acquisition se terminer
    status    = IORD_32DIRECT(CAPT_BASE, 0x00);
    vect_capt = (uint8_t)((status >> 1) & 0x7F);
    // traitement...
}
```

---

## Algorithme PID de suivi de ligne

### Principe

Chaque capteur a une position pondérée sur l'axe gauche/droite :

```
Capteur :  C0   C1   C2   C3   C4   C5   C6
Position : -3   -2   -1    0   +1   +2   +3
           ←  gauche        centre       droite →
```

La position courante est la **moyenne pondérée** des capteurs actifs :

```c
error = sum_position / count;
// error > 0 → ligne à droite
// error < 0 → ligne à gauche
// error = 0 → ligne au centre
```

### Correcteur PID

```
output = KP × error + KI × intégrale + KD × dérivée

vitesse_gauche = BASE_SPEED - output
vitesse_droite = BASE_SPEED + output
```

| `error` | `output` | Gauche | Droite | Effet |
|---|---|---|---|---|
| `+3` (ligne à droite) | positif | ralentit | accélère | tourne à droite |
| `-3` (ligne à gauche) | négatif | accélère | ralentit | tourne à gauche |
| `0` (centré) | `0` | BASE | BASE | tout droit |

### Paramètres PID

| Paramètre | Valeur | Rôle |
|---|---|---|
| `KP` | `80` | Réactivité principale |
| `KI` | `0` | Correction dérive long terme (désactivé) |
| `KD` | `5` | Amortissement des oscillations |
| `BASE_SPEED` | `1900` | Vitesse de croisière (60.8% duty cycle) |
| `SPEED_MIN` | `1792` | Plancher (vitesse minimale sol avec piles) |
| `SPEED_MAX` | `4095` | Plafond |

### Réglage PID

| Symptôme | Action |
|---|---|
| Robot oscille en ligne droite | Baisser `KP` |
| Robot réagit trop lentement | Monter `KP` |
| Robot oscille en sortie de virage | Monter `KD` |
| Robot dérive progressivement | Augmenter `KI` légèrement |

---

## Récupération après perte de ligne

Quand `vect_capt == 0x00` (aucun capteur actif), le robot mémorise le côté où la ligne a disparu (`last_known_error`) et effectue un pivot sur place dans la bonne direction.

```
last_known_error > 0 → ligne perdue à DROITE → pivot GAUCHE
last_known_error < 0 → ligne perdue à GAUCHE → pivot DROITE
last_known_error = 0 → ligne perdue au centre → STOP
```

```c
if (vect_capt == 0x00) {
    if (last_known_error > 0.0f)      chercher_gauche();
    else if (last_known_error < 0.0f) chercher_droite();
    else                               stop_moteurs();
    continue;
}
```

### Pivot sur place

```c
// Pivot droite : roue droite ARRIERE, roue gauche AVANT
void chercher_droite(void) {
    set_moteur_droit (1, BACKWARD, SEARCH_SPEED);
    set_moteur_gauche(1, FORWARD,  SEARCH_SPEED);
}

// Pivot gauche : roue droite AVANT, roue gauche ARRIERE
void chercher_gauche(void) {
    set_moteur_droit (1, FORWARD,  SEARCH_SPEED);
    set_moteur_gauche(1, BACKWARD, SEARCH_SPEED);
}
```

---

## Calibration du seuil capteur

| Valeur mesurée | Surface |
|---|---|
| ~33-42 | Fond blanc |
| > 100 (attendu) | Ligne noire |

Seuil retenu : **NIVEAU = 50** (entre blanc et noir).

> Si la logique est inversée (noir = valeur basse), changer la comparaison dans `capteurs_sol_seuil.vhd` : `>` devient `<`.

---

## Dépendances

- Intel Quartus Prime 13.0 SP1
- Nios II EDS (BSP Editor + compilateur nios2-elf-gcc)
- Kit DE1-SoC (Cyclone IV E)
- Composant PLL `pll_2freqs` (MegaWizard, 50MHz → 40MHz + 2KHz)
- ADC LTC2308 (interface SPI sur la carte)