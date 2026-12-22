<p align="center">
  <img src="docs/logo.png" alt="Logo de HabitX" width="96" />
</p>

<h1 align="center">HabitX</h1>

<p align="center">
  Seguimiento de hábitos hecho con HTML, CSS y JavaScript puro, que funciona offline.<br/>
  <a href="https://habitxapp.netlify.app"><strong>Probar la app →</strong></a>
  ·
  <a href="https://www.pwastore.io/app/habitx">PWA Store</a>
  ·
  <a href="https://www.diegogarcia-dev.com.ar">Ver el video de presentación en mi portfolio</a>
</p>

<!-- VIDEO: para que el tráiler se reproduzca acá mismo, editá este archivo en GitHub y arrastrá trailer-habitx-es.mp4 en esta línea. -->

## Qué hace

- **Hábitos a medida:** cada hábito tiene nombre, descripción y emoji.
- **Registro en un toque:** marcás el día y ves el progreso al instante.
- **Calendario visual:** puntos de actividad por día y edición de días pasados.
- **Rachas y estadísticas:** racha actual, mejor racha, registros totales y aviso cuando pasan 7 días o más sin actividad.
- **Offline primero:** todo se guarda en el dispositivo y la app se instala como PWA.
- **Sincronización opcional:** con la cuenta de Google, los datos se respaldan en Supabase y se comparten entre dispositivos.

## Capturas

<p align="center">
  <img src="docs/screenshots/inicio.webp" alt="Pantalla de hábitos en escritorio" width="92%" />
</p>
<p align="center">
  <img src="docs/screenshots/estadisticas.webp" alt="Estadísticas y mapa de calor en escritorio" width="68%" />
  &nbsp;
  <img src="docs/screenshots/estadisticas-movil.webp" alt="Estadísticas en el celular" width="24%" />
</p>

## Stack

| Parte | Tecnología |
| --- | --- |
| Frontend | HTML5, CSS y JavaScript ES6+ sin frameworks ni build |
| Datos | localStorage en el dispositivo, sincronización con Supabase (Auth con Google, PostgreSQL) |
| Interfaz | Estilo glassmorphism con [WebGlassFX](https://github.com/dg203302/WebGlassFX), mi librería de efectos de vidrio |
| Servidor | Una Netlify Edge Function para eliminar la cuenta |
| Deploy | Netlify, publicada en PWA Store |

## Código fuente

Este repositorio es una vitrina del proyecto. El código fuente está en un repositorio privado; si querés verlo, escribime desde mi portfolio.

## Autor

Hecho por **Diego José García**, desarrollador full stack en San Juan, Argentina.
[diegogarcia-dev.com.ar](https://www.diegogarcia-dev.com.ar)

---

**English:** HabitX is a habit tracker built with plain HTML, CSS and JavaScript, with no frameworks and no build step. It works offline, installs as a PWA, tracks streaks on a visual calendar and can sync across devices through Supabase with a Google account. [Try it](https://habitxapp.netlify.app).
