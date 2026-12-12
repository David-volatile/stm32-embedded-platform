## 1. Componentes y huellas del STM32F411

Los componentes se irán seleccionando según sus requisitos eléctricos y el espacio disponible en la PCB. **Las huellas indicadas son provisorias hasta elegir cada modelo.**

### 1.1 Componentes de soporte del microcontrolador

| Función | Componente | Referencia | Huella | Estado |
|---|---|---|---|---|
| Desacople de VDD | 3 × 100 nF | Nota AN4488 de ST | `C_0603_1608Metric` | Verificar en el documento |
| Capacitor general de VDD | 4,7 µF (mínimo), 10 µF recomendado | Nota AN4488 de ST | `C_0805_2012Metric` | Elegir modelo |
| Desacople de VDDA | 100 nF + 1 µF | Nota AN4488 de ST | `C_0603_1608Metric` | Verificar valores |
| Capacitor de VCAP1 | 4,7 µF de baja ESR | Nota AN4488 de ST | `C_0603` o `C_0805` | Confirmar requisitos |
| Reset (NRST) | 100 nF | Nota AN4488 de ST | `C_0603_1608Metric` | Verificar conexión |
| BOOT0 | Resistencia de 10 kΩ a GND | Esquemático de referencia | `R_0603_1608Metric` | Pendiente |
| Cristal principal (HSE) | 8 MHz | Datasheet del STM32F411 | Según modelo elegido | Elegir cristal |
| Capacitores del cristal | 12 pF (provisorios) | Según carga del cristal | `C_0603_1608Metric` | Calcular valor |
| Programación (SWD) | Header de 4 pines | Esquemático | `PinHeader_1x04_P2.54mm_Vertical` | Verificar pines |

## 1.2 Huella del microcontrolador (U2)

- El símbolo es `STM32F411CEUx` y la huella muestra un pad central numerado 49 (GND), lo que sugiere el
  encapsulado UFQFPN-48. 
- La huella que trae KiCad probablemente sea `Package_DFN_QFN:QFN-48-1EP_7x7mm_P0.5mm_EP5.6x5.6mm`.
- **Sin verificar:** nombre exacto, medidas y paso de pines contra el plano de ST (datasheet DS10314,
  sección de encapsulados).
  
*(ver `flight_computer.svg` o `README.md`)*

## 1.3 Cristal

Los dos capacitores se calculan con la fórmula estándar C = 2 × (CL − Cparásita), donde CL es la capacidad de
carga que pide el cristal. Con 12 pF, el cristal tendría que pedir CL ≈ 10 pF (suponiendo ~4 pF parásitos).
Es un ejemplo, no una conclusión: hasta elegir el modelo, los 22 pF son provisorios.


### 1.4 Pendientes

### 1.4 Pendientes

- [ ] Confirmar en AN4488 los valores de VDD, VDDA, VCAP1 y NRST.
- [ ] Confirmar si VBAT va directo a 3,3 V cuando no hay batería.
- [ ] Verificar la huella de U2 contra el plano de ST (DS10314).
- [ ] Elegir el cristal definitivo y calcular sus capacitores con su CL.
- [ ] Confirmar en el datasheet que SWDIO es PA13 y SWCLK es PA14.
- [ ] Decidir el modo de uso de BOOT0.
