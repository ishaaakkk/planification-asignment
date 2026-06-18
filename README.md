<div align="center">
  <h1>🏨 AI Hotel Booking Planner</h1>
  <p><strong>Intelligent State-Space Planning for Optimal Hotel Resource Allocation</strong></p>
</div>

<p align="center">
  <img src="https://img.shields.io/badge/Language-PDDL-blue.svg" alt="Language">
  <img src="https://img.shields.io/badge/Planner-Metric--FF-orange.svg" alt="Planner">
  <img src="https://img.shields.io/badge/Course-Artificial%20Intelligence-success.svg" alt="Course">
</p>

---

[🇬🇧 English version below](#english-version)

## 📖 Descripción General

Este proyecto consiste en un **sistema inteligente de asignación de reservas de hotel** que utiliza la planificación basada en el espacio de estados. Desarrollado enteramente en **PDDL (Planning Domain Definition Language)**, el sistema es procesado mediante el planificador **Metric-FF** para encontrar la solución matemática óptima a un complejo problema de logística y ocupación.

El planificador no solo asigna a los huéspedes a sus habitaciones respetando restricciones estrictas (fechas, solapamientos, capacidades), sino que **optimiza una métrica de costes multidimensional**. El sistema evalúa continuamente si es más rentable descartar una reserva, sacrificar la preferencia de orientación del cliente, o abrir una nueva habitación, alcanzando el equilibrio perfecto según los pesos definidos.

## 🎯 Objetivos y Competencias (Inteligencia Artificial)

Este proyecto demuestra la asimilación y aplicación práctica de conceptos críticos de Ciencias de la Computación, Inteligencia Artificial y modelado de datos:

- **Modelado de Dominios (PDDL):** Abstracción de un problema real en predicados lógicos, fluentes numéricos (`metric`) y acciones (operadores de transición de estado).
- **Planificación Heurística y Espacio de Estados:** Resolución de problemas complejos mediante la exploración eficiente de grafos de estado.
- **Ingeniería de Software Incremental y Modularidad:** Diseño estructurado del software a través de iteraciones (extensiones) añadiendo complejidad paulatina sin romper el estado base.
- **Gestión Dinámica y Estructuras de Costes:** Balanceo de funciones matemáticas concurrentes (coste de desperdicio, coste de rechazo, etc.) para hallar el plan óptimo.
- **Testing y Profiling Automatizado:** Creación de scripts en Python para generar juegos de prueba masivos aleatorios y evaluar la degradación de rendimiento computacional ($Tiempo$ vs $Tamaño$).

## 🏗️ Arquitectura y Estructura de Archivos

El repositorio está estructurado basándose en el enfoque de desarrollo incremental (Nivel básico + 4 extensiones):

```text
📦 AI-Hotel-Booking-Planner
├── 📂 FFfluentes
│   ├── 📂 basico/          # Nivel Base: Asignación simple validando solapamiento y aforo.
│   ├── 📂 ext1/            # Extensión 1: Optimiza el número de reservas (permite descartes).
│   ├── 📂 ext2/            # Extensión 2: Ext 1 + Asignación orientada a las preferencias (N/S/E/O).
│   ├── 📂 ext3/            # Extensión 3: Ext 2 + Minimización de plazas desperdiciadas.
│   ├── 📂 ext4/            # Extensión 4: Ext 3 + Minimización del nº de habitaciones usadas.
│   └── 📂 tiempoVStamanyo/ # Scripts Python (Generación masiva) y analítica de rendimiento.
├── 📄 Informe.pdf          # Memoria técnica detallada, modelos matemáticos y análisis.
└── 📄 PracticaPlanificacion.pdf # Especificaciones y requerimientos originales.
```

**Archivos Principales en cada directorio:**
- `dominio.pddl`: Contiene la lógica del negocio. Define los tipos de objetos, los predicados lógicos y los operadores matemáticos (ej: `asignar-reserva`, `descartar-reserva`).
- `problema*.pddl`: Instancias específicas del estado inicial (habitaciones disponibles, lista de solicitudes de reserva) y las métricas de minimización (`:metric`).

## 🛠️ Tecnologías y Herramientas

- **PDDL (Planning Domain Definition Language):** Estándar internacional para definir problemas de planificación en IA.
- **Metric-FF (Fast Forward):** Uno de los motores de planificación heurística más premiados, modificado para soportar fluentes numéricos y métricas de optimización.
- **Python 3:** Utilizado para scripting de soporte, automatización de juegos de pruebas y ploteo de gráficas de rendimiento (Matplotlib).

## 🚀 Requisitos e Instalación

### Prerrequisitos
Para ejecutar el planificador localmente, necesitas tener el binario de **Metric-FF** compilado para tu sistema, o en su defecto usar los binarios provistos junto con el código (`metricff.exe` o `ff`).
- **En sistemas Linux/Mac:** Utiliza el binario de consola estándar provisto como `ff` otorgándole permisos de ejecución.
- **En sistemas Windows:** Se requiere un entorno compatible con Cygwin (las carpetas incluyen las dependencias necesarias `cygwin1.dll` y `metricff.exe`).

### Ejecución de Pruebas
Abre tu terminal, navega al directorio de la extensión que deseas probar, y ejecuta el planificador pasando el dominio y el fichero de problema:

```bash
# Ejemplo ejecutando la extensión 4 desde su respectivo directorio
cd FFfluentes/ext4

# Ejecutar el planificador (Linux/Mac)
./ff -o dominio.pddl -f problema.pddl

# Ejecutar el planificador (Windows)
./metricff.exe -o dominio.pddl -f problema.pddl
```

## ✨ Características Principales (Features)

- **Asignación Libre de Conflictos:** Algoritmo preciso que garantiza cero solapamientos de fechas y respeta invariablemente el límite de aforo físico.
- **Gestión Inteligente de Descartes:** Capacidad del sistema para rechazar automáticamente una reserva si hacerlo resulta en una ganancia neta superior asumiendo nuevas reservas.
- **Satisfacción del Cliente:** Asignación inteligente respetando la orientación deseada por el cliente (Norte, Sur, Este, Oeste), penalizando matemáticamente las fallas.
- **Eficiencia Espacial (Zero-Waste):** Algoritmos de minimización de desperdicio que priorizan asignar pequeños grupos a habitaciones reducidas antes que a grandes suites familiares.
- **Reducción de Infraestructura:** Optimización para alojar la mayor cantidad de clientes abriendo el menor número de plantas/habitaciones posibles, reduciendo costes de mantenimiento.
- **Escalabilidad Comprobada:** Capacidad para resolver problemas masivos autogenerados, demostrando viabilidad en tiempos asintóticos racionales.

---
<a name="english-version"></a>
<br>

<div align="center">
  <h2>🇬🇧 English Version</h2>
</div>

## 📖 General Description

This project consists of an **intelligent hotel reservation allocation system** that leverages state-space planning. Developed entirely in **PDDL (Planning Domain Definition Language)**, the system is processed using the **Metric-FF** planner to find the optimal mathematical solution to a complex occupancy logistics problem.

The planner does more than just assign guests to rooms without scheduling conflicts; it **optimizes a multi-dimensional cost metric**. The system continuously evaluates whether it is more profitable to reject a booking, ignore a client's room orientation preference, or open a closed room, finding the perfect balance based on predefined variable weights.

## 🎯 AI & Programming Competencies

This project demonstrates practical application of crucial Computer Science and Artificial Intelligence concepts:
- **Computational Domain Modeling (PDDL):** Abstracting a real-world problem into logical predicates, numeric fluents, and state transition operators.
- **Heuristic State-Space Search:** Solving complex mathematical problems through efficient state graph exploration.
- **Incremental Software Engineering:** Designing software in iterations (extensions) to progressively add complexity.
- **Dynamic Cost Structures:** Balancing concurrent mathematical functions to calculate optimal plans.
- **Automated Stress Testing:** Using Python to generate massive random datasets and benchmark computational performance over time.

## 🏗️ Architecture & File Structure

The project is divided incrementally into a base layer and 4 extensions:
- **`basico/`**: Simple allocation verifying date overlaps and room capacity.
- **`ext1/`**: Optimizes the number of accepted reservations (allows dropping bookings).
- **`ext2/`**: Ext 1 + Orientation preferences (North, South, East, West).
- **`ext3/`**: Ext 2 + Minimizes wasted empty beds in assigned rooms.
- **`ext4/`**: Ext 3 + Minimizes the total number of rooms used.
- **`tiempoVStamanyo/`**: Python scripts for performance profiling and dataset generation.

Inside each folder, the core logic lies in `dominio.pddl` (business logic and actions) and `problema*.pddl` (specific instance datasets and optimization metrics).

## 🛠️ Technologies
- **PDDL** (Planning Domain Definition Language)
- **Metric-FF** (Heuristic AI Planner)
- **Python 3** (Scripting, Testing & Data Visualization)

## 🚀 Installation & Usage

Navigate to any extension folder via terminal and run the Metric-FF binary with the domain and problem files:

```bash
# Linux/Mac Example
./ff -o dominio.pddl -f problema.pddl

# Windows Example
./metricff.exe -o dominio.pddl -f problema.pddl
```

## ✨ Main Features
- **Conflict-Free Booking:** Ensures zero date overlaps and strict capacity compliance.
- **Smart Rejection System:** Drops less profitable bookings to maximize overall hotel capacity.
- **Customer Satisfaction:** Honors room orientation requests (N, S, E, W) whenever mathematically viable.
- **Spatial Efficiency:** Matches party sizes exactly to room capacities to minimize empty beds.
- **Infrastructure Savings:** Packs guests into the minimum number of rooms possible to reduce maintenance costs.
