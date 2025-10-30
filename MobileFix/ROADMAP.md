# 🗺️ ROADMAP - MobileFix Project

> **Sistema de Trazabilidad del Proyecto**
> Este archivo es la memoria viva del proyecto. Actualízalo después de cada sesión de trabajo.

---

## 🎯 FILOSOFÍA DE TRABAJO

### Principios Fundamentales

Este proyecto se desarrolla con una filosofía de **"Hacer y Aprender al Mismo Tiempo"**. Esto significa:

**🎓 Aprendizaje Continuo**
- Implementar conceptos mientras los aprendemos
- Documentar cada concepto nuevo en "Conceptos Aprendidos"
- No tener miedo de preguntar o buscar referencias
- Entender el "por qué" detrás de cada decisión técnica

**📐 Principios de Diseño (OBLIGATORIOS)**

1. **SOLID** - Escribir código mantenible y extensible
   - **S (Single Responsibility)**: Cada clase tiene UNA sola razón para cambiar
   - **O (Open/Closed)**: Abierto a extensión, cerrado a modificación
   - **L (Liskov Substitution)**: Subclases deben ser sustituibles por sus clases base
   - **I (Interface Segregation)**: Interfaces pequeñas y específicas
   - **D (Dependency Inversion)**: Depender de abstracciones, no de implementaciones concretas

2. **DRY (Don't Repeat Yourself)** - No duplicar código
   - Si un código se repite, extraerlo a un método privado o utility
   - Validaciones centralizadas
   - Lógica común en clases base o helpers

3. **KISS (Keep It Simple, Stupid)** - Mantener simple
   - NO hacer over-engineering
   - Soluciones simples sobre soluciones complejas
   - Si algo se puede hacer en 5 líneas vs 50, usar 5 
   - Código auto-explicativo (que no necesite muchos comentarios)

**✍️ Convenciones de Código (OBLIGATORIAS)**

- **TODO en inglés**: clases, métodos, variables, endpoints, vistas, comentarios
- **Nombres descriptivos**: `findOrdersByUser()` NO `getOrders()`
- **ResponseEntity**: TODOS los controllers REST deben usar ResponseEntity
- **Validaciones**: Usar @Valid y anotaciones de validación
- **Manejo de errores**: GlobalExceptionHandler centralizado
- **Formato**: Código bien indentado y formateado

**📝 Disciplina de Commits (OBLIGATORIO)**

- **Conventional Commits** en TODOS los commits
- Formato: `<type>(<scope>): <description> #<work-item-id>`
- Types permitidos:
  - `feat:` - Nueva funcionalidad
  - `fix:` - Corrección de bugs
  - `test:` - Agregar o modificar tests
  - `docs:` - Documentación
  - `refactor:` - Refactoring (sin cambiar funcionalidad)
  - `chore:` - Tareas de mantenimiento
  - `style:` - Cambios de formato (no afectan lógica)

**Ejemplos de buenos commits:**
```
feat(order): add endpoint for creating repair orders #6903
fix(security): resolve authentication redirect issue #6903
test(service): add OrderService unit tests #6903
docs(readme): update setup instructions #6903
refactor(mapper): simplify DTO mapping logic #6903
```

**🎯 Trazabilidad (OBLIGATORIO)**

- **Azure Boards**: Crear Work Items para cada feature/tarea grande
- **Enlazar commits**: Cada commit debe referenciar su Work Item (#6903)
- **Pull Requests**: Enlazar PRs con Work Items
- **Mantener actualizado**: Work Items reflejan estado real del proyecto

**🧪 Calidad de Código**

- **Tests primero**: No pasar a nueva fase sin tests de la anterior
- **Cobertura mínima**: 80% en servicios (lógica de negocio)
- **Tests legibles**: Nombres descriptivos que explican el escenario
- **No comentar tests fallidos**: Si falla, arreglarlo o eliminarlo

**📖 Legibilidad y Mantenibilidad**

- **Código que se explica solo**: Preferir nombres claros sobre comentarios
- **Comentarios útiles**: Solo cuando el "por qué" no es obvio
- **Evitar "magic numbers"**: Usar constantes con nombres descriptivos
- **Métodos pequeños**: Máximo 20-30 líneas por método
- **Clases cohesivas**: Máximo 200-300 líneas por clase

**🚫 Qué EVITAR**

- Lógica de negocio en controllers (controllers = routing + validación)
- Entities expuestas directamente en API (usar DTOs)
- Passwords sin encriptar (SIEMPRE BCrypt)
- Código duplicado (aplicar DRY)
- Nombres en español
- Commits sin mensaje claro o sin Work Item
- Código comentado (eliminarlo, para eso existe Git)
- Exceso de abstracción (KISS)

---

## 📊 ESTADO GENERAL

| Métrica | Valor |
|---------|-------|
| **Progreso Global** | 0% (Setup inicial) |
| **Fase Actual** | FASE 0 - Setup Inicial |
| **Última Actualización** | 2025-10-29 |
| **Tiempo Estimado Restante** | 12-14 días |
| **Branch Actual** | `feature/6903-MobileFix-JuanCamilo` |

---

## 🎯 CONFIGURACIÓN INICIAL ACORDADA

### Decisiones Técnicas Tomadas

| Decisión | Opción Elegida | Razón |
|----------|----------------|-------|
| **Build Tool** | Maven | Más tradicional, ampliamente documentado |
| **Java Version** | 21 | Requerimiento del proyecto |
| **Motor de Vistas** | Thymeleaf | Más moderno que JSP, mejor integración |
| **DTOs** | Sí (separados) | Mejores prácticas, seguridad, flexibilidad |
| **Mapper** | MapStruct | Mapeo automático, reduce boilerplate |
| **Documentación API** | Swagger/OpenAPI | Estándar de industria |
| **Tests** | Unitarios + Integración | Cobertura completa |

### Tecnologías y Versiones

- **Spring Boot**: 3.x (latest)
- **Java**: 21
- **H2 Database**: in-memory + file mode
- **Thymeleaf**: Motor de templates
- **MapStruct**: 1.5.5.Final
- **Springdoc OpenAPI**: 2.3.0
- **Lombok**: Para reducir boilerplate

---

## 📁 ESTRUCTURA DE CARPETAS ACORDADA

```
src/main/java/com/mobilefix/
├── config/                  → Configuraciones (Security, OpenAPI, CORS, etc.)
├── controller/              → REST Controllers (@RestController)
│   ├── OrderController.java
│   ├── DeviceController.java
│   └── UserController.java
├── dto/                     → Data Transfer Objects
│   ├── request/            → DTOs para recibir datos
│   └── response/           → DTOs para enviar datos
├── entity/                  → Entidades JPA
│   ├── User.java
│   ├── Device.java
│   └── RepairOrder.java
├── enums/                   → Enumeraciones
│   ├── Role.java
│   └── OrderStatus.java
├── exception/               → Manejo de excepciones
│   ├── GlobalExceptionHandler.java
│   ├── ResourceNotFoundException.java
│   └── BusinessException.java
├── mapper/                  → Conversión Entity ↔ DTO (MapStruct)
│   ├── UserMapper.java
│   ├── DeviceMapper.java
│   └── OrderMapper.java
├── repository/              → Interfaces JPA Repository
│   ├── UserRepository.java
│   ├── DeviceRepository.java
│   └── RepairOrderRepository.java
├── security/                → Configuración de seguridad
│   ├── SecurityConfig.java
│   └── CustomUserDetailsService.java
├── service/                 → Interfaces de servicios
│   ├── OrderService.java
│   ├── DeviceService.java
│   └── UserService.java
└── service/impl/            → Implementaciones de servicios
    ├── OrderServiceImpl.java
    ├── DeviceServiceImpl.java
    └── UserServiceImpl.java

src/main/resources/
├── application.properties   → Configuración principal
├── application-dev.properties → Perfil desarrollo
├── application-prod.properties → Perfil producción
├── data.sql                → Datos iniciales
├── schema.sql              → (Opcional) Schema SQL
└── templates/              → Vistas Thymeleaf
    ├── login.html
    ├── dashboard-user.html
    ├── dashboard-tech.html
    └── dashboard-admin.html

src/test/java/com/mobilefix/
├── service/                → Tests de servicios
├── controller/             → Tests de controllers
└── integration/            → Tests de integración
```

---

## ✅ CHECKLIST DETALLADO POR FASES

### FASE 0: Setup Inicial (Día 1 - mañana)

**Proyecto Base**
- [ ] Crear proyecto en start.spring.io con dependencias base
- [ ] Descargar y descomprimir en `Week2-MobileFix/`
- [ ] Verificar estructura generada
- [ ] Agregar dependencias adicionales a pom.xml (MapStruct, Springdoc)
- [ ] Configurar plugin de MapStruct en pom.xml

**Configuración**
- [ ] Crear `application.properties` con configuración H2
- [ ] Crear `application-dev.properties`
- [ ] Configurar H2 console
- [ ] Configurar Thymeleaf properties
- [ ] Crear `.gitignore` apropiado

**Estructura de Carpetas**
- [ ] Crear package `config/`
- [ ] Crear package `controller/`
- [ ] Crear package `dto/request/`
- [ ] Crear package `dto/response/`
- [ ] Crear package `entity/`
- [ ] Crear package `enums/`
- [ ] Crear package `exception/`
- [ ] Crear package `mapper/`
- [ ] Crear package `repository/`
- [ ] Crear package `security/`
- [ ] Crear package `service/`
- [ ] Crear package `service/impl/`
- [ ] Crear carpeta `templates/` en resources

**Primer Commit**
- [ ] Commit inicial: `chore: initial Spring Boot project setup #6903`

---

### FASE 1: Modelos y Base de Datos (Día 1 tarde - Día 2)

**Enumeraciones**
- [ ] Crear `Role.java` (USER, TECH, ADMIN)
- [ ] Crear `OrderStatus.java` (PENDING, IN_PROGRESS, READY, DELIVERED, CANCELED)

**Entidades JPA**
- [ ] Crear `User.java`
  - [ ] Campos: id, username, password, role, fullName, email, enabled
  - [ ] Validaciones: @NotNull, @Email, @Size
  - [ ] Índices: @Column(unique=true) en username
- [ ] Crear `Device.java`
  - [ ] Campos: id, brand, model, serialNumber
  - [ ] Validaciones apropiadas
- [ ] Crear `RepairOrder.java`
  - [ ] Campos: id, customer, device, issueDescription, status, assignedTech, techNotes
  - [ ] Auditoría: createdAt, updatedAt (@CreatedDate, @LastModifiedDate)
  - [ ] Relaciones: @ManyToOne con User y Device
  - [ ] FetchType.LAZY para optimización

**Auditoría**
- [ ] Habilitar JPA Auditing con @EnableJpaAuditing
- [ ] Configurar AuditorAware si es necesario

**Repositories**
- [ ] Crear `UserRepository.java`
  - [ ] Método: findByUsername(String username)
  - [ ] Método: findByRole(Role role)
- [ ] Crear `DeviceRepository.java`
  - [ ] Método: findByBrandAndModel(String brand, String model)
- [ ] Crear `RepairOrderRepository.java`
  - [ ] Método: findByCustomerId(Long customerId)
  - [ ] Método: findByAssignedTechId(Long techId)
  - [ ] Método: findByStatus(OrderStatus status)

**Datos de Prueba**
- [ ] Crear `data.sql` con:
  - [ ] 3 usuarios (user, tech, admin) con passwords encriptados
  - [ ] 5-6 dispositivos de ejemplo
  - [ ] 8-10 órdenes de reparación de ejemplo

**Commits**
- [ ] `feat(entity): add User entity with validations #6903`
- [ ] `feat(entity): add Device entity #6903`
- [ ] `feat(entity): add RepairOrder entity with relationships #6903`
- [ ] `feat(repository): add repositories for all entities #6903`
- [ ] `chore(data): add initial test data #6903`

---

### FASE 2: Seguridad (Día 3)

**Configuración de Security**
- [ ] Crear `SecurityConfig.java`
  - [ ] Configurar HttpSecurity con rutas protegidas
  - [ ] Configurar formLogin para /login
  - [ ] Configurar logout
  - [ ] Habilitar H2 console en desarrollo
  - [ ] Deshabilitar CSRF para APIs (o configurar apropiadamente)
- [ ] Crear `CustomUserDetailsService.java`
  - [ ] Implementar UserDetailsService
  - [ ] Cargar usuario desde UserRepository
- [ ] Configurar `BCryptPasswordEncoder` bean

**Protección de Endpoints**
- [ ] Rutas públicas: /login, /h2-console/**
- [ ] Rutas USER: /api/orders (propias), POST /api/orders
- [ ] Rutas TECH: /api/orders (asignadas), PUT /api/orders/{id}/status
- [ ] Rutas ADMIN: /api/** (todas)

**Testing de Seguridad**
- [ ] Verificar que login funciona
- [ ] Verificar que usuarios sin auth son redirigidos
- [ ] Verificar que roles tienen acceso correcto

**Commits**
- [ ] `feat(security): add Spring Security configuration #6903`
- [ ] `feat(security): implement CustomUserDetailsService #6903`

---

### FASE 3: DTOs y Mappers (Día 4)

**Request DTOs**
- [ ] Crear `CreateOrderRequest.java`
- [ ] Crear `UpdateOrderStatusRequest.java`
- [ ] Crear `CreateDeviceRequest.java`
- [ ] Crear `CreateUserRequest.java`
- [ ] Agregar validaciones @Valid en todos los DTOs

**Response DTOs**
- [ ] Crear `UserResponse.java`
- [ ] Crear `DeviceResponse.java`
- [ ] Crear `RepairOrderResponse.java`
- [ ] Crear `ErrorResponse.java` (para errores)

**Mappers (MapStruct)**
- [ ] Crear `UserMapper.java`
- [ ] Crear `DeviceMapper.java`
- [ ] Crear `OrderMapper.java`
- [ ] Configurar @Mapper(componentModel = "spring")

**Commits**
- [ ] `feat(dto): add request and response DTOs #6903`
- [ ] `feat(mapper): add MapStruct mappers #6903`

---

### FASE 4: Servicios - Lógica de Negocio (Día 5-6)

**OrderService**
- [ ] Crear interfaz `OrderService.java`
- [ ] Crear `OrderServiceImpl.java`
- [ ] Método: `createOrder(CreateOrderRequest request, User customer)`
  - [ ] Validar que device existe
  - [ ] Validar issueDescription >= 10 caracteres
  - [ ] Crear orden con status PENDING
  - [ ] Retornar OrderResponse
- [ ] Método: `assignTech(Long orderId, Long techId, User admin)`
  - [ ] Validar que solo ADMIN puede asignar
  - [ ] Validar que tech tiene role TECH
  - [ ] Validar que orden existe
  - [ ] Actualizar assignedTech
- [ ] Método: `changeStatus(Long orderId, UpdateOrderStatusRequest request, User user)`
  - [ ] Validar transiciones válidas de estado
  - [ ] Validar permisos (TECH solo asignadas, ADMIN todas)
  - [ ] Actualizar status y techNotes
- [ ] Método: `deleteOrder(Long orderId, User user)`
  - [ ] USER: solo propias y PENDING
  - [ ] ADMIN: cualquiera
  - [ ] Lanzar excepción si no cumple reglas
- [ ] Método: `findOrdersByUser(User user, Pageable pageable)`
  - [ ] USER: solo propias
  - [ ] TECH: solo asignadas
  - [ ] ADMIN: todas

**DeviceService**
- [ ] Crear interfaz `DeviceService.java`
- [ ] Crear `DeviceServiceImpl.java`
- [ ] CRUD básico: create, update, delete, findAll, findById
- [ ] Validaciones de campos obligatorios

**UserService**
- [ ] Crear interfaz `UserService.java`
- [ ] Crear `UserServiceImpl.java`
- [ ] Método: `createUser(CreateUserRequest request)`
  - [ ] Validar username único
  - [ ] Encriptar password
  - [ ] Guardar usuario
- [ ] Método: `findAllUsers()`
- [ ] Método: `findUsersByRole(Role role)`

**Manejo de Excepciones**
- [ ] Crear `ResourceNotFoundException.java`
- [ ] Crear `BusinessException.java`
- [ ] Crear `ValidationException.java`
- [ ] Crear `GlobalExceptionHandler.java`
  - [ ] @ExceptionHandler para cada tipo
  - [ ] Retornar ErrorResponse apropiado
  - [ ] Códigos HTTP correctos

**Commits**
- [ ] `feat(service): implement OrderService with business rules #6903`
- [ ] `feat(service): implement DeviceService CRUD #6903`
- [ ] `feat(service): implement UserService #6903`
- [ ] `feat(exception): add global exception handler #6903`

---

### FASE 5: Controllers REST (Día 7-8)

**OrderController**
- [ ] Crear `OrderController.java` (@RestController)
- [ ] `GET /api/orders` → Listar órdenes según rol
  - [ ] Retornar `ResponseEntity<Page<RepairOrderResponse>>`
  - [ ] Soportar paginación y filtros
- [ ] `POST /api/orders` → Crear orden (USER)
  - [ ] Retornar `ResponseEntity<RepairOrderResponse>` con HttpStatus.CREATED
- [ ] `PUT /api/orders/{id}/assign/{techId}` → Asignar técnico (ADMIN)
  - [ ] Retornar `ResponseEntity<RepairOrderResponse>`
- [ ] `PUT /api/orders/{id}/status` → Cambiar estado (TECH/ADMIN)
  - [ ] Retornar `ResponseEntity<RepairOrderResponse>`
- [ ] `DELETE /api/orders/{id}` → Eliminar orden
  - [ ] Retornar `ResponseEntity<Void>` con HttpStatus.NO_CONTENT

**DeviceController**
- [ ] Crear `DeviceController.java`
- [ ] `GET /api/devices` → Listar todos
- [ ] `POST /api/devices` → Crear (ADMIN)
- [ ] `PUT /api/devices/{id}` → Actualizar (ADMIN)
- [ ] `DELETE /api/devices/{id}` → Eliminar (ADMIN)

**UserController**
- [ ] Crear `UserController.java`
- [ ] `GET /api/users` → Listar todos (ADMIN)
- [ ] `POST /api/users` → Crear usuario (ADMIN)
- [ ] `GET /api/users/techs` → Listar solo técnicos (ADMIN)

**Validaciones**
- [ ] Usar @Valid en todos los @RequestBody
- [ ] @PreAuthorize en métodos que requieren roles específicos

**Commits**
- [ ] `feat(controller): add OrderController with all endpoints #6903`
- [ ] `feat(controller): add DeviceController REST API #6903`
- [ ] `feat(controller): add UserController for admin #6903`

---

### FASE 6: Documentación API - Swagger (Día 8)

**Configuración OpenAPI**
- [ ] Crear `OpenAPIConfig.java` en config/
- [ ] Configurar información de la API (título, versión, descripción)
- [ ] Configurar esquema de seguridad si es necesario

**Anotaciones en Controllers**
- [ ] Agregar @Tag en cada controller
- [ ] Agregar @Operation en cada endpoint
- [ ] Agregar @ApiResponse para documentar respuestas
- [ ] Documentar parámetros con @Parameter

**Testing**
- [ ] Verificar que Swagger UI funciona en `/swagger-ui.html`
- [ ] Verificar que la documentación es clara y completa

**Commits**
- [ ] `feat(docs): add Swagger/OpenAPI documentation #6903`

---

### FASE 7: Vistas Thymeleaf (Día 9-10)

**Configuración**
- [ ] Verificar que Thymeleaf está configurado en properties
- [ ] Crear ViewController.java para manejar vistas

**Vistas HTML**
- [ ] Crear `login.html`
  - [ ] Formulario de login con username/password
  - [ ] Manejo de errores de autenticación
- [ ] Crear `dashboard-user.html`
  - [ ] Formulario para crear nueva reparación
  - [ ] Listado de MIS órdenes
  - [ ] Botón cancelar (solo si PENDING)
- [ ] Crear `dashboard-tech.html`
  - [ ] Listado de órdenes asignadas a mí
  - [ ] Formulario para cambiar status
  - [ ] Campo para agregar tech notes
- [ ] Crear `dashboard-admin.html`
  - [ ] Listado de TODAS las órdenes
  - [ ] Formulario para asignar técnico
  - [ ] Sección para gestionar dispositivos (ABM)
  - [ ] Sección para gestionar usuarios (ABM)

**Estilos (Opcional)**
- [ ] Agregar Bootstrap 5 desde CDN
- [ ] Estilos básicos para tablas y formularios
- [ ] Hacer responsive

**Testing Manual**
- [ ] Login con user/tech/admin
- [ ] Verificar que cada rol ve su dashboard correcto
- [ ] Verificar que todas las acciones funcionan

**Commits**
- [ ] `feat(view): add login page #6903`
- [ ] `feat(view): add user dashboard #6903`
- [ ] `feat(view): add tech dashboard #6903`
- [ ] `feat(view): add admin dashboard #6903`

---

### FASE 8: Testing (Día 11-12)

**Tests Unitarios - OrderServiceTest**
- [ ] Test: `createOrder_validRequest_createsOrderWithPendingStatus()`
- [ ] Test: `createOrder_invalidIssueDescription_throwsException()`
- [ ] Test: `createOrder_deviceNotFound_throwsResourceNotFoundException()`
- [ ] Test: `assignTech_adminUser_assignsSuccessfully()`
- [ ] Test: `assignTech_nonAdminUser_throwsAccessDeniedException()`
- [ ] Test: `assignTech_techNotFound_throwsResourceNotFoundException()`
- [ ] Test: `changeStatus_validTransition_updatesStatus()`
- [ ] Test: `changeStatus_invalidTransition_throwsBusinessException()`
- [ ] Test: `deleteOrder_userOwnPending_deletesSuccessfully()`
- [ ] Test: `deleteOrder_userOwnNonPending_throwsException()`
- [ ] Test: `deleteOrder_userNotOwner_throwsException()`
- [ ] Test: `deleteOrder_adminAnyOrder_deletesSuccessfully()`

**Tests Unitarios - DeviceServiceTest**
- [ ] Test: CRUD básico (create, update, delete, findAll, findById)
- [ ] Test: Validaciones de campos

**Tests Unitarios - UserServiceTest**
- [ ] Test: `createUser_validRequest_createsUser()`
- [ ] Test: `createUser_duplicateUsername_throwsException()`
- [ ] Test: `createUser_passwordIsEncrypted()`

**Tests de Integración**
- [ ] `OrderControllerIntegrationTest` con @SpringBootTest
  - [ ] Test full flow: crear orden, asignar tech, cambiar status
- [ ] Test de seguridad: acceso no autorizado retorna 401/403

**Tests de Controllers (Web Layer)**
- [ ] `OrderControllerTest` con @WebMvcTest
  - [ ] Verificar ResponseEntity códigos HTTP
  - [ ] Verificar payloads de respuesta

**Cobertura**
- [ ] Ejecutar coverage report
- [ ] Verificar que servicios tienen >80% cobertura

**Commits**
- [ ] `test(service): add OrderService unit tests #6903`
- [ ] `test(service): add DeviceService and UserService tests #6903`
- [ ] `test(integration): add integration tests #6903`

---

### FASE 9: Documentación y Refinamiento (Día 13)

**README.md**
- [ ] Actualizar README.md con:
  - [ ] Descripción del proyecto
  - [ ] Tecnologías utilizadas
  - [ ] Requisitos (Java 21, Maven)
  - [ ] Cómo ejecutar: `mvn spring-boot:run`
  - [ ] Cómo ejecutar tests: `mvn test`
  - [ ] Usuarios de prueba (user/user123, tech/tech123, admin/admin123)
  - [ ] URLs importantes:
    - [ ] App: http://localhost:8080
    - [ ] H2 Console: http://localhost:8080/h2-console
    - [ ] Swagger: http://localhost:8080/swagger-ui.html
  - [ ] Endpoints principales
  - [ ] Decisiones de diseño

**Azure Boards**
- [ ] Crear Work Items principales:
  - [ ] Setup del Proyecto
  - [ ] Implementación de Entidades y Persistencia
  - [ ] Configuración de Seguridad
  - [ ] Implementación de Servicios
  - [ ] Implementación de API REST
  - [ ] Implementación de Vistas
  - [ ] Testing
  - [ ] Documentación
- [ ] Vincular commits con Work Item IDs

**Limpieza y Refactoring**
- [ ] Eliminar código comentado
- [ ] Verificar convenciones de nombres (todo en inglés)
- [ ] Verificar que todos los commits siguen Conventional Commits
- [ ] Ejecutar formatter de código
- [ ] Revisar imports no utilizados

**Commits**
- [ ] `docs(readme): add comprehensive project documentation #6903`
- [ ] `refactor: code cleanup and formatting #6903`

---

## 📝 LOG DE SESIONES DE TRABAJO

### Sesión 1 - 2025-10-29 (Planeación)

**✅ Completado:**
- Lectura de requerimientos completos
- Definición de roadmap y arquitectura
- Creación de ROADMAP.md, DEPENDENCIES.md, ARCHITECTURE.md
- Decisiones técnicas tomadas (Thymeleaf, DTOs, MapStruct, Swagger)

**⚠️ Problemas encontrados:**
- Ninguno hasta ahora

**🎯 Decisiones tomadas:**
- Usar Thymeleaf en vez de JSP (más moderno)
- Separar DTOs de Entities (mejores prácticas)
- Usar MapStruct para mapeo automático
- Implementar Swagger para documentación
- Tests unitarios + integración

**📍 Próximos pasos para siguiente sesión:**
1. Crear proyecto en start.spring.io con dependencias base
2. Descargar y configurar proyecto
3. Agregar dependencias adicionales
4. Crear estructura de carpetas
5. Empezar FASE 1: Crear enums y entidades

**💡 Notas:**
- El usuario es principiante en Spring Boot, explicar conceptos conforme avanzamos
- Priorizar código limpio, legible, SOLID, DRY, KISS
- No over-engineering, mantener simple
- Todos los nombres en inglés

---

### Sesión 2 - [Fecha] - [Descripción]

**✅ Completado:**
- [Lista de lo completado]

**⚠️ Problemas encontrados:**
- [Problemas y cómo se resolvieron]

**📍 Próximos pasos:**
- [Siguientes tareas]

---

## 🚀 COMANDOS ÚTILES

### Desarrollo
```bash
# Ejecutar aplicación
mvn spring-boot:run

# Ejecutar con perfil específico
mvn spring-boot:run -Dspring-boot.run.profiles=dev

# Ejecutar tests
mvn test

# Ejecutar con coverage
mvn test jacoco:report

# Compilar sin tests
mvn clean install -DskipTests

# Limpiar proyecto
mvn clean
```

### Base de Datos H2
```
URL: jdbc:h2:mem:mobilefixdb
Driver: org.h2.Driver
Username: sa
Password: (vacío)
```

### URLs Importantes
- **Aplicación**: http://localhost:8080
- **H2 Console**: http://localhost:8080/h2-console
- **Swagger UI**: http://localhost:8080/swagger-ui.html
- **API Docs JSON**: http://localhost:8080/v3/api-docs

---

## 👥 USUARIOS DE PRUEBA

| Username | Password | Role | Descripción |
|----------|----------|------|-------------|
| user | user123 | USER | Cliente normal, puede crear órdenes |
| tech | tech123 | TECH | Técnico, puede ver asignadas y cambiar status |
| admin | admin123 | ADMIN | Administrador, acceso total |

---

## 🐛 PENDIENTES Y TODOs

### Bugs Conocidos
- [ ] Ninguno hasta ahora

### Mejoras Futuras (Opcional)
- [ ] Implementar paginación en vistas Thymeleaf
- [ ] Agregar filtros avanzados en listado de órdenes
- [ ] Notificaciones por email al cambiar status
- [ ] Dashboard con estadísticas (órdenes por estado, etc.)
- [ ] Historial de cambios en órdenes (audit log)
- [ ] Upload de imágenes de dispositivos

### Refactorings Planeados
- [ ] Ninguno hasta ahora

---

## 📚 RECURSOS Y REFERENCIAS

- [Spring Boot Documentation](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [Spring Security Reference](https://docs.spring.io/spring-security/reference/)
- [Thymeleaf Documentation](https://www.thymeleaf.org/documentation.html)
- [MapStruct Reference](https://mapstruct.org/documentation/stable/reference/html/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [SOLID Principles](https://en.wikipedia.org/wiki/SOLID)

---

## 🎓 CONCEPTOS APRENDIDOS

*(Ir agregando conceptos nuevos que aprendas durante el desarrollo)*

- **Inyección de Dependencias**: Cómo Spring maneja @Autowired
- **JPA Relationships**: @ManyToOne, FetchType.LAZY
- **Spring Security**: Configuración de roles y permisos
- **DTOs vs Entities**: Por qué y cuándo separarlos
- **MapStruct**: Mapeo automático entre objetos
- **ResponseEntity**: Retornar códigos HTTP apropiados
- [... agregar más conforme avances ...]

---

## 🔍 CÓMO USAR ESTE ROADMAP

**Al iniciar sesión de trabajo:**
1. Lee el "Estado General" para ver dónde estamos
2. Lee el "Log de Sesiones" última entrada para recordar contexto
3. Ve a la fase actual en el checklist
4. Identifica el siguiente checkbox sin marcar
5. Empieza a trabajar en esa tarea

**Durante la sesión:**
- Marca checkboxes conforme completes tareas
- Anota cualquier decisión técnica que tomes
- Anota problemas y cómo los resolviste

**Al terminar sesión:**
1. Actualiza "Estado General" (% progreso, fase actual)
2. Marca última actualización con fecha actual
3. Agrega nueva entrada en "Log de Sesiones"
4. Guarda (git add, commit)
5. Cuando regreses, solo comparte este archivo y sabré todo!

---

**Última actualización**: 2025-10-29
**Mantenido por**: Juan Camilo, relájese cuchito, todo va estar bien
**Work Item**: #6903
