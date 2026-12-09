# Worms Ultimate Mayhem — Android

[Русский](README.md) | [English](README.en.md) | **Español**

Un port para Android de Worms Ultimate Mayhem basado en el proyecto Worms4NX. Inicia el juego en tu teléfono, personaliza los controles y prepárate para las batallas de gusanos.

## Funciones

- Lanzador para iniciar el juego y acceder a los ajustes.
- Controles táctiles con editor de distribución; hay un modo de mando físico implementado.
- Ajustes de gráficos, sonido e idioma.
- Preparación e importación de datos de tu propia copia del juego.

El port está en desarrollo. Aún es necesario comprobar por completo la campaña, las partidas locales, las partidas guardadas y el funcionamiento en distintos dispositivos. Puede haber errores gráficos y caídas de rendimiento.

## Inicio rápido

1. Descarga el APK desde [Releases](https://github.com/igame67-ports/wormsultimate/releases), instálalo y confirma la instalación en Android.
2. Prepara la caché a partir de tu propia copia de Worms Ultimate Mayhem en Steam. Necesitas un ZIP preparado específicamente con los datos del port; una carpeta normal de Steam o un ZIP cualquiera no sirven. Cópialo al teléfono. La importación requiere alrededor de 1,5 GB de espacio libre.
3. Abre el lanzador, pulsa **Jugar**, después **Seleccionar ZIP del teléfono** y elige el archivo preparado. Espera a que termine la importación y vuelve al lanzador.
4. Pulsa **Jugar**. Puedes ajustar el idioma, el sonido, los gráficos y los controles en el lanzador.

Se necesita un teléfono Android con procesador ARM de 64 bits. Los recursos del juego se obtienen por separado y no están incluidos en este repositorio.

## Mando

El código permite recibir los botones y las palancas de un mando físico. Conecta un mando compatible con Android y, en el lanzador, abre **Ajustes → Controles**, selecciona **Mando** y pulsa **Guardar**.

La compatibilidad está implementada, pero todavía hay que comprobar en Android los distintos modelos y todos los botones dentro del juego. Si el mando no se detecta, prueba los controles táctiles.

## Hoja de ruta

- [x] Lanzador para Android e importación de datos del juego
- [x] Controles táctiles y ajustes de distribución
- [ ] Comprobar la campaña, las partidas locales y las partidas guardadas
- [ ] Mejorar la geometría de los mapas, los materiales, la iluminación y los efectos
- [ ] Optimizar el rendimiento en dispositivos Android
- [ ] Mejorar la estabilidad y la compatibilidad con dispositivos
- [ ] Explorar Vulkan después de estabilizar la versión OpenGL ES

El contenido y el orden de las próximas actualizaciones pueden cambiar.

## Preguntas frecuentes

**¿Necesito el juego original?** Sí. Necesitas los datos de tu propia copia de Worms Ultimate Mayhem en Steam. El APK no incluye la caché preparada del juego.

**¿Puedo elegir la carpeta de Steam o cualquier ZIP?** No. El lanzador necesita un ZIP preparado específicamente con los datos del port. Espera a que termine la importación después de elegir el archivo.

**¿Es compatible con mandos?** El código admite botones y palancas. Selecciona Mando en los ajustes de control; todavía hay que probar la compatibilidad de cada modelo en Android.

**¿Puedo jugar en línea?** Aún no se anuncia un modo de red estable; las pruebas de modos y compatibilidad continúan.

**¿El juego no arranca o se ve mal?** Comprueba que la importación haya terminado, que haya espacio suficiente y que el APK esté actualizado. Si el problema continúa, comparte la versión, el modelo del dispositivo, la versión de Android y los pasos para reproducirlo en [Telegram](https://t.me/shredder_port). No publiques datos del juego ni partidas guardadas.

## Noticias y contacto

Telegram: [Shredder Port](https://t.me/shredder_port)
