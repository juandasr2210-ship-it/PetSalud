<div align="center">

<img src="docs/images/uts-escudo.png" alt="Escudo Unidades Tecnológicas de Santander (UTS)" width="110" />&nbsp;&nbsp;&nbsp;&nbsp;<img src="docs/images/uts-acreditada.png" alt="UTS Acreditada en Alta Calidad" width="110" />

# 🐾 PetSalud — Sistema de Gestión Clínica, Citas y Farmacia Veterinaria

**Plan de Trabajo con Scrum y Desarrollo Dirigido por Especificaciones (SDD) en Java**  
*Clínica Veterinaria PetSalud S.A.S. · Barrio Cabecera del Llano, Bucaramanga, Santander*

[![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.4.0-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Thymeleaf](https://img.shields.io/badge/Thymeleaf-MVC-005F0F?style=for-the-badge&logo=thymeleaf&logoColor=white)](https://www.thymeleaf.org/)
[![MySQL](https://img.shields.io/badge/MySQL_8-TiDB_Cloud-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Docker](https://img.shields.io/badge/Docker-Render-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

**Unidades Tecnológicas de Santander (UTS)** · Programación en Java · Tercer corte  
**Equipo de desarrollo:** Juan David Silva & David Cacua · **Docente / Product Owner:** Julián Barney Jaimes Rincón

</div>

---

## 📑 Índice

1. [Contexto del Negocio y Problemática](#-1-contexto-del-negocio-y-problemática)
2. [Vistas de la Aplicación](#-2-vistas-de-la-aplicación)
3. [Alcance y Objetivo del Producto](#-3-alcance-y-objetivo-del-producto)
4. [Constitución SDD (Puerta 0) y Stack Tecnológico](#-4-constitución-sdd-puerta-0-y-stack-tecnológico)
5. [Roles, Permisos y Usuarios de Prueba](#-5-roles-permisos-y-usuarios-de-prueba)
6. [Estructura del Proyecto y Explicación Archivo por Archivo](#-6-estructura-del-proyecto-y-explicación-archivo-por-archivo)
7. [Modelo Entidad-Relación (MER) y Flujo Clínico](#-7-modelo-entidad-relación-mer-y-flujo-clínico)
8. [Metodología Scrum + SDD y Cronograma](#-8-metodología-scrum--sdd-y-cronograma)
9. [Cómo Ejecutar el Proyecto (Local y en la Nube)](#-9-cómo-ejecutar-el-proyecto-local-y-en-la-nube)

---

## 🏥 1. Contexto del Negocio y Problemática

**PetSalud** es una aplicación web empresarial en Java para digitalizar la operación clínica, de citas, de farmacia y de caja de la **Clínica Veterinaria PetSalud S.A.S.** (3 consultorios, 4 médicos veterinarios, farmacia veterinaria y recepción con un promedio de 60 mascotas atendidas al día).

| Etapa | Cómo se hacía antes | Falla que resuelve PetSalud |
|---|---|---|
| **1. Agendamiento / Urgencia** | Citas por WhatsApp anotadas en agenda de papel. | Evita cruces de horario y registra quién solicitó el servicio (`CIT-####`). |
| **2. Llegada y recepción** | Búsqueda manual de carpetas físicas en archivador. | Identificación inmediata por código único de mascota (`MAS-####`). |
| **3. Consulta clínica** | Historia escrita a mano sin visibilidad entre colegas. | Registro centralizado de peso, temperatura, anamnesis, diagnóstico y tratamiento (`CON-####`). |
| **4. Vacunación** | Carné de cartón fácil de perder. | Trazabilidad de vacunas aplicadas, lote y fecha de próxima dosis. |
| **5. Fórmula y farmacia** | Inventario en hoja de cálculo desactualizado. | Control de stock mínimo, alertas de vencimiento (`MED-####`) y despacho controlado. |
| **6. Cobro** | Cálculo manual en caja. | Consolidación automática del valor de consulta, vacunas y medicamentos. |

---

## 🖼️ 2. Vistas de la Aplicación

### Landing Pública (`/`) — Identidad "En una sola placa"
Portada editorial con acceso por rol, placa digital interactiva de ejemplo (`MAS-0001`), cifras reales consultadas desde la base de datos y modo claro/oscuro.

<div align="center">
  <img src="docs/images/01-landing.png" alt="Landing pública de PetSalud" width="90%" />
</div>

### Inicio de Sesión (`/login`) — Control de Acceso con `HttpSession` + `BCrypt`
Autenticación sin Spring Security mediante `LoginController`, validación de cuentas activas (`SDD-05`), datos curiosos veterinarios y accesos rápidos de prueba por rol.

<div align="center">
  <img src="docs/images/02-login.png" alt="Pantalla de inicio de sesión de PetSalud" width="90%" />
</div>

### Portal del Propietario (`/propietario/mascotas`) — Placas y Código `MAS-####`
Registro de mascotas con validación de peso (> 0) y generación automática de placa digital con especie, raza, sexo, edad y código único.

<div align="center">
  <img src="docs/images/03-mascotas.png" alt="Portal de mis mascotas en PetSalud" width="90%" />
</div>

### Panel de Veterinaria (`/veterinario/consultas`) — Atención de Consultas y Citas
Visualización de pacientes pasados por recepción (`EN_ATENCION`), citas programadas y registro de diagnóstico y tratamiento para marcar la consulta como atendida.

<div align="center">
  <img src="docs/images/04-citas-vet.png" alt="Panel de consultas pendientes para veterinario" width="90%" />
</div>

### Inventario de Farmacia (`/farmacia/medicamentos`) — Stock y Alertas de Vencimiento
Gestión de medicamentos, vacunas e insumos con asignación automática de código `MED-####`, barras visuales de stock mínimo y alertas de vencimiento próximo (≤ 30 días).

<div align="center">
  <img src="docs/images/05-farmacia.png" alt="Inventario de farmacia y alertas en PetSalud" width="90%" />
</div>

---

## 🎯 3. Alcance y Objetivo del Producto

> **Product Goal:** *«Que ninguna atención veterinaria pierda su trazabilidad: toda cita, consulta, vacuna, fórmula, entrega de medicamentos y cobro queda persistido en MySQL en la nube mediante JPA por el rol autorizado, ligado a la ficha clínica única de cada mascota identificada con código QR y exportable en Excel, PDF y Word.»*

| Incluido en el proyecto | Excluido (no-objetivos) |
|---|---|
| Registro de propietarios, login, cambio de clave y control de acceso de 5 roles. | Notificaciones automáticas por SMS o WhatsApp. |
| Registro de mascotas (`MAS-####`), agenda de citas (`CIT-####`) y paso a consulta (`CON-####`). | Pasarela de pagos en línea (el cobro se registra en caja). |
| Atención clínica, formulación, vacunación y control de farmacia con alertas. | Facturación electrónica ante la DIAN. |
| Preparación para exportación Office/PDF y QR (Apache POI, OpenPDF, ZXing). | Hospitalización, cirugías, laboratorio clínico y app móvil nativa. |

*Todos los datos semilla cumplen la **Ley 1581 de 2012** usando registros ficticios de prueba.*

---

## 🏛️ 4. Constitución SDD (Puerta 0) y Stack Tecnológico

| Regla arquitectónica | Decisión implementada | Restricción (Prohibido) |
|---|---|---|
| **Lenguaje y Framework** | **Java 21** + **Spring Boot 3.4.0** MVC (`@Controller`, `@GetMapping`, `@PostMapping`, patrón PRG). | Servlets manuales (`HttpServlet`) y `web.xml`. |
| **Motor de Vistas** | **Thymeleaf** (`templates/*.html` + `fragments/base.html`) + Bootstrap 5.3 + Bootstrap Icons *(migrado desde JSP/JSPF en v1.1)*. | Scriptlets `<% %>` o lógica de negocio en la vista. |
| **Capa de Negocio** | Los `@Controller` invocan directamente a los `JpaRepository` con `@Transactional`. | Paquete `service` o anotaciones `@Service`. |
| **Seguridad** | `HttpSession` + contraseñas cifradas con **jBCrypt** + `AuthInterceptor` (`HandlerInterceptor`). | Spring Security. |
| **Comunicación** | Formularios HTML, vistas Thymeleaf y descargas binarias (`ResponseEntity<byte[]>`). | `@RestController` y endpoints JSON/REST. |
| **Base de Datos** | **MySQL 8** local o en la nube (**TiDB Cloud / Railway / Aiven**) con `spring.jpa.hibernate.ddl-auto=validate`. | Clever Cloud, H2 y MongoDB. |

**Dependencias declaradas en `pom.xml`:** `spring-boot-starter-web`, `spring-boot-starter-data-jpa`, `spring-boot-starter-thymeleaf`, `mysql-connector-j`, `jbcrypt:0.4`, `poi-ooxml:5.3.0`, `openpdf:2.0.3`, `zxing:3.5.3` (`core` + `javase`).

---

## 🔐 5. Roles, Permisos y Usuarios de Prueba

La autorización se valida en cada petición mediante `AuthInterceptor` y `Permisos.java`. Cualquier ruta no autorizada redirige a `/acceso-denegado` y cualquier petición sin sesión redirige a `/login`.

### Matriz de Permisos por Ruta

| Ruta | `ADMIN` | `RECEPCIONISTA` | `VETERINARIO` | `AUXILIAR_FARMACIA` | `PROPIETARIO` |
|---|:---:|:---:|:---:|:---:|:---:|
| `/`, `/login`, `/registro` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `/inicio`, `/perfil`, `/perfil/clave`, `/logout` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `/admin/usuarios/**`, `/admin/dashboard` | ✅ | — | — | — | — |
| `/farmacia/medicamentos/**`, `/farmacia/alertas` | ✅ | — | — | ✅ | — |
| `/farmacia/entregas/**` | — | — | — | ✅ | — |
| `/propietario/mascotas`, `/propietario/citas/**` | — | — | — | — | ✅ |
| `/recepcion/mascotas`, `/recepcion/citas/**`, `/recepcion/llegadas`, `/recepcion/caja` | — | ✅ | — | — | — |
| `/veterinario/consultas/**`, `/veterinario/agenda` | — | — | ✅ | — | — |
| `/reportes/**`, `/consultas/*/formula/pdf`, `/mascotas/**`, `/qr/**` | Según rol | Según rol | Según rol | Según rol | Solo propias |

### Credenciales de Prueba (`sql/data.sql`)

| Rol | Usuario | Correo | Contraseña | Estado |
|---|---|---|---|---|
| `ADMIN` | Carlos Andrés Mendoza | `admin@petsalud.com` | `PetSalud2026` | Activo |
| `RECEPCIONISTA` | Sofía Valentina Rincón | `recepcion@petsalud.com` | `PetSalud2026` | Activo |
| `VETERINARIO` | Dra. Ana María Gómez (`TP-12345`) | `vet@petsalud.com` | `PetSalud2026` | Activo |
| `VETERINARIO` | Dr. Julián David Herrera (`TP-67890`) | `vet2@petsalud.com` | `PetSalud2026` | Activo |
| `AUXILIAR_FARMACIA` | Camila Andrea Torres | `farmacia@petsalud.com` | `PetSalud2026` | Activo |
| `AUXILIAR_FARMACIA` | Paula Andrea Rey | `paula.inactiva@petsalud.com` | `Paula2026` | **Inactivo** *(prueba SDD-05)* |
| `PROPIETARIO` | Laura Camila Suárez | `laura@mail.com` | `Laura2026` | Activo *(dueña de `MAS-0001` y `MAS-0002`)* |

---

## 📁 6. Estructura del Proyecto y Explicación Archivo por Archivo

```text
petsalud/
├── pom.xml                                  # Descriptor Maven: Java 21, Spring Boot 3.4.0, Thymeleaf, JPA, MySQL, jBCrypt, POI, OpenPDF, ZXing
├── Dockerfile                               # Imagen multi-etapa (Maven + Eclipse Temurin 21 JRE) para despliegue en Render
├── render.yaml                              # Blueprint de Render (servicio web Docker, plan Free, perfil prod)
├── .dockerignore                            # Excluye target/, .git/ y archivos IDE al construir la imagen Docker
├── .gitignore                               # Ignora target/, .settings/, .classpath, .project, *.log, .idea/ y .vscode/
├── DESPLIEGUE.md                            # Guía paso a paso para desplegar gratis en TiDB Cloud + Render
├── LEEME_CAMBIOS.md                         # Bitácora técnica de la migración JSP → Thymeleaf y landing cinematográfica
├── README_SPRINT1.md                        # Resumen del Sprint 1 (SDD-01 a SDD-10) y usuarios semilla
├── tasks.md                                 # Tablero trazable de tareas T-01 a T-11 del Sprint 1
├── docs/images/                             # Imágenes del README (logos UTS y capturas de la aplicación)
├── sql/
│   ├── schema.sql                           # DDL completo de las 8 tablas en MySQL 8 (charset utf8mb4)
│   ├── data.sql                             # Datos semilla ficticios: 5 roles, 7 usuarios, 7 ítems farmacia, 2 mascotas
│   └── nube_petsalud_completo.sql           # Script unificado (schema + data) listo para importar en TiDB Cloud
└── src/main/
    ├── java/com/petsalud/
    │   ├── PetSaludApplication.java         # Clase principal (@SpringBootApplication) que arranca la aplicación
    │   ├── config/
    │   │   ├── ManejadorErrores.java        # @ControllerAdvice para capturar excepciones y mostrar error.html amigable
    │   │   ├── PlantillaAdvice.java         # Expone rolNombre a todas las vistas Thymeleaf
    │   │   └── WebMvcConfig.java            # Registra AuthInterceptor y excluye rutas públicas y recursos estáticos
    │   ├── controller/
    │   │   ├── HomeController.java          # Rutas /, /inicio (métricas por rol) y /acceso-denegado
    │   │   ├── LoginController.java         # Autenticación (/login, /logout) verificando BCrypt y estado activo
    │   │   ├── RegistroController.java      # Registro público (/registro) para nuevos propietarios (SDD-01 / SDD-02)
    │   │   ├── PerfilController.java        # Edición de datos personales (/perfil) y cambio de contraseña (/perfil/clave)
    │   │   ├── AdminUsuarioController.java  # CRUD de usuarios (/admin/usuarios), roles y tarjeta profesional obligatoria
    │   │   ├── MascotaController.java       # Registro y listado de mascotas (/propietario/mascotas, /recepcion/mascotas) con MAS-####
    │   │   ├── CitaConsultaController.java  # Flujo de citas y consultas (/propietario/citas, /recepcion/citas, /veterinario/consultas)
    │   │   └── FarmaciaController.java      # CRUD inventario (/farmacia/medicamentos) con SKU MED-#### y alertas (/farmacia/alertas)
    │   ├── model/
    │   │   ├── Rol.java                     # Entidad JPA tabla roles
    │   │   ├── Usuario.java                 # Entidad JPA tabla usuarios (incluye password_hash y tarjeta_profesional)
    │   │   ├── Mascota.java                 # Entidad JPA tabla mascotas (código MAS-####, especie, peso)
    │   │   ├── Cita.java                    # Entidad JPA tabla citas (código CIT-####, franja, veterinario, estado)
    │   │   ├── Consulta.java                # Entidad JPA tabla consultas (código CON-####, signos, diagnóstico, estado, pago)
    │   │   ├── Vacuna.java                  # Entidad JPA tabla vacunas_aplicadas (lote, aplicación, próxima dosis)
    │   │   ├── Medicamento.java             # Entidad JPA tabla medicamentos (SKU MED-####, stock, helpers bajoMinimo/proximoAVencer)
    │   │   ├── DetalleFormula.java          # Entidad JPA tabla detalles_formula (cantidad, dosis, subtotal, entregado)
    │   │   └── enums/
    │   │       ├── Especie.java             # PERRO, GATO, AVE, ROEDOR, OTRO
    │   │       ├── Sexo.java                # MACHO, HEMBRA
    │   │       ├── TipoCita.java            # CONSULTA_GENERAL, VACUNACION, CONTROL
    │   │       ├── EstadoCita.java          # PENDIENTE, CONFIRMADA, CANCELADA, ATENDIDA
    │   │       ├── TipoAtencion.java        # CONSULTA_GENERAL, VACUNACION, CONTROL, URGENCIA
    │   │       ├── EstadoConsulta.java      # EN_ATENCION, PENDIENTE_ENTREGA, PENDIENTE_PAGO, PAGADA
    │   │       ├── MetodoPago.java          # EFECTIVO, TARJETA, TRANSFERENCIA
    │   │       └── TipoMedicamento.java     # MEDICAMENTO, VACUNA, INSUMO
    │   ├── repository/
    │   │   ├── RolRepository.java           # Consultas JPA sobre roles
    │   │   ├── UsuarioRepository.java       # Búsqueda por correo/documento y listado de activos por rol
    │   │   ├── MascotaRepository.java       # Listado por propietario, búsqueda por código MAS-####
    │   │   ├── CitaRepository.java          # Citas por propietario, veterinario, estado y conteo para CIT-####
    │   │   ├── ConsultaRepository.java      # Consultas pendientes por veterinario y verificación de cita asociada
    │   │   └── MedicamentoRepository.java   # Inventario ordenado y JPQL de alertas (stock bajo o vencimiento ≤ 30 días)
    │   ├── security/
    │   │   ├── AuthInterceptor.java         # HandlerInterceptor que valida sesión activa, usuario habilitado y permisos por URI
    │   │   └── Permisos.java                # Matriz centralizada de permisos por rol y nombres amigables
    │   └── util/
    │       └── Validaciones.java            # Normalización de textos y validación de política de contraseña, teléfonos y documentos
    └── resources/
        ├── application.properties           # Configuración local por defecto (puerto 8080, UTF-8, MySQL localhost/XAMPP)
        ├── application-prod.properties      # Perfil nube (Render + TiDB Cloud usando variables DB_URL, DB_USER, DB_PASSWORD)
        ├── static/
        │   ├── css/petsalud.css             # Hoja de estilos principal de la aplicación (tema claro/oscuro, sidebar, tablas, placas 3D)
        │   ├── css/landing.css              # Estilos de la landing page pública (portada, carrusel, placa 3D, galería horizontal)
        │   ├── js/petsalud.js               # Interacciones de app (reloj, cambio de tema, validación de formularios, filtros, diálogos)
        │   ├── js/landing.js                # Lógica interactiva de la landing (pestañas de roles, diseñador de placa, guía y FAQ)
        │   ├── js/landing-cine.js           # Animaciones de scroll con GSAP + ScrollTrigger + Lenis
        │   └── images/                      # favicon.svg y carpeta mascotas/ con 15 fotografías usadas en la landing
        └── templates/
            ├── fragments/
            │   ├── base.html                # Fragmentos Thymeleaf reutilizables: cabecera, menu lateral, alertas y pie/scripts
            │   └── form-mascota.html        # Fragmento compartido del formulario de creación de mascotas
            ├── bienvenida.html              # Landing pública (/)
            ├── login.html                   # Formulario de inicio de sesión (/login)
            ├── registro.html                # Registro de propietarios (/registro)
            ├── inicio.html                  # Dashboard inicial adaptado según el rol del usuario (/inicio)
            ├── perfil.html                  # Edición de datos del usuario autenticado (/perfil)
            ├── cambiar-clave.html           # Cambio de contraseña verificando clave actual (/perfil/clave)
            ├── acceso-denegado.html         # Página informativa cuando el rol no tiene permiso sobre la ruta
            ├── error.html                   # Página amigable para errores HTTP (404 / 500)
            ├── admin/usuarios.html          # Gestión CRUD de usuarios y asignación de roles (/admin/usuarios)
            ├── farmacia/medicamentos.html   # Gestión de inventario farmacéutico (/farmacia/medicamentos)
            ├── farmacia/alertas.html        # Panel de medicamentos bajo mínimo o próximos a vencer (/farmacia/alertas)
            ├── propietario/mascotas.html    # Mis mascotas con visualización en placas (/propietario/mascotas)
            ├── propietario/citas.html       # Agendamiento y cancelación de citas del propietario (/propietario/citas)
            ├── recepcion/mascotas.html      # Registro de mascotas asignadas a un propietario (/recepcion/mascotas)
            ├── recepcion/citas.html         # Gestión de citas en recepción y paso a veterinaria (/recepcion/citas)
            └── veterinario/consultas.html   # Consultas pendientes por atender, diagnóstico y cierre (/veterinario/consultas)
```

---

## 🗄️ 7. Modelo Entidad-Relación (MER) y Flujo Clínico

La base de datos `petsalud` está compuesta por **8 tablas** relacionadas con integridad referencial (`InnoDB`, `utf8mb4_unicode_ci`):

1. `roles` (1:N con `usuarios`)
2. `usuarios` (1:N con `mascotas`, `citas`, `consultas`, `vacunas_aplicadas`)
3. `mascotas` (código único `MAS-####`, peso > 0)
4. `citas` (código único `CIT-####`, estados `PENDIENTE` → `CONFIRMADA` → `ATENDIDA` / `CANCELADA`)
5. `consultas` (código único `CON-####`, estados `EN_ATENCION` → `PENDIENTE_ENTREGA` → `PENDIENTE_PAGO` → `PAGADA`)
6. `medicamentos` (código `MED-####`, tipos `MEDICAMENTO`, `VACUNA`, `INSUMO`)
7. `vacunas_aplicadas` (lote, fecha de aplicación y próxima dosis)
8. `detalles_formula` (ítems formulados por consulta con dosis y control de entrega)

```mermaid
flowchart LR
    A["Propietario o Recepción<br/>Agenda Cita (PENDIENTE)"] -->|"Recepción pasa paciente"| B["Consulta Abierta<br/>(EN_ATENCION · CON-####)"]
    B -->|"Veterinario registra<br/>diagnóstico y tratamiento"| C["Consulta Atendida<br/>(PENDIENTE_PAGO / Cita ATENDIDA)"]
```

---

## 📅 8. Metodología Scrum + SDD y Cronograma

El proyecto sigue **Scrum** en tres sprints semanales (del **16 de noviembre al 4 de diciembre de 2026**) bajo el enfoque **Spec-Driven Development (SDD)** *spec-anchored*: toda historia cuenta con especificación **EARS** y criterios binarios **Given/When/Then** revisados mediante validación cruzada entre ambos desarrolladores y aprobación del Product Owner.

| Sprint | Fechas | Enfoque Principal | Historias |
|---|---|---|---|
| **Preparación** | 13 al 15 nov 2026 | Infraestructura MySQL en la nube, Spring Boot, plantillas base, `data.sql` y tablero Scrum. | — |
| **Sprint 1** | 16 al 20 nov 2026 | Acceso seguro (BCrypt + `HttpSession`), bloqueo de inactivos, `AuthInterceptor`, usuarios, farmacia/alertas y mascotas. | `SDD-01` a `SDD-10` |
| **Sprint 2** | 23 al 27 nov 2026 | Flujo clínico: carné QR, agendamiento de citas, recepción, consulta veterinaria, vacunas, entregas y cobro. | `SDD-11` a `SDD-20` |
| **Sprint 3** | 30 nov al 4 dic 2026 | Reportes Excel/PDF/Word, dashboard JPQL, ficha clínica por QR, seguridad SQL y release final. | `SDD-21` a `SDD-30` |

---

## 🚀 9. Cómo Ejecutar el Proyecto (Local y en la Nube)

### Ejecución Local (XAMPP / MySQL 8 + Java 21)

1. **Crear la base de datos:**
   - Inicia **MySQL** en XAMPP (puerto `3306`).
   - En phpMyAdmin o consola MySQL, ejecuta [`sql/schema.sql`](sql/schema.sql) y luego [`sql/data.sql`](sql/data.sql) (o directamente [`sql/nube_petsalud_completo.sql`](sql/nube_petsalud_completo.sql)).
2. **Verificar conexión en `src/main/resources/application.properties`:**
   Por defecto apunta a `jdbc:mysql://localhost:3306/petsalud` con usuario `root` y contraseña vacía.
3. **Compilar y ejecutar:**
   ```bash
   mvn spring-boot:run
   ```
   O desde **Spring Tool Suite / IntelliJ IDEA / VS Code** ejecutando `PetSaludApplication.java`.
4. **Abrir en el navegador:**
   - Landing pública: `http://localhost:8080/`
   - Inicio de sesión: `http://localhost:8080/login`

### Despliegue en la Nube (Render + TiDB Cloud)

El proyecto ya incluye [`Dockerfile`](Dockerfile), [`render.yaml`](render.yaml) y [`application-prod.properties`](src/main/resources/application-prod.properties) configurados para operar con 512 MB de RAM en el plan gratuito de Render.  
Consulta la guía completa paso a paso en **[`DESPLIEGUE.md`](DESPLIEGUE.md)** (configurando las variables `DB_URL`, `DB_USER` y `DB_PASSWORD`).

---

<div align="center">

**Clínica Veterinaria PetSalud S.A.S.** · Proyecto Académico UTS (Bucaramanga, Santander)  
*Desarrollado por Juan David Silva y David Cacua · 2026*

</div>
