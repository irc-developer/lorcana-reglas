## ❓ Duda

En una partida de dos jugadores, cada uno controla un [Donald Duck - Flustered Sorcerer](https://cards.lorcast.io/card/digital/large/crd_a776c58f579148a7b4e6944fb3d9f12e.avif?1740589388). Ana tiene 22 de lore y Bruno tiene 23. Ana, que tomó el primer turno de la partida, juega [Raging Storm](https://cards.lorcast.io/card/digital/large/crd_46ccfcbf96124424a2467f7f13a2f0c5.avif?1770259325). El efecto destierra a los dos Donald. ¿Quién gana? ¿Cómo se cuenta si es la primera partida de un mejor de tres?

---

## ✅ Respuesta

**Ana gana la partida con 22 de lore.** Mientras los dos Donald están en juego, **OBFUSCATE!** hace que cada oponente necesite 25 de lore. Al resolverse Raging Storm, ambos Donald salen de la zona de juego y sus efectos estáticos terminan. En el siguiente chequeo del estado del juego, los dos jugadores cumplen la condición de tener al menos 20 de lore.

Cuando varios jugadores cumplen condiciones en el mismo chequeo, los resultados ocurren **en orden de turno** (CR 1.8.4). En este ejemplo Ana es tanto la jugadora activa como quien tomó el primer turno, así que su resultado se aplica primero y la partida termina. El 23 de Bruno también cumple la condición. El total más alto no deshace el resultado ya aplicado.

### Si quien juega Raging Storm tomó el segundo turno

Aquí importa cómo se interpreta «en orden de turno». CR 2.1.3 define el orden en una partida de dos jugadores como el jugador inicial seguido del otro jugador. Si se aplica ese orden tal como está escrito, gana quien tomó el primer turno, incluso si su oponente juega Raging Storm. La lectura que empieza el chequeo por el jugador activo daría el resultado contrario en esa variante. CR 1.8.4 no especifica ese punto de partida y la prioridad del jugador activo en la bolsa corresponde a otro procedimiento. La variante queda pendiente de aclaración oficial.

### Primera partida de un mejor de tres

**Ana se pone 1–0 en partidas.** Si queda tiempo de ronda, se pasa a la segunda partida. En la estructura de Premier Play, Bruno, que perdió la primera, elige si juega primero o roba primero antes de que se vean las manos iniciales. La victoria del encuentro corresponde normalmente a quien gane dos partidas. Si se agota el tiempo y el procedimiento de fin de ronda deja la segunda sin ganador, la estructura suiza de Premier Play registra **1–0–1** a favor de Ana.

---

## 📘 Referencias

### Wiki de Lorcana

- [[01. Reglas/1. Principios generales/1.8. Chequeo del estado del juego (Game State Check)|Orden de los resultados del chequeo del estado del juego]]
- [[03. Reglas de Torneo/3. Operaciones en los torneos|Estructura del mejor de tres y elección de quién empieza]]

### Fuentes oficiales

- [Comprehensive Rules 2.3.0, §§1.8.1–1.8.5, pp. 6–7](https://files.disneylorcana.com/CRUpdate_EN_Oct-2026.pdf#page=6), [§§2.1.3 y 2.3.3.1, p. 10](https://files.disneylorcana.com/CRUpdate_EN_Oct-2026.pdf#page=10) y [§6.4.2.3, p. 32](https://files.disneylorcana.com/CRUpdate_EN_Oct-2026.pdf#page=32).
- [Tournament Rules del 14/07/2026, §3.3, pp. 13–15](https://files.disneylorcana.com/Tournament-Rules-7.14.2026_Update_EN.pdf#page=13).

---

## 🏷️ Tags

#banish #gsc #static-ability #tournament-rules
