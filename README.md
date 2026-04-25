# 🇩🇴 Tres en Raya – Quisqueya Edition

## 👤 Nombre del Estudiante
**Jeyson Andrés Santos De los Santos**

---

## 📖 Descripción del Juego

**Tres en Raya – Quisqueya Edition** es el clásico juego de Tic-Tac-Toe desarrollado con React.js, pero con un toque 100% dominicano. En lugar de las aburridas X y O, aquí se enfrentan los **Taínos ⚔️** contra los **Caribes 🌴** en un tablero inspirado en los colores de la bandera de la República Dominicana 🇩🇴.

### Características del juego:
- Tablero 3×3 interactivo con animaciones
- Turnos alternados entre ⚔️ Taíno (Jugador 1) y 🌴 Caribe (Jugador 2)
- Detección automática del ganador y empate
- Celdas ganadoras con efecto de brillo dorado
- Marcador de puntajes persistente
- Historial de partidas (últimas 20)
- Botón "Reiniciar" para nueva partida
- Botón "Borrar Todo" para resetear el marcador
- Datos guardados con `localStorage` y `useEffect` — ¡sobreviven al recargar!
- Diseño con colores patrios: azul `#002D72` y rojo `#CE1126`
- Mensajes finales en buen dominicano 😄

---

## 💡 ¿Qué aprendí?

Con este proyecto aprendí los conceptos fundamentales de React.js:

- **Componentes**: cómo estructurar una aplicación en piezas reutilizables
- **useState**: cómo manejar el estado del tablero, los turnos, el puntaje y el historial
- **useEffect**: cómo sincronizar el estado con `localStorage` para que los datos persistan entre sesiones
- **JSX**: cómo escribir HTML dentro de JavaScript de forma declarativa
- **Manejo de eventos**: cómo responder a clics del usuario y actualizar la interfaz
- **Lógica de juego**: cómo detectar las 8 combinaciones ganadoras del Tres en Raya

---

## 😓 ¿Qué parte fue más difícil?

La parte más difícil fue **la detección del ganador**. Al principio no tenía claro cómo comparar las combinaciones ganadoras con el estado del tablero. Tuve que pensar bien en cómo representar cada celda con un índice del 0 al 8 y luego recorrer todas las combinaciones ganadoras para ver si alguna coincidía. También fue retador entender cómo `useEffect` se sincroniza con `localStorage` sin causar loops infinitos.

---

## 🛠️ Tecnologías usadas

- React 18 (vía CDN)
- JavaScript (ES6+)
- Babel Standalone (para JSX en el navegador)
- CSS puro con animaciones
- localStorage API
- Google Fonts (Bebas Neue + Nunito)

---

## 🚀 Cómo ejecutar el proyecto

### Opción 1 – Abrir directo en el navegador
Simplemente abre el archivo `index.html` en cualquier navegador. ¡No necesita instalación!

### Opción 2 – Ver en línea (GitHub Pages)
👉 [https://jeysons95.github.io/tres-en-raya--individual/](https://jeysons95.github.io/tres-en-raya--individual/)

---

## 📁 Estructura del proyecto

```
tres-en-raya-final/
├── index.html              ← Juego completo (React incluido)
├── README.md               ← Este archivo
└── evidencia_historial.txt ← Evidencia del proyecto
```

---

*¡Quisqueya la bella, siempre campeona! 🇩🇴*
