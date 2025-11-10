# 🔢 Rotation Pool  
### Juego clásico de precisión y estrategia

> [!note]
> **Objetivo:** Sumar puntos embocando bolas en orden numérico.  
> Cada bola vale su número, y gana quien alcanza **61 puntos o más** (de un total de 120 posibles).

---

## ⚙️ Configuración
- Se juegan las **15 bolas numeradas del 1 al 15**.  
- Se colocan en triángulo, con la **1 al frente** y la **2 y 3 en las esquinas**.  
- La blanca puede colocarse libremente detrás de la línea de tiro inicial.  

---

## 🎯 Desarrollo
1. Siempre se debe **golpear primero la bola con el número más bajo** en la mesa.  
2. Si se emboca cualquier bola después de tocar primero la correcta, el tiro es **válido** y se suman los puntos correspondientes.  
3. El jugador continúa mientras emboca legalmente.  
4. Si no emboca, el turno pasa al siguiente jugador.  

---

## ⚠️ Faltas y castigos

| Situación | Descripción | Consecuencia |
|------------|--------------|---------------|
| ❌ No tocar primero la bola más baja | Se golpea otra bola antes o ninguna | Pierdes el turno y el rival recibe **bola en mano** |
| ⚪ Meter la blanca (*scratch*) | La blanca entra en una tronera | Pierdes el turno + bola en mano al rival |
| 🚫 No tocar ninguna banda tras el impacto | Ni la blanca ni ninguna bola tocan banda | Falta: pierdes turno + bola en mano al rival |
| 💨 Sacar una bola fuera de la mesa | Cualquier bola salta fuera | Se recoloca la más baja en su punto y el rival recibe bola en mano |
| ⚠️ Tres faltas consecutivas | Tres turnos seguidos con falta | Pierdes automáticamente el juego |

> [!info]
> **Perder el turno** significa que tu tiro termina inmediatamente,  
> pero **no pierdes tu siguiente turno**.  
> El rival juega enseguida (con bola en mano), y luego el turno vuelve a ti cuando corresponda.

---

## 🧩 Ejemplo práctico
- La bola más baja en la mesa es la **5**.  
- **Jugador A** golpea primero la **7** → ❌ Falta → pierde el turno → **Jugador B** recibe **bola en mano**.  
- **Jugador B** coloca la blanca donde quiera y golpea la **5** → ✅ Emboca la 5 → suma 5 puntos.  
- El juego continúa alternando turnos normales.

---

## 💡 Consejos de estrategia

> [!tip]
> - Golpea **suave y con control**, enfocándote en dejar buena posición para la siguiente bola.  
> - Aprende a **usar las bandas** para preparar el siguiente tiro.  
> - Si no tienes tiro claro, **haz una defensiva**: toca la bola más baja con poca fuerza y deja la blanca en una posición difícil.  
> - Evita las faltas consecutivas: tres seguidas significan perder la partida.  

---

## 🔶 Comparativa con Diamond Rotation

| Aspecto | Rotation Pool | Diamond Rotation |
|----------|----------------|------------------|
| Recolocación de bolas | No se recolocan (quedan donde caen) | Algunas se colocan en puntos fijos (diamantes laterales) |
| Puntuación | Cada bola vale su número | Igual, pero con disposición distinta |
| Faltas | Bola en mano al rival | Bola en mano al rival |
| Estilo | Clásico, estratégico | Más técnico y visual |
| Enfoque | Juego de precisión y acumulación de puntos | Juego de control y posicionamiento |

---

⬅️ [[03_10_Ball|10-Ball]] | ➡️ [[05_Diamond_Rotation|Diamond Rotation]] | 🏠 [[00_Indice_Principal|Índice]]