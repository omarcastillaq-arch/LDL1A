# LDL1A - Life Data Link v1 Revision A

## Monitor Multimodal de Signos Vitales · Hardware PCB

### Descripción
LDL1A es la primera revisión del hardware del monitor multimodal de signos vitales Life Data Link. Esta PCB integra los componentes necesarios para adquisición simultánea de ECG y PPG con sincronización temporal precisa.

### Componentes Principales

| Componente | Función | Interfaz |
|-----------|---------|----------|
| **nRF52840** | MCU + BLE 5.0 | — |
| **ADS1292R** | ECG AFE (24-bit, 2 CH) | SPI @ 4 MHz |
| **MAX30102** | PPG (Red 660nm + IR 880nm) | I2C @ 400 kHz |

### Especificaciones del PCB

| Parámetro | Valor |
|-----------|-------|
| Capas | 4 (señal - GND - power - señal) |
| Tamaño | [Ver archivos Gerber] |
| Acabado | ENIG (para mejor soldabilidad) |
| Impedancia controlada | Sí (50Ω para líneas RF BLE) |

### Conexión de Sensores Centrales

#### Sensor PPG para Carótida
El sensor PPG en configuración de **reflectancia** se conecta al MAX30102 y se posiciona lateral al músculo esternocleidomastoideo sobre la arteria carótida:

```
Posición del sensor PPG carótida:

        ┌─── Mandíbula
        │
  ECM ──┤  ● ← Sensor PPG (reflectancia)
  (músculo)│    sobre arteria carótida
        │
        └─── Clavícula

Conexión:
  Sensor PPG ──[Cable flex 30cm]──► Conector J2 (I2C)
    VDD ────────────────────────── Pin 1 (3.3V)
    GND ────────────────────────── Pin 2 (GND)
    SDA ────────────────────────── Pin 3 (P0.20)
    SCL ────────────────────────── Pin 4 (P0.21)
    INT ────────────────────────── Pin 5 (P0.15)
```

#### Sensor PPG para Axilar
Alternativa al sensor carotídeo, el sensor axilar captura el pulso de la arteria axilar:

```
Posición del sensor PPG axilar:

       ┌─── Hombro
       │
  Pectoral ─┤  ● ← Sensor PPG
  mayor     │    en hueco axilar
       │
       └─── Brazo

Notas de diseño:
  - Mayor desafío de humedad (sudoración)
  - Requiere clip mecánico con presión controlada
  - Cable flexible apantallado recomendado
```

#### Electrodos ECG
```
Configuración Lead-I estándar:

    RA ●──────────────────────── Electrodo brazo derecho
       │                           (ADS1292R IN1P)
       │
    LA ●──────────────────────── Electrodo brazo izquierdo
       │                           (ADS1292R IN1N)
       │
    RL ●──────────────────────── Electrodo pierna derecha
                                   (ADS1292R RLD)
```

### Consideraciones de Diseño para Humedad

La operación en sitios corporales centrales (cuello, axila) requiere protección contra humedad:

| Componente | Protección |
|-----------|-----------|
| PCB principal | Conformal coating acrílico (IPC-CC-830C, clase 3) |
| Sensor PPG carótida | Encapsulado con ventana óptica de cuarzo sellada |
| Sensor PPG axilar | Encapsulado IP67 + coating hidrofóbico |
| Conectores | Sellado perimetral de silicona |
| Electrodos ECG | Gel conductor con backing impermeable |

### Diseño Mecánico

#### Enclosure Principal
- Material: ABS médico (biocompatible ISO 10993)
- Dimensiones: Compacto para montaje torácico
- Sellado: IP54 mínimo (salpicaduras y polvo)

#### Clip de Sensor Carotídeo
```
Vista lateral del clip:

    ┌─────────────┐
    │   Padding   │ ← Silicona médica (Shore A 30)
    │   silicona  │
    ├─────────────┤
    │ Sensor PPG  │ ← Ventana óptica
    ├─────────────┤
    │   PCB flex  │
    └──────┬──────┘
           │ Cable a unidad principal
```

- Presión de contacto: 5-20 mmHg (resorte calibrado)
- Fijación: Banda adhesiva médica 3M™ Tegaderm™

### Archivos del Repositorio

```
LDL1A/
├── README.md              ← Este archivo
├── .gitignore
├── Final/
│   ├── Lifedatalink_v1_revA_GERBER.zip    ← Archivos de fabricación
│   ├── Lifedatalink_v1_revA_BOM.xlsx      ← Bill of Materials
│   └── Lifedatalink_v1_revA_GERBER/       ← Gerbers individuales
│       ├── *-F_Cu.gtl           (capa frontal de cobre)
│       ├── *-B_Cu.gbl           (capa posterior de cobre)
│       ├── *-In1_Cu.g2          (capa interna 1 - GND)
│       ├── *-In2_Cu.g3          (capa interna 2 - Power)
│       ├── *-F_SilkS.gto       (serigrafía frontal)
│       ├── *-B_SilkS.gbo       (serigrafía posterior)
│       ├── *-F_Mask.gts         (máscara de soldadura frontal)
│       ├── *-B_Mask.gbs         (máscara de soldadura posterior)
│       ├── *-Edge_Cuts.gm1      (contorno de la PCB)
│       ├── *-PTH.drl            (taladros pasantes)
│       ├── *-NPTH.drl           (taladros no-pasantes)
│       └── *-all.pos            (posiciones de componentes)
│
└── docs/
    └── HARDWARE_CENTRAL_SENSORS.md   ← Guía de sensores centrales
```

### Repositorios Relacionados
- **[lifedatalink_firmware](https://github.com/jgrana2/lifedatalink_firmware)** - Firmware del nRF52840
- **[LDL1B](https://github.com/jgrana2/LDL1B)** - Hardware revisión B
- **[LDL1A-DevKit](https://github.com/jgrana2/LDL1A-DevKit)** - Kit de desarrollo y validación

### Licencia
MIT License - Copyright (c) 2020-2026 Life Data Link / Horizon Medical
