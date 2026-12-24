# Ventana 3D: tu pantalla es una ventana

Un cuarto 3D detrás de tu pantalla que sigue tu cabeza, usando solo la cámara web. Sin visor y sin compilar: un solo archivo HTML.

![Un cuarto 3D en damero cuya perspectiva cambia al mover el punto de vista](docs/demo.gif)

*Grabado moviendo el ratón. Con la cámara encendida, lo mismo se hace con la cabeza.*

**[Probar la demo](https://jmkt.github.io/webcam-3d-window/)** · [Read in English](README.md)

## Pruébalo

Abre la demo y toca **Solo el cuarto**. Mueve la cabeza de lado a lado y luego acércate.

- **¿Sin cámara?** Arrastra el dedo o mueve el ratón.
- **Videollamada 3D:** toca **Videollamada 3D** y envía el enlace. La otra persona aparece dentro del cuarto, sin su fondo.

Para usarlo en tu equipo (la cámara necesita `localhost` o https):

```bash
git clone https://github.com/Jmkt/webcam-3d-window.git
cd webcam-3d-window
python -m http.server 8000
```

Luego abre <http://localhost:8000>.

## Cómo funciona

1. **Encuentra los ojos.** MediaPipe ubica las dos pupilas en cada cuadro. La distancia entre ellas dice qué tan lejos estás.
2. **Mueve el punto de vista.** Cada punto 3D se dibuja donde la línea que va de tu ojo a ese punto cruza la pantalla. Se llama proyección fuera de eje.
3. **Suaviza.** Mucho cuando estás quieto, para que no tiemble; poco cuando te mueves, para que no se retrase.

## Privacidad

- **El seguimiento corre en tu navegador.** Ese video no se sube a ningún lado.
- **En una llamada, tu cámara y tu micrófono llegan a la otra persona** por WebRTC. Viaja el video completo, con tu fondo real: se quita en el equipo de quien recibe.
- **Los servidores públicos de PeerJS** conectan los dos navegadores y pueden retransmitir la llamada cifrada si no hay conexión directa.

Los ajustes, las decisiones de diseño y los límites conocidos están en el [README en inglés](README.md).

Hecho por [Jorge Veras](https://github.com/Jmkt) en Santo Domingo. [Licencia MIT](LICENSE).
