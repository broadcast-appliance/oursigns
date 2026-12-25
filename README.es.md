[English](README.md) · **Español**

<h1 align="center">OurSigns</h1>

<p align="center">
  <strong>Cambiá un precio en todos los televisores a la vez.</strong><br>
  Precios, avisos, turnos y códigos QR en las pantallas de tu local o consultorio, desde la computadora o el teléfono.
</p>

<p align="center">
  <img alt="Estado: beta" src="https://img.shields.io/badge/estado-beta-orange">
  <img alt="Windows y macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="Licencia: GPL-3.0" src="https://img.shields.io/badge/licencia-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="La pantalla de inicio: plantillas, lo guardado y el asistente" src="docs/screenshots/es/start.jpg" width="860">
</p>

Subió el precio y el cartel sigue mostrando el de ayer. Con OurSigns lo cambiás una vez, también desde el teléfono
mientras atendés, y las pantallas lo siguen en segundos.

## Qué podés hacer

- **Cargar tus precios una sola vez.** Pegás la lista como la tengas. Después cambiás uno, o subís todos un
  porcentaje y ves cómo quedan antes de confirmar.
- **Cambiar los precios de todos tus locales de una vez.** Los tenés en una planilla compartida y cada local los toma
  solo.
- **Dejar que los horarios vayan solos.** El desayuno se va a las 12 y entra el almuerzo. Un precio nuevo puede
  empezar mañana a las 8.
- **Marcar lo que se terminó.** Figura agotado hoy y mañana vuelve solo.
- **Avisar algo en todas las pantallas.** «Hoy cerramos a las 14». Se saca solo cuando vos digas.
- **Llamar turnos con sonido.** Un número y a dónde ir, bien grande, y también en voz alta. Nunca un nombre.
- **Mostrar algo distinto en cada pantalla.** Las listas y tus fotos en el mostrador, los turnos en la espera, un video o un
  vivo de YouTube en el salón.
- **Enterarte si una tele no contesta.** Aparece en rojo en la computadora y en el teléfono, y si querés te llega un
  mensaje. Con varios locales, los ves todos desde uno.
- **Usar los televisores que ya tenés.** Con su navegador, con un Chromecast o enchufados a la computadora.
- **Pedir lo que necesitás con tus palabras.** «Subí todos los precios un 5 por ciento», «Avisá que cerramos a las
  14». El asistente incluido lo hace.

<p align="center">
  <img alt="Trabajando: lo que ve el público, las escenas abajo y lo propio del oficio a los costados" src="docs/screenshots/es/work.jpg" width="860">
</p>

<p align="center">
  <img alt="La página que abre el público en su teléfono o su computadora" src="docs/screenshots/es/page.jpg" width="600">
</p>

## Arrancá con un cartel armado, no con una pantalla vacía

| Plantilla | Para cuándo |
|---|---|
| **Pantallas del lugar** | Carteles, avisos y QR en los televisores |
| **Menú y precios** | Se cambia un precio y listo |
| **Sala de espera** | Turnos, avisos y videos |

Cinco pasos te llevan desde los precios hasta las pantallas: preparar, pantallas, códigos QR, carteles y
funcionando.

Cuatro temas cambian todo el aspecto con un clic: Aeropuerto, Clínica, Café y Pantalla.

<p align="center">
  <img alt="La misma pantalla de inicio con otro tema" src="docs/screenshots/es/themes.jpg" width="860">
</p>

Si la computadora se apaga, cada pantalla prendida sigue con lo último que recibió y cumple sus horarios. Para cambiar
algo, o para que una tele vuelva después de apagarse, la computadora tiene que estar prendida y en la misma red.
Los videos de YouTube y el Chromecast necesitan internet.

## Probalo

> [!NOTE]
> Todavía no hay un instalador para bajar. El primero va a aparecer en **Releases**, en este repositorio.
> Mientras tanto se puede compilar.

Necesitás Windows 10 (1809) o posterior de 64 bits, o una Mac con Apple Silicon y macOS 13.3 o posterior.
Con los dos repositorios uno al lado del otro:

```bash
git clone https://github.com/broadcast-appliance/oursigns.git
git clone https://github.com/blairq/broadcast-appliance.git
cd broadcast-appliance
git checkout "$(cat ../oursigns/BASE)"
make deps
make app VERSION_ARCHIVO=../oursigns/version.json BUILD_DIR=build/oursigns
```

Estos comandos son para Mac. La
[guía para compilar](https://github.com/blairq/broadcast-appliance/blob/master/docs/es/compilar.md) dice qué
herramientas hacen falta antes y los pasos para Windows.

## Conviene saber

- **La ventana está en español y en inglés.** Al asistente le podés escribir en tu idioma.
- **El asistente usa una cuenta tuya:** Claude o Google Antigravity o, en «Avanzado», OpenCode o una clave de
  API. Todo lo demás anda sin él.
- **Es una beta.** Ensayá con tus equipos y tu conexión antes de algo importante.

## Cómo está hecho

OurSigns es una versión de [Broadcast Appliance](https://github.com/blairq/broadcast-appliance), un estudio
libre de producción en vivo. Usa el mismo motor y muestra solo lo que hace falta para este trabajo. Este
repositorio guarda los ajustes de la versión; el código del programa, y el lugar para avisar de problemas o
colaborar, es el repositorio principal. Los archivos de acá se generan desde ahí, así que los cambios van allá.

## Licencia

Software libre, [GPL-3.0](LICENSE).
