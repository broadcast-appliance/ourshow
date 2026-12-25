[English](README.md) · **Español**

<h1 align="center">OurShow</h1>

<p align="center">
  <strong>Elegí, probá y salí en vivo.</strong><br>
  Tu juego, tu cámara, tus invitados y tu chat en una sola ventana, para streams y podcasts.
</p>

<p align="center">
  <img alt="Estado: beta" src="https://img.shields.io/badge/estado-beta-orange">
  <img alt="Windows y macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="Licencia: GPL-3.0" src="https://img.shields.io/badge/licencia-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="La pantalla de inicio: plantillas, lo guardado y el asistente" src="docs/screenshots/es/start.jpg" width="860">
</p>

Un buen vivo no tendría que empezar con una hora de configuración. En OurShow elegís qué programa vas a hacer,
conectás la cámara y tu canal, y las escenas ya están.

## Qué podés hacer

- **Cambiar de escena con un clic.** El juego, la charla, la pausa, el cierre. Cada una es una miniatura, así sabés
  qué está por salir.
- **Repetir la jugada.** Un botón trae de vuelta el momento y después vuelve solo a la escena.
- **Taparlo todo de un toque.** «Privacidad» corta la imagen y el sonido a la vez. «Pausa» pone la escena de pausa y
  cierra el micrófono.
- **Manejar todo sin soltar el juego.** Marcar, cerrar el micrófono, hacer una pausa, repetir, taparse y cambiar de
  escena tienen su tecla, y anda con el juego adelante. O usás el teléfono como botonera.
- **Salir con retardo.** 5, 15 o 30 segundos: nadie usa el vivo para ganarte la partida y, si te tapás a tiempo, lo que
  todavía no salió se borra.
- **Dejar que decida el chat.** Votaciones y sorteos sumando YouTube y Twitch. El resultado se ve en la escena y en tu
  página, y el nombre que sale lo leés vos antes que nadie.
- **Leer los chats juntos.** Los mensajes de YouTube y Twitch en una sola lista, al lado de la imagen. Contestás a los
  dos a la vez y destacás uno en pantalla.
- **Sumar invitados con un enlace.** Entran desde el navegador con cámara y micrófono. No instalan nada.
- **Salir por YouTube y Twitch a la vez.** Con un solo título. Si se cae una plataforma, te avisa cuál es y la otra sigue.
  La grabación queda en tu computadora.
- **Terminar con los recortes hechos.** Marcás lo bueno mientras pasa y al final tenés un video vertical de cada
  momento, con la cámara arriba y el juego abajo.
- **Tener los capítulos escritos.** Salen de los temas que fuiste tocando.
- **Darle una página a tu canal.** La cuenta regresiva, el vivo, lo mejor de la noche y cuándo es el próximo.
- **Pedir lo que necesitás con tus palabras.** «Armá el próximo capítulo igual que el último», «Escribí el
  título». El asistente incluido lo hace.

<p align="center">
  <img alt="Trabajando: lo que ve el público, las escenas abajo y lo propio del oficio a los costados" src="docs/screenshots/es/work.jpg" width="860">
</p>

<p align="center">
  <img alt="La página que abre el público en su teléfono o su computadora" src="docs/screenshots/es/page.jpg" width="600">
</p>

## Arrancá con un programa armado, no con una pantalla vacía

| Plantilla | Para cuándo |
|---|---|
| **Juego** | Partida, cámara y chat |
| **Podcast con invitado** | Charla con buen audio, y video para redes |
| **Charla con el chat** | Vos y los mensajes |

Tus programas aparecen en el inicio, listos para el próximo capítulo. Cinco pasos te llevan desde la cámara hasta
la grabación: preparar, canal, invitados, en vivo y terminar.

Cuatro temas cambian todo el aspecto con un clic: Estudio, Arcade, Claro y Lava.

<p align="center">
  <img alt="La misma pantalla de inicio con otro tema" src="docs/screenshots/es/themes.jpg" width="860">
</p>

## Probalo

> [!NOTE]
> Todavía no hay un instalador para bajar. El primero va a aparecer en **Releases**, en este repositorio.
> Mientras tanto se puede compilar.

Necesitás Windows 10 (1809) o posterior de 64 bits, o una Mac con Apple Silicon y macOS 13.3 o posterior.
Con los dos repositorios uno al lado del otro:

```bash
git clone https://github.com/broadcast-appliance/ourshow.git
git clone https://github.com/blairq/broadcast-appliance.git
cd broadcast-appliance
git checkout "$(cat ../ourshow/BASE)"
make deps
make app VERSION_ARCHIVO=../ourshow/version.json BUILD_DIR=build/ourshow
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

OurShow es una versión de [Broadcast Appliance](https://github.com/blairq/broadcast-appliance), un estudio
libre de producción en vivo. Usa el mismo motor y muestra solo lo que hace falta para este trabajo. Este
repositorio guarda los ajustes de la versión; el código del programa, y el lugar para avisar de problemas o
colaborar, es el repositorio principal. Los archivos de acá se generan desde ahí, así que los cambios van allá.

## Licencia

Software libre, [GPL-3.0](LICENSE).
