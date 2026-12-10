# Sistema de Nómina en Python

**Autor:** [Tu nombre completo]
**Asignatura:** Programación I – Universidad Ecotec
**Carrera:** Ingeniería en Redes Inteligentes y Ciberseguridad

## Descripción

Programa de consola en Python que calcula el rol de pagos mensual de un empleado.
Solicita los datos del trabajador, valida que la cédula ecuatoriana sea correcta
mediante el dígito verificador, calcula ingresos y descuentos, y muestra un recibo
con el sueldo neto a pagar y su clasificación por rango.

### Funcionalidades

- Ingreso de datos: nombre, cédula, cargo, sueldo base, bono, horas extra y anticipos.
- Validación de cédula ecuatoriana (longitud, código de provincia, tercer dígito y dígito verificador).
- Cálculo de horas extra con recargo del 50 %, total de ingresos, aporte personal al IESS (9,45 %), descuentos y sueldo neto.
- Validaciones con condicionales y `try/except`: el programa no se cierra si se ingresan datos incorrectos.
- Clasificación del sueldo neto: rango bajo (< $500), medio ($500 – $1000) y alto (> $1000).
- Opción para calcular el rol de varios empleados sin reiniciar el programa.

## Ejecución

Requiere Python 3 instalado.

**macOS / Linux:**
```bash
python3 nomina.py
```

**Windows:**
```bash
py nomina.py
```

### Ejecutable

El programa también puede generarse como ejecutable con PyInstaller:

```bash
py -m pip install pyinstaller
py -m PyInstaller --onefile nomina.py
```

El archivo se genera en la carpeta `dist`.

## Captura del recibo

![Recibo generado](capturas/recibo.png)

## Mejoras de los colaboradores
| Colaborador | Usuario de GitHub | Mejora realizada | Commit |
|---|---|---|---|
| Nombre del compañero 1 | [@usuario1](https://github.com/usuario1) | Descripción de la mejora | [Ver commit](enlace) |
| Nombre del compañero 2 | [@usuario2](https://github.com/usuario2) | Descripción de la mejora | [Ver commit](enlace) |
| Nombre del compañero 3 | [@usuario3](https://github.com/usuario3) | Descripción de la mejora | [Ver commit](enlace) 

