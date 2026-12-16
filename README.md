# TP Final — Programación Concurrente 2026

Sistema de procesamiento concurrente de transacciones de pago modelado con una Red de Petri en Java 17. La ejecución se coordina mediante un `Monitor`, Workers `H0`–`H4` y políticas de selección aleatoria o de prioridad de alto riesgo.

## Requisitos

- JDK 17 o superior.
- Maven compatible con el proyecto (se recomienda Maven 3.9+).
- Windows y Linux validados. No se requiere un IDE específico.

## Compilar y ejecutar pruebas

Desde la raíz del repositorio:

```bash
mvn clean test
```

Para compilar el programa sin volver a ejecutar los tests:

```bash
mvn -DskipTests package
```

**PowerShell (Windows):** si Maven interpreta de forma incorrecta un argumento `-D`, encerralo entre comillas:

```powershell
mvn "-DskipTests" package
```

## Ejecutar el programa principal

La clase de entrada es `app.Main` (no `ar.edu.unc.concurrente.Main`). Ejecutala desde la raíz del proyecto, después de compilar:

```bash
java -cp target/classes app.Main
```

Sin argumentos realiza **una corrida completa de 200 transacciones** usando `RANDOM`, seed `2026` y tiempos `BASELINE`. Normalmente tarda varias decenas de segundos.

Para consultar las opciones **sin ejecutar transacciones**:

```bash
java -cp target/classes app.Main --help
```

### Opciones

| Opción | Valores / comportamiento | Predeterminado |
|---|---|---|
| `--policy` | `RANDOM` o `PRIORITY` | `RANDOM` |
| `--seed` | entero largo (seed del selector aleatorio) | `2026` |
| `--target` | cantidad positiva de transacciones completas | `200` |
| `--scale` | factor positivo de tiempos; `1.0` = baseline, `1.05` = 5 % mayor | `1.0` |
| `--timeout-seconds` | tiempo máximo para completar la corrida | `60` |
| `--log` | ruta del log de esa corrida | `results/logs/` |
| `--help` | muestra ayuda y termina | — |

Las opciones se escriben como `--clave=valor`. Usá **punto decimal** para `--scale` tanto en Windows como en Linux.

### Ejemplo: comparar políticas con 200 transacciones

```bash
java -cp target/classes app.Main --policy=RANDOM --target=200 --seed=2026
java -cp target/classes app.Main --policy=PRIORITY --target=200 --seed=2026
```

### Ejemplo: prueba rápida en Windows PowerShell

```powershell
mvn "-DskipTests" package
java -cp target/classes app.Main --policy=RANDOM --target=12 --scale=0.01 --seed=2026
```

Esta prueba rápida es de diagnóstico: sus tiempos no sirven para validar el requisito temporal de 20–40 segundos del TP.

### Resultado de una corrida

`Main` muestra en consola:

- admisiones `T0` y finalizaciones `T9`;
- cantidades de `IT1` (tarjeta), `IT2` (alto riesgo) e `IT3` (transferencia);
- total de T-invariantes y duración;
- resultado de P-invariantes y T-invariantes;
- estado final de los Workers y ubicación del log.

**Una corrida se considera exitosa** cuando las admisiones, finalizaciones y T-invariantes coinciden exactamente con `--target`, las invariantes son válidas y todos los Workers terminaron. Si no se cumplen estas condiciones, el runner informa el fallo.

> El log por defecto está en `results/logs/`, con política, configuración temporal, seed y target en el nombre. Si se repite exactamente la misma configuración, el logger reemplaza el archivo anterior; guardá una copia si necesitás conservarlo como evidencia.

## Alcance de la entrega

Esta rama contiene la ejecución individual completa mediante `app.Main`. Conserva las dos políticas, la semántica temporal, los logs, la validación de invariantes y los tests de la ejecución individual. Para repetir el análisis con tiempos 5 % mayores, utilizá `--scale=1.05`.

El código de automatización de campañas, las corridas de calibración y las evidencias experimentales se conservan en [`develop`](https://github.com/NachoDel/Procesamiento-transacciones-pago/tree/develop). No son dependencias de la ejecución individual.

## Estructura del código

```text
src/main/java/
├── app/           # Punto de entrada Main
├── config/        # Modelo de pagos, tiempos y conflictos
├── experiment/    # Configuración, runner, progreso y resultado de una corrida
├── logging/       # Log de disparos
├── monitor/       # Exclusión mutua y esperas
├── petri/         # Red de Petri genérica
├── policy/        # Políticas aleatoria y priorizada
├── timing/        # Semántica temporal
├── verification/  # Verificación de invariantes
└── worker/        # Workers y lifecycle
```

La política de ramas utiliza `develop` para integración y `main` para versiones estables. Las tareas se integran mediante Pull Requests.


## Documentación técnica

- [Modelo formal de la Red de Petri](docs/dev1/modelo-formal-rdp.md) y [validación en PIPE](docs/pipe-analysis.md).
- [Responsabilidades de los hilos](docs/hilos-rdp.md) y [decisiones de concurrencia](docs/ADR/).
- [Modelo temporal analítico](docs/performance/time-model.md) y [análisis experimental (develop)](https://github.com/NachoDel/Procesamiento-transacciones-pago/blob/develop/docs/analisis-T4.2.3.md).
- [Runner](docs/runner-experimental.md), [formato de log](docs/log-format.md) y [protocolo experimental (develop)](https://github.com/NachoDel/Procesamiento-transacciones-pago/blob/develop/docs/protocolo-experimentos.md).
- [Diagramas UML de clases y secuencia](docs/uml/README.md).
- [Validación de portabilidad en Windows y Linux](docs/portabilidad.md).

Las verificaciones técnicas y de portabilidad se documentan en el repositorio. El informe final es un entregable independiente.
