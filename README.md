# Sistemas-Digitales-Tatiana-Sarabia
# Práctica 02: Circuitos Lógicos — Simulaciones en Proteus

Repositorio con los cinco archivos de simulación en **Proteus** correspondientes a la **Práctica 02 de Circuitos Lógicos** (*Sistemas Digitales — TIB330424*), junto con el resumen de sus expresiones simplificadas y conteo de compuertas.

## Información de la práctica

- **Institución:** Universidad Nacional de Chimborazo · Facultad de Ingeniería
- **Carrera:** Ingeniería en Tecnologías de la Información
- **Asignatura:** Sistemas Digitales (`TIB330424`)
- **Docente:** Mgs. Marco A. Nolivos Vimos
- **Semestre y paralelo:** Primero "B" (`2026-2S`)
- **Integrante:** Tatiana Lisbeth Sarabia Paguay

---

## Contenido del repositorio

Cada archivo `.rar` está comprimido en formato **RAR5** (método 3, diccionario de 128 KB) y contiene un proyecto de Proteus (`.pdsprj`) junto con su archivo de espacio de trabajo (`.workspace`).

| Función | Archivo | Tamaño `.rar` | Proyecto Proteus | Tamaño `.pdsprj` | CRC32 (`.pdsprj`) | Espacio de trabajo |
| :---: | :--- | :---: | :--- | :---: | :---: | :--- |
| **F1** | `Primero.rar` | 15,047 B | `Tati1.pdsprj` | 14,559 B | `4D1A76FD` | `Tati1.pdsprj.MATEO.Mateo.workspace` |
| **F2** | `Segundo.rar` | 15,168 B | `Tati2.pdsprj` | 14,631 B | `AA68FD74` | `Tati2.pdsprj.MATEO.Mateo.workspace` |
| **F3** | `Tercero.rar` | 17,104 B | `Tati3.pdsprj` | 16,570 B | `97E8ACE3` | `Tati3.pdsprj.MATEO.Mateo.workspace` |
| **F4** | `Cuarto.rar` | 14,441 B | `Tati4.pdsprj` | 13,938 B | `3F22D595` | `Tati4.pdsprj.MATEO.Mateo.workspace` |
| **F5** | `Cinco.rar` | 16,704 B | `cinco.pdsprj` | 16,179 B | `869039B9` | `cinco.pdsprj.MATEO.Mateo.workspace` |

> **Nota:** los archivos `F1`–`F4` siguen el patrón `Tati1.pdsprj`–`Tati4.pdsprj`, mientras que `F5` está en minúsculas (`cinco.pdsprj`).

---

## Funciones lógicas y simplificación

Las expresiones mínimas obtenidas mediante **Álgebra de Boole** y **mapas de Karnaugh** coinciden en los cinco casos:

| Función | Minitérminos | Expresión mínima | Compuertas originales | Compuertas simplificadas |
| :---: | :--- | :--- | :--- | :--- |
| **F1** | $\sum m(0,2,5,7)$ | `A'C' + AC` | 3 NOT, 4 AND, 1 OR | 2 NOT, 2 AND, 1 OR |
| **F2** | $\sum m(1,2,3,6,7)$ | `A'C + B` | 3 NOT, 5 AND, 1 OR | 1 NOT, 1 AND, 1 OR |
| **F3** | $\sum m(0,1,2,5,6)$ | `A'B'C' + A'CD' + A'C'D` | 4 NOT, 5 AND, 1 OR | 4 NOT, 3 AND, 1 OR |
| **F4** | $\sum m(1,3,5,7)$ | `C` | 2 NOT, 4 AND, 1 OR | Ninguna (`C` directo al LED) |
| **F5** | $\sum m(0,2,5,7,8,10)$ | `B'D' + A'BD` | 4 NOT, 6 AND, 1 OR | 3 NOT, 2 AND, 1 OR |

---

## Cómo abrir los archivos

1. Clona o descarga este repositorio:
   ```bash
   git clone <URL-del-repositorio>
