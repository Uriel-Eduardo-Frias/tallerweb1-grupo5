<h1 align="center">🧠 TriviaMaster — Juego Web Multijugador</h1>

<p align="center">
  <strong>Aplicación web multijugador de preguntas y respuestas en tiempo real con salas en vivo, dos modos de juego, comodines estratégicos, logros y ranking global.</strong><br>
  Proyecto grupal desarrollado para <em>Taller Web I</em> — Tecnicatura en Desarrollo Web (UNLaM).
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java_25-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 25" />
  <img src="https://img.shields.io/badge/Spring_MVC_6-6DB33F?style=for-the-badge&logo=spring&logoColor=white" alt="Spring MVC" />
  <img src="https://img.shields.io/badge/WebSockets_(STOMP)-0F172A?style=for-the-badge&logoColor=white" alt="WebSockets STOMP" />
  <img src="https://img.shields.io/badge/Hibernate_6-59666C?style=for-the-badge&logo=hibernate&logoColor=white" alt="Hibernate" />
  <img src="https://img.shields.io/badge/Thymeleaf-005F0F?style=for-the-badge&logo=thymeleaf&logoColor=white" alt="Thymeleaf" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" alt="Maven" />
  <img src="https://img.shields.io/badge/JUnit_%26_Mockito-25A162?style=for-the-badge&logo=junit5&logoColor=white" alt="JUnit y Mockito" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
</p>

---

## 📸 Vista Previa

> 🚧 *Capturas de pantalla próximamente.*

---

## 👨‍💻 Mi Rol y Contribuciones Destacadas

Dentro del desarrollo en equipo, fui responsable del diseño e implementación end-to-end de las mecánicas centrales en partida, el sistema de comodines en tiempo real, la progresión por niveles y la estandarización arquitectónica del proyecto:

### 🃏 Sistema de Comodines por Modo de Juego y Nivel
Implementación completa en todas las capas (modelo de dominio, repositorio Hibernate, servicio transaccional, endpoints REST, eventos WebSocket/STOMP y UI):
- **Modo Tradicional (`TURNO_TODOS`) — Comodines tácticos individuales:**
  - **Tiempo Extra (+10s)** *(Nivel 1)*: suma 10 segundos al cronómetro de la pregunta en curso.
  - **Doble Chance (2x Chance)** *(Nivel 2)*: habilita un segundo intento tras un primer fallo, gestionado mediante excepciones de negocio con rollback controlado (`noRollbackFor`).
  - **50/50** *(Nivel 3)*: descarta aleatoriamente 2 opciones incorrectas desde el servidor aplicando una penalización de 5 segundos al reloj.
- **Modo Rápido (`PRIMERO_GANA`) — Comodines competitivos en tiempo real contra el rival:**
  - **Borroso (5s)** *(Nivel 1)*: difumina las opciones del oponente durante 5 segundos vía eventos STOMP.
  - **Mezclar** *(Nivel 2)*: desordena dinámicamente en el DOM las opciones de respuesta del rival.
  - **Bloqueo (10s)** *(Nivel 3)*: congela al oponente durante 10 segundos con validación en cliente y servidor (`bloqueadoHasta` + `JugadorBloqueadoException`).
- **Reglas de negocio:** límite de 1 comodín por ronda por jugador (deshabilitando el resto en backend y UI al activarlo), stock limitado por partida y validación de nivel requerido.

### ⏱️ Motor de Preguntas, Categorías, Cronómetro y Flujo de Partida
- Diseño e implementación del módulo de **Categorías, Preguntas y Opciones**, con mezcla aleatoria (`Collections.shuffle`), selección sin repeticiones dentro de una misma partida y carga inicial en `data.sql` (6 categorías, 30 preguntas y catálogo de comodines).
- Temporizador de **15 segundos por pregunta** en `partida-pregunta.html` con barra de progreso dinámica, bloqueo al finalizar y envío automático de estado `tiempo-agotado`.
- Cierre inmediato de ronda para el modo `PRIMERO_GANA` en `ServicioRondaImpl` y ajustes en `PartidaController` para evitar bloqueos por respuestas asincrónicas.

### 📈 Progresión por Niveles y Perfil de Jugador
- Cálculo de nivel del jugador (**Niveles 1, 2 y 3** según victorias acumuladas) en `ServicioEstadisticaImpl`.
- Visualización de nivel y estado de comodines bloqueados/desbloqueados en el perfil privado (`/perfil`), perfil público (`/perfil/{id}`) y buscador de jugadores (`/buscar-jugadores`).

### 🧱 Arquitectura por Capas, Calidad de Código, Testing y CI
- Reestructuración de paquetes hacia una arquitectura limpia por capas (`dominio.modelo`, `dominio.enumeration`, `dominio.excepcion`, `dominio.repositorio`, `dominio.servicio`, `infraestructura`, `presentacion`).
- Refactorización de servicios y controladores para cumplir con **Checkstyle**, **PMD**, **CPD** y **Prettier**.
- Suite de tests unitarios, de repositorio y de controlador (`ServicioComodinImplTest`, `ControladorComodinTest`, `RepositorioComodinImplTest`, `ServicioPartidaPreguntaTest`, `PartidaControllerTest`, entre otros) y configuración inicial de CI en `.github/workflows/ci.yml`.

---

## ✨ Funcionalidades del Proyecto

- **🔐 Autenticación y Perfil:** Registro, inicio de sesión con sesión HTTP y edición de biografía y avatar.
- **🏟️ Salas Multijugador y Lobby en Vivo:**
  - Creación de salas públicas o privadas con código de invitación (`TRV-XXXX`), capacidad configurable (2 a 10 jugadores) y duración personalizable (3, 5, 8 o 10 rondas).
  - Sincronización en tiempo real mediante **WebSockets** (`/ws` + `/topic/salas/{codigo}`) para ingreso de jugadores, confirmación de estado *"listo"* e inicio de partida.
- **⚔️ Dos Dinámicas de Juego:**
  - **Turno de Todos (`TURNO_TODOS`):** todos los jugadores responden cada pregunta dentro del tiempo límite.
  - **Primero en Responder Gana (`PRIMERO_GANA`):** el más rápido en acertar gana la ronda y hace avanzar la partida.
- **🔄 Ciclo de Rondas y Revancha:** Votación de categoría por ronda (*Historia, Ciencia, Geografía, Deportes, Arte, Entretenimiento*), pantalla de pregunta con comodines, resultado parcial, podio final (+100 pts por acierto, desempate por aciertos y racha) y revancha con notificación en sala.
- **🏆 Ranking, Buscador y Logros:** Leaderboard global, historial, porcentaje de aciertos, buscador de perfiles públicos y logros evaluados automáticamente al cerrar cada partida (*En Racha, Fuego Puro, Campeón Debutante, Erudito, Imparable*).
- **📅 Desafío Diario:** Modo individual con 5 preguntas aleatorias del día, seguimiento de intentos, historial y ranking diario.

---

## 🛠️ Stack Tecnológico

| Capa | Tecnologías |
| :--- | :--- |
| **Backend** | Java 25 (LTS), Spring Web MVC 6.2, Spring WebSocket / Messaging (STOMP), Hibernate ORM 6.6, Jakarta Servlet API 6.0 |
| **Frontend** | Thymeleaf 3.1, HTML5, CSS3, JavaScript, STOMP.js, Bootstrap 5 |
| **Base de Datos** | MySQL 8+ (local / Docker) y HSQLDB (tests de integración/repositorio) |
| **Servidor y Build** | Maven 3.9+, Embedded Jetty Server 12 (`jetty:run`), Docker & Docker Compose |
| **Testing** | JUnit, Mockito, Hamcrest, Spring Test |
| **Calidad y CI** | Prettier, Checkstyle, PMD, CPD, JaCoCo (cobertura mínima 80%), GitHub Actions |

---

## 📂 Arquitectura del Proyecto

```text
src/main/java/com/tallerwebi/
├── config/            # Configuración de Spring Web MVC, Hibernate y WebSockets (STOMP)
├── dominio/
│   ├── enumeration/   # Categorias, ModoJuego, TipoComodin, TipoLogro y estados
│   ├── excepcion/     # Excepciones de negocio (JugadorBloqueadoException, PrimerIntentoFallidoDobleChanceException, etc.)
│   ├── modelo/        # Entidades JPA y modelos de dominio
│   ├── repositorio/   # Interfaces de acceso a datos
│   └── servicio/      # Contratos de negocio e implementaciones (@Service, @Transactional)
├── infraestructura/   # Implementaciones de repositorios con Hibernate / SessionFactory
└── presentacion/      # Controladores Spring MVC / REST y DTOs
```

---

## ✅ Calidad de Código y Testing

El ciclo de Maven (`pom.xml`) ejecuta controles automáticos en las fases `process-sources`, `validate` y `test`:

| Herramienta | Propósito |
| :--- | :--- |
| **Prettier** | Formateo automático de código Java (`mvn prettier:write`). |
| **Checkstyle** | Convenciones de nombres, estructura, importaciones y Javadocs (Google Style). |
| **PMD & CPD** | Análisis estático de buenas prácticas y detección de código duplicado. |
| **JaCoCo** | Reporte de cobertura de código con umbral mínimo obligatorio del **80%** en líneas. |
| **JUnit / Mockito / Hamcrest** | Pruebas unitarias de dominio, repositorios sobre HSQLDB y controladores con Spring Test. |

---

## 🚀 Cómo Ejecutar el Proyecto Localmente

### Requisitos previos
- **Java 25 (LTS)** y **Maven 3.9+** configurados en el `PATH`.
- **Docker** y **Docker Compose** (para levantar la base de datos MySQL o el stack completo en contenedores).

### Opción 1: Base de datos en Docker + Jetty embebido (desarrollo)

```bash
# 1. Construir y levantar el contenedor de MySQL en el puerto 3306
docker build -f DockerfileSQL -t mysql .
docker run --env-file .env --name tallerwebi-mysql -d -p 3306:3306 mysql

# 2. Iniciar la aplicación con Jetty embebido
mvn clean jetty:run
```

### Opción 2: Stack completo con Docker Compose (App + MySQL)

```bash
# 1. Empaquetar el archivo WAR
mvn clean package

# 2. Levantar aplicación y base de datos en contenedores
docker-compose up --build
```

Una vez iniciado por cualquiera de las dos opciones, accedé desde el navegador a:  
`http://localhost:8080/spring`

### Ejecutar validaciones, tests y reporte de cobertura

```bash
# Corre Checkstyle, PMD, CPD, tests unitarios/integración y verificación JaCoCo
mvn clean test

# Generar reporte visual de cobertura en .calidad-de-codigo/jacoco/index.html
mvn jacoco:report
```

---

## 👥 Equipo — Grupo 5 (UNLaM)

Proyecto desarrollado de forma colaborativa para la materia *Taller Web I*:

- **Uriel Eduardo Frias** — [@Uriel-Eduardo-Frias](https://github.com/Uriel-Eduardo-Frias)
- **Juanpi134** — [@Juanpi134](https://github.com/Juanpi134)
- **Juan-ib21** — [@Juan-ib21](https://github.com/Juan-ib21)
