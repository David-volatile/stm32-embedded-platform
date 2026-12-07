## 3. Componentes y huellas del STM32F411

La regla que seguimos: los componentes pasivos se asignan por **tamaño de encapsulado**, no por valor
(`0603` para valores chicos, `0805` para varios µF). Lo que depende de una pieza concreta se deja como
pendiente hasta elegir el modelo..

### 3.1 Componentes de soporte del microcontrolador

| Función | Componente | Referencia | Huella | Estado |
|---|---|---|---|---|
| Desacople de VDD | 3 × 100 nF | Nota AN4488 de ST | `C_0603_1608Metric` | Verificar en el documento |
| Capacitor general de VDD | 4,7 µF (mínimo), 10 µF recomendado | Nota AN4488 de ST | `C_0805_2012Metric` | Elegir modelo |
| Desacople de VDDA | 100 nF + 1 µF | Nota AN4488 de ST | `C_0603_1608Metric` | Verificar valores |
| Capacitor de VCAP1 | 4,7 µF de baja ESR | Nota AN4488 de ST | `C_0603` o `C_0805` | Confirmar requisitos |
| Reset (NRST) | 100 nF | Nota AN4488 de ST | `C_0603_1608Metric` | Verificar conexión |
| BOOT0 | Resistencia de 10 kΩ a GND | Esquemático de referencia | `R_0603_1608Metric` | Pendiente |
| Cristal principal (HSE) | 8 MHz | Datasheet del STM32F411 | Según modelo elegido | Elegir cristal |
| Capacitores del cristal | 22 pF (provisorios) | Según carga del cristal | `C_0603_1608Metric` | Calcular valor |
| Programación (SWD) | Header de 4 pines | Esquemático | `PinHeader_1x04_P2.54mm_Vertical` | Verificar pines |
