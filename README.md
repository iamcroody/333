# 333

**Mi sitio personal: un letrero de neón que se enciende por partes, un reloj para trabajar, una biblioteca comentada y un simulador de blockchain que puedes romper.**

Está hecho con Next.js y se exporta como sitio estático, así que no necesita servidor.

## Qué hay adentro

| Sección | Ruta | Qué encuentras |
|---|---|---|
| **Home** | `/` | El letrero. Se enciende en secuencia y de vez en cuando falla una letra, como el neón de verdad |
| **Work** | `/proyectos` | Proyectos propios más los repositorios públicos, que se leen en vivo de la API de GitHub |
| **Archive** | `/archivos` | Libros, con lo que me dejó cada uno |
| **Time** | `/reloj` | Reloj, pomodoro y hora mundial. Triple clic para pantalla completa |
| **Node** | `/blockchain` | Simulador de blockchain, hecho aparte con React, TypeScript y Vite |

### El simulador

Crea billeteras y transacciones, mina bloques con dificultad ajustable y mira cómo cada bloque apunta al hash del anterior. Luego altera un dato a mano: la cadena se invalida desde ahí en adelante, y se ve por qué es difícil falsificar un registro.

## Correrlo

```bash
git clone https://github.com/iamcroody/333.git
cd 333
npm ci
npm run dev
```

Abre `http://localhost:3000`. Para generar el sitio estático en `out/`:

```bash
npm run build
```

El simulador se trabaja por separado:

```bash
cd simulador-blockchain
npm ci
npm run dev
```

## Dónde está cada cosa

```
pages/                 una página por sección
components/            NeonName (el letrero) y Menu333 (la barra de abajo)
data/                  libros, textos y proyectos
hooks/                 lectura de la API de GitHub
public/                logos, texturas, sonidos y el simulador ya compilado
simulador-blockchain/  código fuente del simulador
```

Cada cambio en `master` se compila y se publica solo en GitHub Pages.

## Hecho con

Next.js 15, React 19, Tailwind CSS 4, Framer Motion y Howler para el sonido del neón.
