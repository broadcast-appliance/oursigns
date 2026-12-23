# Broadcast Appliance Señalética

La ventana de quien maneja las pantallas y los carteles de un lugar.

![Al abrir: elegís una plantilla o seguís con lo guardado.](capturas/inicio.png)

*Al abrir: elegís una plantilla o seguís con lo guardado.*

![Trabajando: lo que se ve y lo propio del oficio, en una pantalla.](capturas/trabajo.png)

*Trabajando: lo que se ve y lo propio del oficio, en una pantalla.*

![Los temas: se cambian con un toque.](capturas/temas.png)

*Los temas: se cambian con un toque.*

Es una versión de [Broadcast Appliance](https://github.com/blairq/broadcast-appliance): el mismo motor,
con una ventana hecha para ese trabajo y solo lo que hace falta. Trae las plantillas de:

- Pantallas en sala y señalética
- Menú y precios
- Sala de espera

Temas para elegir con un toque: Aeropuerto, Clínica, Café y Pantalla.

Trae un asistente al que se le pide en palabras. La primera vez se elige con qué anda: Claude o
Antigravity con la cuenta de cada persona o, en «Avanzado», OpenCode o una clave de API.

## Este repositorio

No tiene el código del programa: dice cómo se arma esta versión. Lo genera `tools/derivados.py` del
repositorio base a partir de `versiones/senaletica/`, así que **los cambios se hacen allá**: lo que se
edite acá se pisa.

| Archivo | Qué es |
|---|---|
| `version.json` | el nombre, la ventana, qué módulos no trae y qué plantillas ofrece |
| `BASE` | con qué versión de la base se compila; se actualiza sola cuando sale una nueva y pasa las pruebas |
| `.github/workflows/compilar.yml` | compila y prueba para Windows y Linux; publicar es a mano |

Software libre, GPL-3.0, como la base.
