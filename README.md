<h1 align="center">Falken's Maze</h1>

<p align="center">Editor visual de laberintos: elige un bloque, píntalo en la cuadrícula y guarda el resultado.</p>

<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white">
  <img alt="JavaFX" src="https://img.shields.io/badge/JavaFX-1B6AC6?style=for-the-badge&logo=openjdk&logoColor=white">
  <img alt="Maven" src="https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white">
</p>

<p align="center"><img src="docs/demo.gif" width="560" alt="Creación de un laberinto bloque a bloque"></p>

## Funciones

- Ocho tipos de bloque y una papelera para borrar.
- Laberintos nuevos con el tamaño que elijas.
- Guardar y abrir en XML, JSON o binario.
- Tiempo y sonido asociados a cada laberinto.

> Para guardar, elige antes un archivo de sonido en **Options → Sound**.

## Cómo ejecutarlo

Necesitas JDK 16 o superior y Maven.

```bash
git clone https://github.com/fedorlit/FalkenMaze_FLK.git
cd FalkenMaze_FLK/falkensmaze/falkensmaze
mvn clean javafx:run
```

## Estructura

| Clase | Función |
| --- | --- |
| `Principal` | Ventana principal y menús |
| `MazeCanvas` | Lienzo donde se dibuja el laberinto |
| `BlocksPanel` | Paleta de bloques |
| `Maze` | Modelo, con guardado y carga en XML, JSON y binario |
| `DialogSize`, `DialogTime` | Diálogos de tamaño y tiempo |

---

Proyecto académico de JavaFX. Parte del código conserva el paquete original `pedro.ieslaencanta.com`.
