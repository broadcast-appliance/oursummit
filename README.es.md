[English](README.md) · **Español**

<h1 align="center">OurSummit</h1>

<p align="center">
  <strong>Tus oradores, sus láminas y las preguntas del público, en orden.</strong><br>
  Llevá un congreso, una charla, un panel o un webinar desde una sola ventana, con oradores en el escenario o en cualquier lado.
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

- **Que un atraso no arrastre el día.** Pegás el programa desde tu planilla y empezás y terminás cada charla con un
  botón. Si algo se atrasa, lo que sigue se corre solo, las pausas absorben lo que pueden y la página muestra la hora
  de verdad.
- **Darle un reloj al orador.** Una página para la tableta o el televisor frente al escenario: cuánto le queda, cuándo
  empiezan las preguntas y si se pasó.
- **Sumar oradores de cualquier lado.** Abren un enlace en el navegador y entran con cámara y micrófono. Probás a cada
  uno antes, y la lista te dice a quién le falta algo.
- **Subtítulos para quien mira.** Lo que se dice sale escrito en el vivo, como se habla o traducido en tu computadora. Cambia
  de idioma solo según la charla. Es automático: puede errar nombres.
- **Usar los micrófonos Bosch de la mesa.** Si tu sala los tiene, al abrirse uno aparece el nombre y la cámara de quien
  habla, y siempre podés pasar a mano. Por ahora está probado con un equipo simulado.
- **Pasar láminas y escenas con un clic.** El orador, la presentación, el invitado a distancia o las preguntas.
  Cada escena es una miniatura, así sabés qué vas a mostrar.
- **Darle al evento su página.** El programa por sala, qué pasa ahora, la inscripción con cupo, las preguntas y,
  después, el video y el material de cada charla. Cada persona marca las que le interesan.
- **Recibir preguntas del público.** La gente las manda y las vota. El moderador elige cuál se responde.
- **Grabarlo y transmitirlo en vivo.** Con placa de espera y pausas sin cortar. Al terminar, separás el video de cada
  charla de la grabación del día.
- **Rendirles cuentas a los auspiciantes.** Marcás cuándo entra y sale cada logo, y te queda cuántas veces y cuánto
  tiempo se vio, con capturas sacadas de la grabación.
- **Pedir lo que necesitás con tus palabras.** «Cargá este programa», «Prepará un panel con tres invitados y 15 minutos
  de preguntas». El asistente incluido lo hace.

<p align="center">
  <img alt="Trabajando: lo que ve el público, las escenas abajo y lo propio del oficio a los costados" src="docs/screenshots/es/work.jpg" width="860">
</p>

<p align="center">
  <img alt="La página que abre el público en su teléfono o su computadora" src="docs/screenshots/es/page.jpg" width="600">
</p>

## Arrancá con un evento armado, no con una pantalla vacía

| Plantilla | Para cuándo |
|---|---|
| **Charla con público** | Oradores, láminas y preguntas |
| **Panel** | Moderador, invitados y turnos |
| **Webinar** | Online, con inscriptos |
| **Lanzamiento** | Video, anuncio y prensa |

Seis pasos te llevan desde las presentaciones hasta la grabación: preparar, difundir, oradores, recibir, preguntas
y terminar.

- **Pegás la planilla y tenés el programa.** Por día y por sala. Si algo se atrasa, las horas se corrigen solas en la
  página, en el reloj del orador y en la pantalla.
- **La puerta, desde un teléfono.** Se busca a cada uno por su nombre y se ve cuántos lugares quedan.
- **Credenciales y certificados en PDF.** Para la lista, para los oradores y para quien miró a distancia.
- **Un video por charla.** Separado de la grabación del día, y los capítulos listos para YouTube.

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
