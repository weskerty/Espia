# Espia

Juego gratis de palabras para jugar online con amigos y chat de voz: todos conocen la palabra secreta menos el espia. Den pistas, voten y descubranlo.

Jugar: https://git.cheagana.com/Espia/

- Salas, voz, perfil, amigos e invitaciones: [P2P](https://github.com/weskerty/P2P), se carga de `../P2P/1/p2p.js` del mismo dominio.
- Mandos, carga y anuncios: `web/js/lib/Juego.js` de [cheagana.com](https://github.com/CheAgana/MyNiEcomerce).
- Sin compilar: cada cambio en `main` publica la web.

Probar: clonar P2P al lado de este repo, `python3 -m http.server` en la carpeta que los contiene y abrir `/Espia/`.

## Licencia

Codigo: [FSS](LICENSE.md).
