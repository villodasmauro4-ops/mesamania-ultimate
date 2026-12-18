# MesaManía Online (prototipo)

## Iniciar
Necesitas Node.js 20 o superior.

```bash
npm install
npm start
```

**Importante:** no abras `public/index.html` haciendo doble clic. El botón Crear sala solo funciona con el servidor encendido. Abre http://localhost:3000 después de ejecutar `npm start`. Para jugar desde otras casas, despliega esta carpeta en un servicio compatible con Node.js y WebSockets (por ejemplo Render) y comparte la URL HTTPS. En Render configura build command `npm install` y start command `npm start`.

## Estado y límites
- Salas con códigos, hasta 4 jugadores; 2 para Hundir la flota.
- Sin cuentas, chat ni base de datos.
- Reglas simplificadas, no implementaciones completas de juegos comerciales: Parchís sin capturas/barreras; Oca con saltos entre ocas; juego de propiedades con compras automáticas; cartas de colores sin cartas especiales; flota con cinco barcos de una casilla.
- Los juegos se ejecutan en el servidor; las salas están en memoria y se pierden si el proceso se reinicia. Una desconexión reinicia la partida.
- Proyecto de demostración, no apto todavía para publicación a gran escala.

## Si Crear sala no funciona
1. Comprueba que `npm start` sigue ejecutándose y que no muestra errores.
2. Entra por `http://localhost:3000`, nunca por `file:///.../index.html`.
3. Para jugar con amigos fuera de tu red, publica el proyecto completo (no solo el HTML) en un hosting Node.js con WebSockets.
4. Si aparece "No hay conexión", comprueba el servidor y recarga la página.
