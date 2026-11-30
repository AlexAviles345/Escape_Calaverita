# Escape Calaverita

**Escape Calaverita** es un juego 2D de vuelo y precisión inspirado en la mecánica de *Flappy Bird* y ambientado en el Día de Muertos. El jugador guía una calaverita entre lápidas, altares y columnas mientras intenta superar su récord.

![La calaverita Mariachi vuela entre las columnas de una catedral de las ánimas](.docs/00-overview/capturas/vuelo-catedral.png)

## Calaveritas y escenarios

El selector permite elegir entre distintas calaveritas antes de jugar. Cada partida combina la apariencia elegida con uno de los escenarios disponibles, desde ruinas aztecas iluminadas por una luna verde hasta cementerios cubiertos de nieve.

| Selector de calaveritas | Ruinas del templo azteca |
| --- | --- |
| ![La calaverita Nocturna dentro del selector de apariencias](.docs/00-overview/capturas/selector-calaveritas.png) | ![La calaverita Azteca atraviesa las columnas de un templo en ruinas](.docs/00-overview/capturas/ruinas-templo-azteca.png) |

Las estructuras cambian de estilo sin alterar la mecánica central. Los huecos exigen controlar la altura de la calaverita con impulsos breves y se vuelven más difíciles conforme aumenta la velocidad.

| Cementerio congelado | Arena de lucha libre |
| --- | --- |
| ![La calaverita de Hielo vuela sobre un cementerio nevado](.docs/00-overview/capturas/cementerio-congelado.png) | ![La calaverita Luchadora cruza una arena abandonada](.docs/00-overview/capturas/arena-lucha-libre.png) |

## Requisitos

- Unity `6000.6.0f1`.
- Git.
- Git LFS.

## Abrir el proyecto

```bash
git clone <URL_DEL_REPOSITORIO>
cd "escape-calaverita"
git lfs pull
```

Después, abre la carpeta desde Unity Hub. La primera escena del build es
`Assets/_Project/Scenes/Production/Menu.unity`.

## Organización del proyecto

Los recursos propios del juego están dentro de `Assets/_Project`, separados por
arte, audio, datos, fuentes, prefabs, escenas y scripts. Los recursos administrados
por Unity, como `Settings` y `TextMesh Pro`, permanecen fuera de esa carpeta.

Consulta [Organización de Assets](.docs/ORGANIZACION_ASSETS.md) para conocer la
estructura completa, las convenciones y el procedimiento seguro para mover assets.

## Controles

- Espacio, flecha arriba, `W`, clic izquierdo o toque: volar.
- Escape, `P` o Start del mando: pausar o reanudar.
- Reanudar y Menú también están disponibles en el panel de pausa.
- Reintentar: vuelve a la pantalla de preparación; la partida comienza con la siguiente acción de vuelo.
- Menú: regresa a la escena principal.

## Archivos versionados

Se deben compartir `Assets/`, `Packages/` y `ProjectSettings/`, incluyendo los
archivos `.meta`. Las carpetas generadas por Unity, como `Library/`, `Temp/`,
`Logs/` y `UserSettings/`, están excluidas mediante `.gitignore`.

Los recursos binarios —imágenes, audio, fuentes, modelos y video— se almacenan
con Git LFS. No elimines ni renombres un archivo `.meta` de forma separada a su
asset correspondiente.

## Flujo recomendado

1. Mantener `main` estable.
2. Crear ramas breves como `feature/nombre-del-cambio` o `fix/nombre-del-error`.
3. Hacer commits pequeños con mensajes descriptivos.
4. Integrar los cambios mediante pull requests cuando participe más de una persona.
