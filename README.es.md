[English](README.md) · **Español**

<h1 align="center">OurSummit</h1>

<p align="center">
  <strong>Tus oradores, sus láminas y las preguntas del público, en orden.</strong><br>
  Llevá una charla, un panel o un webinar desde una sola ventana, con oradores en el escenario o en cualquier lado.
</p>

<p align="center">
  <img alt="Estado: beta" src="https://img.shields.io/badge/estado-beta-orange">
  <img alt="Windows y macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="Licencia: GPL-3.0" src="https://img.shields.io/badge/licencia-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="La pantalla de inicio: plantillas, lo guardado y el asistente" src="docs/screenshots/es/start.jpg" width="860">
</p>

Cuando un evento tiene oradores a distancia, láminas y un público que pregunta, alguien termina haciendo malabares
con cinco ventanas. OurSummit las junta en una, y el guion te dice qué sigue.

## Qué podés hacer

- **Sumar oradores de cualquier lado.** Abren un enlace en el navegador y entran con cámara y micrófono. Probás
  cómo se ven y se escuchan antes de que salgan.
- **Pasar láminas y escenas con un clic.** El orador, la presentación, el invitado a distancia o las preguntas.
  Cada escena es una miniatura, así sabés qué vas a mostrar.
- **Recibir preguntas del público.** La gente las manda y las vota. Vos elegís cuál va a la pantalla.
- **Darle al evento su página.** El programa, el enlace y, después, el material.
- **Grabarlo y transmitirlo en vivo.** La grabación queda en tu computadora, y podés salir por YouTube.
- **Pedir lo que necesitás con tus palabras.** «Prepará un panel con tres invitados y 15 minutos de preguntas»,
  «Avisale al orador que le quedan 5 minutos». El asistente incluido lo hace.

<p align="center">
  <img alt="Trabajando: lo que ve el público, las escenas abajo y lo propio del oficio a los costados" src="docs/screenshots/es/work.jpg" width="860">
</p>

## Arrancá con un evento armado, no con una pantalla vacía

| Plantilla | Para cuándo |
|---|---|
| **Charla con público** | Oradores, láminas y preguntas |
| **Panel** | Moderador, invitados y turnos |
| **Webinar** | Online, con inscriptos |
| **Lanzamiento** | Video, anuncio y prensa |

Seis pasos te llevan desde las presentaciones hasta la grabación: preparar, difundir, oradores, en vivo, preguntas
y terminar.

Cuatro temas cambian todo el aspecto con un clic: Escenario, Auditorio, Neón y Papel.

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
git clone https://github.com/broadcast-appliance/oursummit.git
git clone https://github.com/blairq/broadcast-appliance.git
cd broadcast-appliance
git checkout "$(cat ../oursummit/BASE)"
make deps
make app VERSION_ARCHIVO=../oursummit/version.json BUILD_DIR=build/oursummit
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

OurSummit es una versión de [Broadcast Appliance](https://github.com/blairq/broadcast-appliance), un estudio
libre de producción en vivo. Usa el mismo motor y muestra solo lo que hace falta para este trabajo. Este
repositorio guarda los ajustes de la versión; el código del programa, y el lugar para avisar de problemas o
colaborar, es el repositorio principal. Los archivos de acá se generan desde ahí, así que los cambios van allá.

## Licencia

Software libre, [GPL-3.0](LICENSE).
