# Sistema de Nómina en Python

**Autor:** Dario Francisco Ibañez Velastegui
**Asignatura:** Programación I – Universidad Ecotec
**Carrera:** Ingeniería en Redes Inteligentes y Ciberseguridad

## Descripción

Programa de consola en Python que calcula los ingresos totales, descuentos totales y el sueldo neto a recibir del empleado. Para el calculo el usuario debe ingresar los datos personales y datos contables. El programa verifica que la cédula ecuatoriana sea valida, al igual que los datos ingresados sean del tipo correcto.

### Funcionalidades

- Ingreso de datos: nombre, cédula, cargo, sueldo base, bono, horas extra y anticipos.
- Validación de cédula ecuatoriana (longitud, código de provincia, tercer dígito y dígito verificador).
- Cálculo de horas extra con recargo del 50 %, total de ingresos, aporte personal al IESS (9,45 %), descuentos y sueldo neto.
- Validaciones con condicionales y `try/except`: el programa no se cierra si se ingresan datos incorrectos.
- Opción para calcular el rol de varios empleados sin reiniciar el programa.

## Ejecución

Python 3.14 debe estar instalado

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

## Capturas

<img width="618" height="221" alt="imagen" src="https://github.com/user-attachments/assets/514cdf76-5041-47e8-a4f5-53b41e1054cc" />
<img width="886" height="373" alt="imagen" src="https://github.com/user-attachments/assets/958f23b0-0115-4610-9be7-ea0421996b84" />

## Mejoras de los colaboradores
| Colaborador | Usuario de GitHub | Mejora realizada | Commit |
|---|---|---|---|
| Nombre del compañero 1 | [@usuario1](https://github.com/usuario1) | Descripción de la mejora | [Ver commit](enlace) |
| Nombre del compañero 2 | [@usuario2](https://github.com/usuario2) | Descripción de la mejora | [Ver commit](enlace) |
| Nombre del compañero 3 | [@usuario3](https://github.com/usuario3) | Descripción de la mejora | [Ver commit](enlace) 

| Versión | Cambios realizados | Commit |
|---|---|---|
| 1.0 | Versión inicial: ingreso de datos, validación de cédula, ciclos de validación y clase de cálculo | [196028f](https://github.com/darioibanez/nomina-python-ibanez/commit/196028f) |
| 1.1 | Funciones para validar texto y números decimales; las horas extra se suman a los ingresos | [13a7542](https://github.com/darioibanez/nomina-python-ibanez/commit/13a7542) |
| 1.2 | Reordena el ingreso de datos y agrega el encabezado ROL DE PAGOS al recibo | [2957f72](https://github.com/darioibanez/nomina-python-ibanez/commit/2957f72) |
| 1.3 | Corrige la validación de cédula (provincia 30, tercer dígito menor a 6), el IESS sobre el total de ingresos, el anticipo validado contra los ingresos y los límites de los rangos | [1ba46cc](https://github.com/darioibanez/nomina-python-ibanez/commit/1ba46cc) |
| 1.4 | Recibo con detalle de ingresos y descuentos, y comentarios en el código | [3d5d2d3](https://github.com/darioibanez/nomina-python-ibanez/commit/3d5d2d3) |
| 1.5 | Pausa al final para que la ventana del ejecutable no se cierre de inmediato | [d53fa6c](https://github.com/darioibanez/nomina-python-ibanez/commit/d53fa6c) |

- Primera versión del programa con el ingreso de datos y la validación de la cédula. ([196028f](https://github.com/darioibanez/nomina-python-ibanez/commit/196028f))
- Agregué funciones para validar el texto y los números. ([13a7542](https://github.com/darioibanez/nomina-python-ibanez/commit/13a7542))
- Cambié el orden en que se piden los datos y agregué el título del rol de pagos. ([2957f72](https://github.com/darioibanez/nomina-python-ibanez/commit/2957f72))
- Corregí la validación de la cédula, el cálculo del IESS y la validación del anticipo. ([1ba46cc](https://github.com/darioibanez/nomina-python-ibanez/commit/1ba46cc))
- Agregué el detalle de ingresos y descuentos en el recibo. ([3d5d2d3](https://github.com/darioibanez/nomina-python-ibanez/commit/3d5d2d3))
- Agregué una pausa al final para que no se cierre la ventana del ejecutable. ([d53fa6c](https://github.com/darioibanez/nomina-python-ibanez/commit/d53fa6c))
