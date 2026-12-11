# whitelist-mod1

Lista pública de acceso para un mod de Minecraft Java. El repositorio es público: cualquiera puede leer la lista, pero solo el propietario puede escribir directamente en `main` (otros usuarios podrían proponer cambios mediante pull requests).

## Formato

Edita [`whitelist.json`](whitelist.json):

- `premiumUuids`: UUID de cuentas premium autenticadas. Compara el UUID, no el nombre, para evitar que un cambio de nombre altere el permiso.
- `offlineNames`: nombres para jugadores en modo offline/no premium. Compara sin distinguir mayúsculas y minúsculas.

Usa UUID solo cuando la identidad venga autenticada por el servidor en modo online. Usa `offlineNames` solo en un contexto offline; un nombre por sí solo no demuestra la identidad de una cuenta premium.

La URL de lectura para el mod es `https://raw.githubusercontent.com/Draicer/whitelist-mod1/main/whitelist.json`.

## Seguridad

La whitelist y sus nombres/UUID serán públicos. Si el acceso debe ser realmente seguro, la comprobación tiene que ejecutarse en el servidor de confianza; un mod que valida únicamente en el cliente puede ser modificado o saltado. Si no se puede descargar o interpretar el JSON, el mod debería denegar el acceso en vez de permitirlo.
