# 🧠 Inteligencia Artificial

**Grado en Ingeniería Informática · Universidad de Granada · Curso 2020/21**

![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)
![Búsqueda](https://img.shields.io/badge/búsqueda-BFS%20·%20coste%20uniforme-555)
![Juegos](https://img.shields.io/badge/juegos-poda%20alfa--beta-555)

Prácticas de la asignatura de Inteligencia Artificial: agentes que planifican rutas con algoritmos de búsqueda y un jugador automático para un juego de tablero.

## 📚 Prácticas

| Práctica | Problema | Técnicas |
| --- | --- | --- |
| [**P2 · Los extraños mundos de Belkan**](Practica2) | Un agente debe llegar a una casilla objetivo de un mapa con distintos terrenos | Búsqueda en profundidad, en anchura y de coste uniforme |
| [**P3 · Conecta 4 BOOM!**](Practica3) | Jugador automático para una variante de Conecta 4 con fichas bomba | Poda alfa-beta con función heurística propia |

### P2 · Los extraños mundos de Belkan

- **Menor número de acciones:** búsqueda en anchura (BFS) sobre los estados del agente (posición y orientación).
- **Menor consumo de batería:** búsqueda de coste uniforme con cola de prioridad. El coste de cada casilla depende del terreno, y objetos como el bikini o las zapatillas lo reducen, así que el agente puede desviarse a recogerlos si le compensa.

📄 Explicación detallada en [DefensaP2.pdf](Practica2/DefensaP2.pdf).

### P3 · Conecta 4 BOOM!

- **Poda alfa-beta** con profundidad 8 para elegir la mejor jugada.
- **Función de valoración propia** para puntuar los tableros intermedios.

```bash
cd Practica3/Conecta4Boom_linux
make
./Conecta4Boom
```

## 📁 Estructura

```
IA/
├── Practica2/   Código del agente (jugador.cpp) y defensa de la práctica
└── Practica3/   Entorno de Conecta 4 BOOM! con el jugador implementado (player.cpp)
```
