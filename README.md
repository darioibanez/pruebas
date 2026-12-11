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

