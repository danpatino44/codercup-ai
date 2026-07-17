# CoderCup AI — Landing

Landing page para **CoderCup AI**: 5 clases gratis por YouTube para aprender a construir con IA, con una competencia final por USD 1.000 en premios, cursos y una carrera completa (10–14 de agosto).

Página estática, autocontenida (un solo `index.html` + assets). Sin build ni dependencias de servidor.

## Estructura

```
index.html          # toda la página (HTML + CSS + JS inline)
assets/
  hero-bg.jpg        # fondo estrellado del hero
  trophy-hero.png    # copa 3D
  sparkle.png        # destello del título
  logos/             # logos de marca
```

## Características del hero

- **Countdown LED** tipo matriz de puntos que cuenta hasta el 10/8 (se adapta al ancho).
- **Efecto de inclinación 3D** de la copa que sigue al cursor.
- **CTA con brillo** (sheen) animado.

## Desarrollo

No requiere build. Para previsualizar localmente:

```bash
python3 -m http.server 8000
# abrir http://localhost:8000
```

## Deploy

Se publica con **GitHub Pages** desde la rama `main` (raíz del repo).
