<div align="center">

<img src="icono.svg" width="84" alt="">

# Citas para peluquería

**Agenda en línea para peluquerías y barberías. El cliente aparta desde el celular; el negocio ve quién sigue.**

![Rust](https://img.shields.io/badge/Rust-WebAssembly-B7410E?logo=rust&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers%20%2B%20D1-F38020?logo=cloudflare&logoColor=white)
![Web](https://img.shields.io/badge/Web-HTML%2C%20CSS%2C%20JS-0F6B4B)
![Derechos](https://img.shields.io/badge/derechos-reservados-586660)

</div>

![Agenda del negocio en laptop](capturas/laptop.png)

## El problema

Quien corta el pelo no puede contestar mensajes con las manos ocupadas, y cada mensaje sin respuesta puede ser un cliente que se va a otro lado. Este sistema aparta las citas solo, avisa de cada cambio y recuerda a quién ya le toca corte.

## Cómo se ve

| Así agenda el cliente | La agenda del día | Mensajes listos | Ficha del cliente |
| --- | --- | --- | --- |
| ![Página para agendar](capturas/agendar.png) | ![Agenda del día](capturas/agenda.png) | ![Mensajes por enviar](capturas/mensajes.png) | ![Ficha de un cliente](capturas/ficha.png) |

Todos los nombres, teléfonos, precios y citas de las capturas son inventados.

## Qué hace

**Para el cliente**, sin descargar nada ni crear cuenta:

- Escoge servicio, día y hora entre las que de verdad están libres.
- Cambia o cancela su cita desde un enlace.
- Decide si quiere que le avisen cuando ya le toque corte.

**Para el negocio**, desde el celular o la laptop:

- Ve quién sigue y marca quién vino, quién no llegó y quién vino antes de su cita.
- Apunta a quien llama, bloquea horas y cierra por vacaciones.
- Consulta el historial de cada cliente, sus faltas y cómo le gusta el corte.
- Manda recordatorios por WhatsApp con el mensaje ya escrito.
- Cambia servicios, precios, horario y pausas por su cuenta.
- Recibe un aviso por Telegram de cada cita nueva, cambiada o cancelada.

## Cómo está hecho

| Capa | Tecnología |
| --- | --- |
| Servidor | Rust compilado a WebAssembly, en Cloudflare Workers |
| Base de datos | Cloudflare D1 (SQLite) |
| Páginas | HTML, CSS y JavaScript, sin librerías |
| Avisos | Bot de Telegram y enlaces de WhatsApp |
| Documentos | Guía de uso en LaTeX |
| Pruebas | 44 automáticas: 11 de reglas y 33 contra el servidor completo |

### Decisiones que me importaron

- **Dos personas nunca ganan la misma hora.** La comprobación y el apartado van en una sola sentencia SQL. Hay una prueba con diez solicitudes al mismo tiempo: gana una.
- **Una pantalla vieja no pisa nada.** Cada cambio manda lo que se estaba viendo; si alguien ya lo movió, el servidor avisa en vez de sobrescribir.
- **El teléfono solo no revela datos.** Para ver una cita hace falta su enlace personal.
- **Contra abusos:** límite de intentos por conexión y tope diario de citas de desconocidos.
- **Sesión firmada**, y al cambiar la contraseña se cierran las demás.
- **Para cualquiera:** revisada desde 320 px de ancho, con teclado y con letra al doble de tamaño.

## Código y contacto

Este repositorio es la presentación. El código, las pruebas y la documentación están en un repositorio privado.

Si quieres platicar sobre el proyecto o sobre algo parecido, escríbeme a [franciscoxaviersal@gmail.com](mailto:franciscoxaviersal@gmail.com) y lo vemos.

## Autor

**Francisco Xavier Viveros Salmones**, [@PakoFX](https://github.com/PakoFX). Firmo mis proyectos como **Kodako**.

© 2026 Francisco Xavier Viveros Salmones (Kodako). Todos los derechos reservados. Detalle en [`LICENSE`](LICENSE).
