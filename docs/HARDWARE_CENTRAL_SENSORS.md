# Guía de Sensores Centrales para Life Data Link

## Introducción
Este documento describe las especificaciones y consideraciones de diseño para sensores PPG en sitios arteriales centrales (carótida y axilar) usados con el monitor Life Data Link.

## 1. Sensor PPG Carotídeo

### 1.1 Principio de Operación
El sensor PPG en modo **reflectancia** ilumina la piel sobre la arteria carótida con LEDs rojo (660nm) e infrarrojo (880nm) del MAX30102 y detecta la luz reflejada. Las pulsaciones arteriales modulan la cantidad de luz absorbida por la hemoglobina.

### 1.2 Posicionamiento
- **Localización anatómica**: Lateral al músculo esternocleidomastoideo (ECM), tercio medio del cuello
- **Profundidad arterial**: ~1-2 cm bajo la piel (accesible para PPG de reflectancia)
- **Lado**: Preferiblemente derecho (menor variabilidad vs aorta)

### 1.3 Especificaciones del Sensor
| Parámetro | Especificación |
|-----------|---------------|
| Tipo | Reflectancia |
| Chip | MAX30102 (remoto vía cable I2C) |
| Ventana óptica | Cuarzo fundido, Ø 8mm, AR coated |
| Distancia LED-PD | 3-5 mm (óptimo para tejido cervical) |
| Padding | Silicona médica Shore A 30 |
| Presión de contacto | 5-15 mmHg |
| Cable | FPC 6 pines, 30 cm, con blindaje |
| Sellado | IP67 (inmersión 1m, 30min) |

### 1.4 Fijación
- **Primaria**: Banda adhesiva médica (3M Tegaderm Film 1624W)
- **Secundaria**: Collar ajustable con cierre magnético
- **Duración de adhesión**: 8-24 horas típico

### 1.5 Artefactos y Mitigación
| Artefacto | Causa | Mitigación |
|-----------|-------|------------|
| Movimiento | Rotación cervical | Padding blando + fijación firme |
| Deglución | Movimiento muscular | Filtro de artefactos por software |
| Presión excesiva | Oclusión parcial | Resorte calibrado (5-15 mmHg) |
| Sudoración | Humedad cervical | Coating hidrofóbico + ventilación |

## 2. Sensor PPG Axilar

### 2.1 Posicionamiento
- **Localización**: Hueco axilar, sobre el paquete vasculonervioso
- **Arteria target**: Arteria axilar (continuación de subclavia)

### 2.2 Desafíos Específicos
1. **Humedad**: La axila es una zona de alta sudoración
   - Solución: Sensor con coating super-hidrofóbico + carcasa ventilada
2. **Movimiento del brazo**: Mayor amplitud de movimiento que cuello
   - Solución: Clip con resorte y base articulada
3. **Tejido adiposo**: Mayor variabilidad de profundidad arterial
   - Solución: Corrientes de LED más altas (15-25 mA)

### 2.3 Especificaciones
| Parámetro | Especificación |
|-----------|---------------|
| Tipo | Reflectancia |
| LED current | 15-25 mA (mayor que carótida) |
| Fijación | Clip mecánico con brazo articulado |
| Sellado | IP67 + nano-coating hidrofóbico |
| Cable | Silicona médica, 40 cm |

## 3. Electrodos ECG para Monitorización Continua

### 3.1 Configuración Lead-I
| Electrodo | Posición | Función |
|-----------|----------|---------|
| RA (derecho) | Infraclavicular derecho | IN1P del ADS1292R |
| LA (izquierdo) | Infraclavicular izquierdo | IN1N del ADS1292R |
| RL (referencia) | Cresta ilíaca derecha | Right Leg Drive |

### 3.2 Tipo de Electrodos Recomendados
- **Monitorización continua**: Ag/AgCl con gel sólido (3M Red Dot 2560)
- **Duración**: 24-72 horas
- **Impedancia**: < 5 kΩ a 10 Hz
- **Preparación de piel**: Limpieza con alcohol, abrasión suave opcional

## 4. Consideraciones de EMC (Compatibilidad Electromagnética)
- Cables de sensor blindados (trenza de cobre estañado)
- Filtros de ferrita en conectores
- Plano de tierra continuo en PCB
- Separación de trazas analógicas y digitales ≥ 2mm
