# Wrapped de Instagram

Una skill gratis para Claude Code que lee tus reels del año y te monta tu propio Wrapped, con tus colores. No te pregunta nada: saca de tu cuenta tu reel del año, tu tipo de creador y tu alma gemela entre la gente que sigues.

![Tres pantallas de un Wrapped de Instagram](pantallas.png)

## Qué necesitas

- Un ordenador con la [app de escritorio de Claude](https://claude.com/download) y un plan de pago (Pro o superior).
- Una cuenta de Instagram profesional para ver los seguidores que trajo cada reel. Con una personal, sale con visitas y me gusta.

## Cómo se usa

1. Crea una carpeta vacía y ábrela en la pestaña **Code** de la app de Claude.
2. Pega este mensaje:

```
Descarga la skill de https://github.com/MatiasAlessandroOS/wrapped-instagram en .claude/skills/wrapped-instagram de esta carpeta, lee su SKILL.md y hazme mi Wrapped de Instagram.
```

3. Inicia sesión en Instagram en la ventana que te abra. No te va a preguntar nada más.

Para tenerla siempre instalada, en Claude Code:

```
/plugin marketplace add MatiasAlessandroOS/wrapped-instagram
/plugin install wrapped-instagram@wrapped-instagram
```

## Qué hace y qué no

- Solo lee. No publica, no escribe mensajes y no cambia nada en tu cuenta.
- La sesión la abres tú. La skill le prohíbe a Claude pedirte la contraseña.
- El Wrapped se queda en tu carpeta. Tú decides si lo compartes.
- Es un proyecto independiente, sin relación con Instagram, Spotify ni Anthropic. Instagram puede cambiar su web o limitar la lectura automática: úsala bajo tu responsabilidad.

Hecho por [@alessandro_os_](https://www.instagram.com/alessandro_os_/). Licencia MIT.
