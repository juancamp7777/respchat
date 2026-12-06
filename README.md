# respchat

Chat web efímero y sin cuentas, inspirado en [bitchat](https://github.com/permissionlesstech/bitchat).
Usa canales por ubicación (geohash) que viajan por relays públicos de Nostr (eventos kind 20000).

> El navegador no puede hacer malla Bluetooth, así que esta versión solo implementa el modo por zonas vía Nostr.

## Uso

```bash
npm run dev        # http://localhost:3000
```

O abre `index.html` directamente en el navegador.

## Comandos

| Comando | Qué hace |
|---|---|
| `/local [bloque\|barrio\|ciudad\|provincia\|region]` | Entra al canal de tu zona |
| `/j <geohash>` | Entra a un canal concreto |
| `/nick <nombre>` | Cambia tu apodo |
| `/who` | Quién habló en la última hora |
| `/block <nick>` / `/unblock <nick>` | Oculta o muestra a alguien |
| `/clear` | Limpia la pantalla |
| `/panic` | Borra todo y genera identidad nueva |

Añade `#geohash` al final de la URL para compartir un canal.
