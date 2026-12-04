# MOON · modo dev

## Cómo encaja

```
<head>
  dev-loader (inline) ──► sin "moon-dev" en localStorage → sale (modo normal, no carga nada)
        │ con "moon-dev":
        ├─ reloj falso (Date)            ← viajar a otra fecha / simular las 09:00
        ├─ fetch / sendBeacon / WebSocket ← ÚNICO punto de salida: escrituras a /api/* BLOQUEADAS
        │      · /api/niveles, /api/curva (GET) → pasan, con cabecera X-Moon-Dev
        │      · /api/skins, /api/archivo, /api/reintento, curva falsa → simulados por dev.js
        └─ al acabar de cargar: <script src="dev.js">
<body>  …juego (sin tocar)…
dev.js ──► usa las globales del juego: state, PREGUNTAS, finish(), ending(), tween(), eligeSkin()…
Worker ──► /api/dev (clave → token HMAC) + filtroDev() (nada dev se guarda) + validaPartida() (anti-cheat)
```

Lo que bloquea el cargador cubre `registraPartida` (/api/partida), `subeHistorial` y `pideDefinitivas` (/api/historial), grupos, salas (también el WebSocket), rechazos (beacon), cuenta, avisos y skins reales.

## Instalación

1. **HTML**: pega el contenido de `dev-loader.html` en `<head>`, justo después del `<script>` de la redirección de www (línea 84) y antes de todo lo demás. No hay que cambiar nada más del juego.
2. **dev.js**: súbelo junto a `index.html` (en la misma carpeta que `dias/`).
3. **Worker**: copia `dev-api.js` y en `worker.js`:
   ```js
   import { rutaDev, filtroDev, validaPartida } from "./dev-api.js";
   // al principio del fetch, antes del resto de rutas /api:
   if (url.pathname === "/api/dev") return rutaDev(request, env);
   const corte = await filtroDev(request, env, {
     validar: b => validaPartida(b, { preguntas: /* las del día con sus niveles del servidor */, juzgar: /* (qi, texto) => juez */ })
   });
   if (corte) return corte;
   ```
   y `wrangler secret put DEV_KEY` (24 caracteres o más).
4. Recomendado: una regla de Rate Limiting de Cloudflare sobre `/api/dev`.

## Uso

- Activar: `https://oneinamoon.com/?dev=TU_CLAVE` o Ctrl+Shift+M y escribir la clave. En localhost: `?dev=local`.
- Panel: botón **DEV** (abajo a la izquierda) o Ctrl+Shift+M. Esc lo cierra. Se arrastra por la cabecera.
- Salir: botón «Salir del modo dev» o `?dev=off`. Vuelve tu progreso real exactamente como estaba.

## Checklist de pruebas

- [ ] Sin activar: no sale DEV y `dev.js` no aparece en Red (DevTools → Network).
- [ ] `?dev=claveMala` → «Clave incorrecta». `?dev=CLAVE` → recarga sin `?dev` y sale DEV.
- [ ] Respuestas: la lista va con la pregunta en juego; «Lanzar la más rara», forzar nivel, Saltar, +25 s, Autojugar.
- [ ] Cohete: poner altura, Ir a la Luna (zoom + alunizaje), Repetir subida, Repetir final.
- [ ] Tiempo: jugar una del archivo (también bloqueadas), viajar a su fecha, rejugar hoy, 08:59:45 → cambio de misión, reloj real.
- [ ] Skins: desbloquear todas, quitar, poner una, dar cápsula y abrirla en el Vestidor.
- [ ] Datos falsos: curva falsa con N jugadores → «Repintar resultados»: curva y porcentajes.
- [ ] Estado: exportar, importar, borrar, resetear.
- [ ] Depuración: FPS, velocidad ×3/×10, el registro muestra en rojo cada llamada BLOQUEADA.
- [ ] Atacante (en la web, con el Worker): cada ataque devuelve `guardada:false` y su veredicto.
- [ ] En el panel de Cloudflare / la base: ninguna fila nueva de tu id durante la sesión dev.
- [ ] Salir: localStorage idéntico al de antes (compáralo con el JSON exportado antes de activar) y sin claves `moon-dev*`.

## Lo que el anti-cheat todavía no cubre (siguiente paso)

- **Las respuestas viajan al navegador**: `dias/<dia>.json` trae todas las respuestas con sus pesos, así que cualquiera puede ver las raras. Arreglo: que el navegador mande solo lo escrito y el servidor juzgue y puntúe.
- **Tiempos**: el servidor no sabe cuánto tardó cada respuesta. Arreglo: token de inicio por pregunta firmado por el servidor.
- **Grupos**: `/api/grupo` recibe `niveles` del navegador; debería sacarlos de la partida ya validada en el servidor.
