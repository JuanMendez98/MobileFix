# 🏗️ ARCHITECTURE - MobileFix Project

> **Guía de Arquitectura y Patrones**
> Este archivo explica la arquitectura del proyecto, flujo de datos, y decisiones de diseño.

---

## 📐 ARQUITECTURA POR CAPAS (Layered Architecture)

MobileFix sigue una **arquitectura por capas** (layered architecture), que es el estándar en aplicaciones Spring Boot empresariales.

```
┌─────────────────────────────────────────────────────┐
│              PRESENTATION LAYER                      │
│  (Views - Thymeleaf Templates)                       │
│  login.html, dashboard-*.html                        │
└─────────────────────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────┐
│                 WEB LAYER                            │
│  (Controllers - @RestController)                     │
│  OrderController, DeviceController, UserController   │
│  - Routing HTTP requests                             │
│  - Validación de entrada (@Valid)                    │
│  - Retornar ResponseEntity                           │
└─────────────────────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────┐
│                DTO LAYER                             │
│  (Data Transfer Objects)                             │
│  Request DTOs ←→ Mappers ←→ Response DTOs            │
│  - Separar API de modelo de datos interno           │
│  - MapStruct para conversiones                      │
└─────────────────────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────┐
│              SERVICE LAYER                           │
│  (Business Logic - @Service)                         │
│  OrderService, DeviceService, UserService            │
│  - Lógica de negocio                                 │
│  - Validaciones complejas                            │
│  - Transacciones (@Transactional)                    │
│  - Orquestación entre repositorios                   │
└─────────────────────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────┐
│            PERSISTENCE LAYER                         │
│  (Repositories - @Repository)                        │
│  UserRepository, DeviceRepository, RepairOrderRepo   │
│  - Acceso a datos (CRUD)                             │
│  - Queries personalizadas                            │
│  - JPA/Hibernate                                     │
└─────────────────────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────┐
│                 DATABASE                             │
│  H2 (in-memory/file)                                 │
│  Tables: users, devices, repair_orders               │
└─────────────────────────────────────────────────────┘
```

### Capas Transversales (Cross-cutting Concerns)

```
┌─────────────────────────────────────────────────────┐
│              SECURITY LAYER                          │
│  Spring Security - Autenticación y Autorización      │
│  SecurityConfig, CustomUserDetailsService            │
│  - Proteger endpoints por roles                      │
│  - Encriptación de passwords                         │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│           EXCEPTION HANDLING                         │
│  GlobalExceptionHandler (@RestControllerAdvice)      │
│  - Manejo centralizado de errores                    │
│  - Respuestas consistentes                           │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│              CONFIGURATION                           │
│  @Configuration classes                              │
│  SecurityConfig, OpenAPIConfig, etc.                 │
└─────────────────────────────────────────────────────┘
```

---

## 📁 ESTRUCTURA DE PAQUETES DETALLADA

```
src/main/java/com/mobilefix/
│
├── MobileFixApplication.java          → Clase principal (@SpringBootApplication)
│
├── config/                            → Configuraciones
│   ├── SecurityConfig.java            → Configuración de Spring Security
│   ├── OpenAPIConfig.java             → Configuración de Swagger
│   ├── JpaAuditingConfig.java         → Habilitar auditoría JPA
│   └── WebConfig.java                 → Configuración web (CORS, etc.)
│
├── controller/                        → REST Controllers
│   ├── OrderController.java           → /api/orders/** (CRUD de órdenes)
│   ├── DeviceController.java          → /api/devices/** (CRUD de dispositivos)
│   └── UserController.java            → /api/users/** (Gestión de usuarios)
│
├── dto/                               → Data Transfer Objects
│   ├── request/                       → DTOs para recibir datos
│   │   ├── CreateOrderRequest.java    → Crear nueva orden
│   │   ├── UpdateOrderStatusRequest.java → Actualizar status de orden
│   │   ├── CreateDeviceRequest.java   → Crear nuevo dispositivo
│   │   ├── UpdateDeviceRequest.java   → Actualizar dispositivo
│   │   ├── CreateUserRequest.java     → Crear nuevo usuario
│   │   └── LoginRequest.java          → Credenciales de login
│   │
│   └── response/                      → DTOs para enviar datos
│       ├── UserResponse.java          → Datos de usuario (sin password)
│       ├── DeviceResponse.java        → Datos de dispositivo
│       ├── RepairOrderResponse.java   → Datos de orden con relaciones
│       ├── ErrorResponse.java         → Respuesta de error estandarizada
│       └── ValidationErrorResponse.java → Errores de validación
│
├── entity/                            → Entidades JPA
│   ├── User.java                      → Usuario (id, username, password, role, etc.)
│   ├── Device.java                    → Dispositivo (id, brand, model, serial)
│   └── RepairOrder.java               → Orden de reparación (id, customer, device, status, etc.)
│
├── enums/                             → Enumeraciones
│   ├── Role.java                      → USER, TECH, ADMIN
│   └── OrderStatus.java               → PENDING, IN_PROGRESS, READY, DELIVERED, CANCELED
│
├── exception/                         → Excepciones personalizadas
│   ├── GlobalExceptionHandler.java    → @RestControllerAdvice
│   ├── ResourceNotFoundException.java → 404 Not Found
│   ├── BusinessException.java         → Errores de lógica de negocio (400)
│   ├── UnauthorizedException.java     → 401 Unauthorized
│   └── ForbiddenException.java        → 403 Forbidden
│
├── mapper/                            → Conversión Entity ↔ DTO (MapStruct)
│   ├── UserMapper.java                → User ↔ UserResponse
│   ├── DeviceMapper.java              → Device ↔ DeviceResponse
│   └── OrderMapper.java               → RepairOrder ↔ RepairOrderResponse
│
├── repository/                        → Acceso a datos (Spring Data JPA)
│   ├── UserRepository.java            → extends JpaRepository<User, Long>
│   ├── DeviceRepository.java          → extends JpaRepository<Device, Long>
│   └── RepairOrderRepository.java     → extends JpaRepository<RepairOrder, Long>
│
├── security/                          → Seguridad
│   ├── CustomUserDetailsService.java  → Implementa UserDetailsService
│   └── SecurityUtils.java             → Utilidades (ej: obtener usuario actual)
│
├── service/                           → Interfaces de servicios
│   ├── OrderService.java              → Interfaz del servicio de órdenes
│   ├── DeviceService.java             → Interfaz del servicio de dispositivos
│   └── UserService.java               → Interfaz del servicio de usuarios
│
└── service/impl/                      → Implementaciones de servicios
    ├── OrderServiceImpl.java          → Lógica de negocio de órdenes
    ├── DeviceServiceImpl.java         → Lógica de negocio de dispositivos
    └── UserServiceImpl.java           → Lógica de negocio de usuarios
```

```
src/main/resources/
│
├── application.properties             → Configuración principal
├── application-dev.properties         → Perfil de desarrollo
├── application-prod.properties        → Perfil de producción
│
├── data.sql                          → Datos iniciales (usuarios, devices, órdenes)
├── schema.sql                        → (Opcional) Schema SQL explícito
│
├── static/                           → Recursos estáticos
│   ├── css/
│   │   └── styles.css                → Estilos personalizados
│   ├── js/
│   │   └── main.js                   → JavaScript para interactividad
│   └── images/
│       └── logo.png                  → Logo de MobileFix
│
└── templates/                        → Vistas Thymeleaf
    ├── login.html                    → Página de login
    ├── dashboard-user.html           → Dashboard de clientes
    ├── dashboard-tech.html           → Dashboard de técnicos
    ├── dashboard-admin.html          → Dashboard de administradores
    ├── fragments/
    │   ├── header.html               → Header reutilizable
    │   ├── footer.html               → Footer reutilizable
    │   └── navbar.html               → Barra de navegación
    └── error/
        ├── 404.html                  → Página de error 404
        └── 500.html                  → Página de error 500
```

```
src/test/java/com/mobilefix/
│
├── service/                          → Tests unitarios de servicios
│   ├── OrderServiceTest.java         → Tests de OrderServiceImpl
│   ├── DeviceServiceTest.java        → Tests de DeviceServiceImpl
│   └── UserServiceTest.java          → Tests de UserServiceImpl
│
├── controller/                       → Tests de controllers
│   ├── OrderControllerTest.java      → @WebMvcTest tests
│   ├── DeviceControllerTest.java     → Tests de endpoints
│   └── UserControllerTest.java       → Tests de endpoints
│
├── integration/                      → Tests de integración
│   ├── OrderIntegrationTest.java     → @SpringBootTest end-to-end
│   └── SecurityIntegrationTest.java  → Tests de autenticación
│
└── repository/                       → Tests de repositorios
    └── RepairOrderRepositoryTest.java → @DataJpaTest tests
```

---

## 🔄 FLUJO DE DATOS (Data Flow)

### Ejemplo: Crear una orden de reparación (USER)

```
1. Cliente (Browser)
   POST /api/orders
   Body: { "deviceId": 1, "issueDescription": "Screen broken" }
   Header: Authorization (session cookie)

   ▼

2. OrderController (@RestController)
   @PostMapping("/api/orders")
   public ResponseEntity<RepairOrderResponse> createOrder(
       @Valid @RequestBody CreateOrderRequest request,
       Principal principal
   ) {
       // Obtener usuario autenticado
       User customer = userService.findByUsername(principal.getName());

       // Llamar al servicio
       RepairOrderResponse response = orderService.createOrder(request, customer);

       // Retornar con código HTTP 201 CREATED
       return ResponseEntity.status(HttpStatus.CREATED).body(response);
   }

   ▼

3. OrderService (Lógica de Negocio)
   @Override
   public RepairOrderResponse createOrder(CreateOrderRequest request, User customer) {
       // Validar que el dispositivo existe
       Device device = deviceRepository.findById(request.getDeviceId())
           .orElseThrow(() -> new ResourceNotFoundException("Device not found"));

       // Validar que issueDescription >= 10 caracteres (ya validado por @Valid)

       // Crear la orden con status PENDING
       RepairOrder order = RepairOrder.builder()
           .customer(customer)
           .device(device)
           .issueDescription(request.getIssueDescription())
           .status(OrderStatus.PENDING)
           .build();

       // Guardar en BD
       RepairOrder savedOrder = repairOrderRepository.save(order);

       // Convertir Entity a DTO y retornar
       return orderMapper.toResponse(savedOrder);
   }

   ▼

4. RepairOrderRepository (Persistencia)
   extends JpaRepository<RepairOrder, Long>

   save(order) → Hibernate → INSERT INTO repair_orders (...)

   ▼

5. H2 Database
   Guarda la orden en la tabla repair_orders

   ▼

6. OrderMapper (MapStruct)
   @Mapper(componentModel = "spring")
   public interface OrderMapper {
       RepairOrderResponse toResponse(RepairOrder order);
   }

   // MapStruct genera automáticamente:
   RepairOrderResponse response = new RepairOrderResponse();
   response.setId(order.getId());
   response.setCustomerName(order.getCustomer().getFullName());
   response.setDeviceBrand(order.getDevice().getBrand());
   response.setStatus(order.getStatus());
   // etc...

   ▼

7. Retorna al Controller
   ResponseEntity.status(201).body(response)

   ▼

8. Cliente (Browser)
   Recibe:
   Status: 201 Created
   Body: {
     "id": 1,
     "customerName": "Juan Pérez",
     "deviceBrand": "Samsung",
     "deviceModel": "Galaxy S21",
     "issueDescription": "Screen broken",
     "status": "PENDING",
     "createdAt": "2025-10-29T10:30:00"
   }
```

---

## 🛡️ FLUJO DE SEGURIDAD (Security Flow)

### Autenticación

```
1. Usuario ingresa a /login

   ▼

2. Thymeleaf renderiza login.html
   Formulario con username y password

   ▼

3. Usuario envía credenciales
   POST /login
   username=user&password=user123

   ▼

4. Spring Security intercepta
   UsernamePasswordAuthenticationFilter

   ▼

5. CustomUserDetailsService
   @Override
   public UserDetails loadUserByUsername(String username) {
       User user = userRepository.findByUsername(username)
           .orElseThrow(() -> new UsernameNotFoundException("User not found"));

       return org.springframework.security.core.userdetails.User
           .withUsername(user.getUsername())
           .password(user.getPassword()) // Ya está encriptado con BCrypt
           .roles(user.getRole().name())
           .accountLocked(!user.isEnabled())
           .build();
   }

   ▼

6. Spring Security verifica password
   BCryptPasswordEncoder.matches(inputPassword, storedPassword)

   ▼

7. Si es correcto:
   - Crea sesión (JSESSIONID)
   - Guarda Authentication en SecurityContext
   - Redirige según rol:
     - USER → /dashboard-user
     - TECH → /dashboard-tech
     - ADMIN → /dashboard-admin

   Si es incorrecto:
   - Redirige a /login?error
```

### Autorización

```
1. Cliente intenta acceder a endpoint protegido
   GET /api/orders

   ▼

2. Spring Security verifica sesión
   - ¿Tiene JSESSIONID válido?
   - ¿Usuario autenticado?

   Si NO → 401 Unauthorized

   ▼

3. Spring Security verifica roles
   SecurityConfig:
   .requestMatchers("/api/orders/**").hasAnyRole("USER", "TECH", "ADMIN")
   .requestMatchers("/api/devices/**").hasRole("ADMIN")

   Si NO tiene el rol → 403 Forbidden

   ▼

4. Controller ejecuta lógica
   @PreAuthorize("hasRole('USER')") // Opcional, doble verificación
   public ResponseEntity<List<RepairOrderResponse>> getOrders(Principal principal) {
       // Filtrar según rol en el servicio
       return ResponseEntity.ok(orderService.findOrdersByUser(currentUser));
   }
```

---

## 🎯 PATRONES DE DISEÑO APLICADOS

### 1. Dependency Injection (DI)

**Qué es**: Spring inyecta automáticamente las dependencias en lugar de crearlas manualmente.

**Ejemplo**:
```java
@Service
@RequiredArgsConstructor // Lombok: genera constructor con campos final
public class OrderServiceImpl implements OrderService {

    private final RepairOrderRepository orderRepository;
    private final DeviceRepository deviceRepository;
    private final OrderMapper orderMapper;

    // Spring automáticamente inyecta estas dependencias
    // No necesitas hacer: new RepairOrderRepository()
}
```

**Beneficios**:
- Bajo acoplamiento (SOLID - Dependency Inversion)
- Fácil testing (puedes inyectar mocks)
- No hay `new` en todo el código

---

### 2. Repository Pattern

**Qué es**: Abstracción del acceso a datos. No escribes SQL directamente.

**Ejemplo**:
```java
public interface RepairOrderRepository extends JpaRepository<RepairOrder, Long> {

    List<RepairOrder> findByCustomerId(Long customerId);

    List<RepairOrder> findByStatus(OrderStatus status);

    @Query("SELECT o FROM RepairOrder o WHERE o.assignedTech.id = :techId")
    List<RepairOrder> findAssignedToTech(@Param("techId") Long techId);
}
```

**Beneficios**:
- Queries automáticas basadas en nombres de métodos
- No escribes SQL (DRY)
- Fácil cambiar de base de datos

---

### 3. DTO Pattern (Data Transfer Object)

**Qué es**: Separar los objetos que se exponen en la API de las entidades de base de datos.

**Ejemplo**:
```java
// Entity (NO exponer directamente)
@Entity
public class User {
    private Long id;
    private String username;
    private String password; // ¡NUNCA exponer!
    private Role role;
    private String email;
}

// DTO (Exponer en API)
public class UserResponse {
    private Long id;
    private String username;
    // NO incluye password ✅
    private String role;
    private String email;
}
```

**Beneficios**:
- Seguridad (no expones campos sensibles)
- Flexibilidad (API no depende de estructura de BD)
- Versioning (puedes tener UserResponseV1, UserResponseV2)

---

### 4. Service Layer Pattern

**Qué es**: Lógica de negocio separada de controllers y repositorios.

**Ejemplo**:
```java
// ❌ MAL: Lógica en controller
@RestController
public class OrderController {
    @PostMapping("/api/orders")
    public ResponseEntity<?> createOrder(@RequestBody CreateOrderRequest request) {
        // ❌ Lógica de negocio en controller
        Device device = deviceRepository.findById(request.getDeviceId()).orElseThrow(...);
        if (request.getIssueDescription().length() < 10) {
            throw new ValidationException(...);
        }
        RepairOrder order = new RepairOrder();
        order.setDevice(device);
        order.setStatus(OrderStatus.PENDING);
        // ...
        return ResponseEntity.ok(...);
    }
}

// ✅ BIEN: Lógica en service
@RestController
public class OrderController {
    private final OrderService orderService;

    @PostMapping("/api/orders")
    public ResponseEntity<RepairOrderResponse> createOrder(
        @Valid @RequestBody CreateOrderRequest request,
        Principal principal
    ) {
        User customer = getCurrentUser(principal);
        RepairOrderResponse response = orderService.createOrder(request, customer);
        return ResponseEntity.status(HttpStatus.CREATED).body(response);
    }
}

@Service
public class OrderServiceImpl implements OrderService {
    // Toda la lógica de negocio aquí
    public RepairOrderResponse createOrder(CreateOrderRequest request, User customer) {
        // Validaciones complejas
        // Orquestación de múltiples repositorios
        // Lógica de negocio
        // ...
    }
}
```

**Beneficios**:
- Controllers limpios (solo routing)
- Lógica reutilizable
- Fácil de testear

---

### 5. Builder Pattern (con Lombok)

**Qué es**: Construcción fluida de objetos complejos.

**Ejemplo**:
```java
@Entity
@Data
@Builder // Lombok genera el builder
@NoArgsConstructor
@AllArgsConstructor
public class RepairOrder {
    private Long id;
    private User customer;
    private Device device;
    private String issueDescription;
    private OrderStatus status;
}

// Uso:
RepairOrder order = RepairOrder.builder()
    .customer(user)
    .device(device)
    .issueDescription("Screen broken")
    .status(OrderStatus.PENDING)
    .build();
```

**Beneficios**:
- Código más legible
- Objetos inmutables (si usas `@Builder` con `@Value`)
- No necesitas constructores con 10 parámetros

---

### 6. Exception Handling Pattern (Global Exception Handler)

**Qué es**: Manejo centralizado de excepciones.

**Ejemplo**:
```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(ResourceNotFoundException ex) {
        ErrorResponse error = new ErrorResponse(
            HttpStatus.NOT_FOUND.value(),
            ex.getMessage(),
            LocalDateTime.now()
        );
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(error);
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ValidationErrorResponse> handleValidation(
        MethodArgumentNotValidException ex
    ) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(error ->
            errors.put(error.getField(), error.getDefaultMessage())
        );

        ValidationErrorResponse response = new ValidationErrorResponse(
            "Validation failed",
            errors
        );
        return ResponseEntity.badRequest().body(response);
    }
}
```

**Beneficios**:
- Respuestas de error consistentes
- No repetir try-catch en cada controller
- Un solo lugar para manejar errores (DRY)

---

## 📊 MODELO DE DATOS (Entity Relationship)

```
┌─────────────────────────────────┐
│           USER                  │
├─────────────────────────────────┤
│ PK │ id: Long                   │
│    │ username: String (unique)  │
│    │ password: String (BCrypt)  │
│    │ role: Role (enum)          │
│    │ fullName: String           │
│    │ email: String              │
│    │ enabled: Boolean           │
└─────────────────────────────────┘
       │                    │
       │ 1                  │ 1
       │                    │
       │                    │
       │ *                  │ *
       │                    │
       │                    │
┌──────┴──────────────────────────────────────────┐
│              REPAIR_ORDER                       │
├─────────────────────────────────────────────────┤
│ PK │ id: Long                                   │
│ FK │ customer_id: Long → USER(id)               │
│ FK │ device_id: Long → DEVICE(id)               │
│ FK │ assigned_tech_id: Long → USER(id) nullable │
│    │ issueDescription: String                   │
│    │ status: OrderStatus (enum)                 │
│    │ techNotes: String (nullable)               │
│    │ createdAt: Timestamp                       │
│    │ updatedAt: Timestamp                       │
└─────────────────────────────────────────────────┘
                    │
                    │ *
                    │
                    │ 1
                    │
         ┌──────────┴──────────────────┐
         │       DEVICE                │
         ├─────────────────────────────┤
         │ PK │ id: Long               │
         │    │ brand: String          │
         │    │ model: String          │
         │    │ serialNumber: String   │
         └─────────────────────────────┘

ENUMS:
- Role: USER, TECH, ADMIN
- OrderStatus: PENDING, IN_PROGRESS, READY, DELIVERED, CANCELED
```

**Relaciones**:
- **User 1:N RepairOrder (customer)**: Un usuario puede tener muchas órdenes como cliente
- **User 1:N RepairOrder (assignedTech)**: Un técnico puede tener muchas órdenes asignadas
- **Device 1:N RepairOrder**: Un dispositivo puede tener muchas órdenes

---

## 🔐 CONFIGURACIÓN DE SEGURIDAD

### Endpoints Protegidos por Rol

| Endpoint | Método | Roles Permitidos | Descripción |
|----------|--------|------------------|-------------|
| `/login` | GET/POST | Público | Página de login |
| `/h2-console/**` | ALL | Público (solo dev) | H2 Console |
| `/swagger-ui/**` | GET | Público | Documentación API |
| `/api/orders` | GET | USER, TECH, ADMIN | Listar órdenes (filtrado por rol) |
| `/api/orders` | POST | USER | Crear orden |
| `/api/orders/{id}` | DELETE | USER, ADMIN | Eliminar orden (con reglas) |
| `/api/orders/{id}/assign/{techId}` | PUT | ADMIN | Asignar técnico |
| `/api/orders/{id}/status` | PUT | TECH, ADMIN | Cambiar status |
| `/api/devices/**` | GET | USER, TECH, ADMIN | Listar dispositivos |
| `/api/devices/**` | POST/PUT/DELETE | ADMIN | Gestionar dispositivos |
| `/api/users/**` | ALL | ADMIN | Gestionar usuarios |

---

## 🧪 ESTRATEGIA DE TESTING

### Pirámide de Tests

```
                 ▲
                / \
               /   \
              /  E2E \        (Pocos, lentos, alto valor)
             /─────────\      - Integration Tests
            /           \     - @SpringBootTest
           /─────────────\
          /               \
         /   Integration   \  (Algunos, moderados)
        /───────────────────\ - @WebMvcTest
       /                     \ - @DataJpaTest
      /                       \
     /        Unit Tests       \ (Muchos, rápidos, bajo costo)
    /─────────────────────────── - Service tests con Mockito
   /                             \ - Mock de repositories
  /───────────────────────────────\
```

### Tests Unitarios (Service Layer)

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock
    private RepairOrderRepository orderRepository;

    @Mock
    private DeviceRepository deviceRepository;

    @Mock
    private OrderMapper orderMapper;

    @InjectMocks
    private OrderServiceImpl orderService;

    @Test
    void createOrder_validRequest_createsOrderWithPendingStatus() {
        // Given
        CreateOrderRequest request = new CreateOrderRequest(1L, "Screen is broken");
        User customer = new User(/* ... */);
        Device device = new Device(/* ... */);

        when(deviceRepository.findById(1L)).thenReturn(Optional.of(device));
        when(orderRepository.save(any())).thenAnswer(i -> i.getArgument(0));

        // When
        RepairOrderResponse response = orderService.createOrder(request, customer);

        // Then
        verify(orderRepository).save(argThat(order ->
            order.getStatus() == OrderStatus.PENDING &&
            order.getCustomer().equals(customer) &&
            order.getDevice().equals(device)
        ));
    }
}
```

### Tests de Integración

```java
@SpringBootTest
@AutoConfigureMockMvc
class OrderIntegrationTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    @Test
    @WithMockUser(username = "user", roles = "USER")
    void createOrder_asUser_returns201() throws Exception {
        CreateOrderRequest request = new CreateOrderRequest(1L, "Screen broken");

        mockMvc.perform(post("/api/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.status").value("PENDING"));
    }
}
```

---

## 📋 CONVENCIONES DE CÓDIGO

### Nomenclatura

| Tipo | Convención | Ejemplo |
|------|------------|---------|
| **Clases** | PascalCase | `OrderController`, `UserService` |
| **Interfaces** | PascalCase (sin "I") | `OrderService` (NO `IOrderService`) |
| **Métodos** | camelCase, verbos | `findOrdersByUser()`, `createOrder()` |
| **Variables** | camelCase, sustantivos | `repairOrder`, `customerName` |
| **Constantes** | UPPER_SNAKE_CASE | `MAX_ISSUE_LENGTH`, `DEFAULT_PAGE_SIZE` |
| **Packages** | lowercase | `com.mobilefix.service` |
| **Endpoints** | kebab-case | `/api/repair-orders` |
| **DTOs Request** | `*Request` | `CreateOrderRequest` |
| **DTOs Response** | `*Response` | `RepairOrderResponse` |

### Estructura de Controllers

```java
@RestController
@RequestMapping("/api/orders")
@RequiredArgsConstructor
@Tag(name = "Orders", description = "Repair order management")
public class OrderController {

    private final OrderService orderService;

    @GetMapping
    @Operation(summary = "Get all orders", description = "Get all orders filtered by user role")
    public ResponseEntity<Page<RepairOrderResponse>> getAllOrders(
        @RequestParam(required = false) OrderStatus status,
        @PageableDefault(size = 20) Pageable pageable,
        Principal principal
    ) {
        // Implementation
    }

    @PostMapping
    @Operation(summary = "Create order")
    public ResponseEntity<RepairOrderResponse> createOrder(
        @Valid @RequestBody CreateOrderRequest request,
        Principal principal
    ) {
        // Implementation
    }
}
```

---

## 📝 JAVADOC - Documentación Concisa

### Principio: Documentar el "POR QUÉ", no el "QUÉ"

**Regla de oro**: Si el código se explica solo, NO agregues JavaDoc innecesario. Usa JavaDoc solo cuando:
1. La lógica de negocio no es obvia
2. Hay validaciones o reglas específicas
3. Es parte de la API pública (services, controllers principales)

---

### ✅ CUÁNDO Usar JavaDoc

**1. Métodos públicos de Service con lógica compleja**
```java
/**
 * Creates a new repair order for a customer.
 * Only users with role USER can create orders.
 * Initial status is always PENDING.
 *
 * @param request order details (deviceId and issueDescription min 10 chars)
 * @param customer authenticated user creating the order
 * @return created order with PENDING status
 * @throws ResourceNotFoundException if device not found
 */
public RepairOrderResponse createOrder(CreateOrderRequest request, User customer) {
    // ...
}
```

**2. Reglas de negocio no obvias**
```java
/**
 * Changes order status with validation rules:
 * - PENDING → IN_PROGRESS (TECH or ADMIN)
 * - IN_PROGRESS → READY (TECH or ADMIN)
 * - READY → DELIVERED (TECH or ADMIN)
 * - Any status → CANCELED (ADMIN only)
 * Invalid transitions throw BusinessException.
 */
public RepairOrderResponse changeStatus(Long orderId, UpdateOrderStatusRequest request, User user) {
    // ...
}
```

**3. Controllers REST (endpoints principales)**
```java
/**
 * Assigns a technician to a repair order.
 * Only ADMIN users can assign techs.
 *
 * @param orderId order to assign
 * @param techId technician to assign (must have TECH role)
 * @return updated order with assigned technician
 */
@PutMapping("/{orderId}/assign/{techId}")
public ResponseEntity<RepairOrderResponse> assignTechnician(
    @PathVariable Long orderId,
    @PathVariable Long techId
) {
    // ...
}
```

---

### ❌ CUÁNDO NO Usar JavaDoc

**1. Código auto-explicativo**
```java
// ❌ MAL: JavaDoc innecesario
/**
 * Gets all devices.
 * @return list of all devices
 */
public List<DeviceResponse> getAllDevices() {
    return deviceRepository.findAll()
        .stream()
        .map(deviceMapper::toResponse)
        .toList();
}

// ✅ BIEN: El nombre del método es suficiente
public List<DeviceResponse> getAllDevices() {
    return deviceRepository.findAll()
        .stream()
        .map(deviceMapper::toResponse)
        .toList();
}
```

**2. Getters/Setters/Constructores simples**
```java
// ❌ MAL: No documentar Lombok generados
@Data // Ya genera getters, setters, toString, equals, hashCode
public class DeviceResponse {
    private Long id;
    private String brand;
    private String model;
}
```

**3. Métodos privados (generalmente)**
```java
// ✅ BIEN: Método privado con nombre claro, no necesita JavaDoc
private boolean isValidStatusTransition(OrderStatus from, OrderStatus to) {
    return switch (from) {
        case PENDING -> to == OrderStatus.IN_PROGRESS || to == OrderStatus.CANCELED;
        case IN_PROGRESS -> to == OrderStatus.READY || to == OrderStatus.CANCELED;
        case READY -> to == OrderStatus.DELIVERED;
        default -> false;
    };
}
```

**4. Tests (nombres descriptivos bastan)**
```java
// ❌ MAL: JavaDoc en tests
/**
 * Tests that creating an order with valid request returns PENDING status.
 */
@Test
void createOrder_validRequest_createsOrderWithPendingStatus() {
    // ...
}

// ✅ BIEN: Nombre del test es auto-descriptivo
@Test
void createOrder_validRequest_createsOrderWithPendingStatus() {
    // ...
}
```

---

### 📐 Formato de JavaDoc Conciso

**Estructura básica**:
```java
/**
 * Brief description (1 línea).
 * Additional details if needed (1-2 líneas máximo).
 *
 * @param paramName description (concisa)
 * @return what it returns
 * @throws ExceptionType when it throws
 */
```

**Ejemplo completo**:
```java
/**
 * Deletes a repair order with role-based validation.
 * USER can only delete own orders with PENDING status.
 * ADMIN can delete any order.
 *
 * @param orderId order to delete
 * @param user authenticated user
 * @throws ResourceNotFoundException if order not found
 * @throws ForbiddenException if user lacks permission
 */
public void deleteOrder(Long orderId, User user) {
    // ...
}
```

---

### 🎯 Buenas Prácticas de JavaDoc

**DO's** ✅:
- Sé conciso (1-3 líneas para descripción principal)
- Documenta reglas de negocio no obvias
- Especifica validaciones y excepciones
- Usa viñetas para listas de reglas
- Actualiza JavaDoc cuando cambies el código

**DON'Ts** ❌:
- No repitas lo que el código ya dice
- No escribas párrafos largos
- No documentes cada parámetro obvio
- No uses JavaDoc como sustituto de código claro
- No copies/pegues sin adaptar

---

### 📊 Tabla Resumen: Qué Documentar

| Componente | JavaDoc | Razón |
|------------|---------|-------|
| **Service public methods** | ✅ Sí | API interna, reglas de negocio |
| **Controller endpoints** | ✅ Sí (breve) | API pública REST |
| **Service private methods** | ❌ No | Código auto-explicativo |
| **Entities** | ⚠️ Opcional (solo campos no obvios) | JPA annotations bastan |
| **DTOs** | ❌ No | Nombres claros bastan |
| **Repositories** | ❌ No | Spring Data JPA auto-documenta |
| **Exceptions** | ✅ Sí (clase, no métodos) | Explicar cuándo se lanza |
| **Config classes** | ⚠️ Opcional | Solo si config compleja |
| **Tests** | ❌ No | Nombre descriptivo basta |
| **Mappers** | ❌ No | MapStruct auto-genera |
| **Enums** | ⚠️ Opcional | Solo si valores no obvios |

---

### Ejemplo Real: OrderService Documentado

```java
@Service
@RequiredArgsConstructor
public class OrderServiceImpl implements OrderService {

    private final RepairOrderRepository orderRepository;
    private final DeviceRepository deviceRepository;
    private final UserRepository userRepository;
    private final OrderMapper orderMapper;

    /**
     * Creates a new repair order for a customer.
     * Initial status is PENDING. Only USER role can create orders.
     *
     * @param request order details (deviceId required, issueDescription min 10 chars)
     * @param customer authenticated user creating the order
     * @return created order with PENDING status
     * @throws ResourceNotFoundException if device not found
     */
    @Override
    public RepairOrderResponse createOrder(CreateOrderRequest request, User customer) {
        Device device = findDeviceById(request.getDeviceId());

        RepairOrder order = RepairOrder.builder()
            .customer(customer)
            .device(device)
            .issueDescription(request.getIssueDescription())
            .status(OrderStatus.PENDING)
            .build();

        RepairOrder savedOrder = orderRepository.save(order);
        return orderMapper.toResponse(savedOrder);
    }

    /**
     * Assigns a technician to a repair order.
     * Only ADMIN can assign. Tech must have TECH role.
     *
     * @param orderId order to assign
     * @param techId technician ID (must be TECH role)
     * @param admin authenticated admin user
     * @return updated order
     * @throws ResourceNotFoundException if order or tech not found
     * @throws BusinessException if tech doesn't have TECH role
     */
    @Override
    public RepairOrderResponse assignTech(Long orderId, Long techId, User admin) {
        RepairOrder order = findOrderById(orderId);
        User tech = findUserById(techId);

        validateTechRole(tech);

        order.setAssignedTech(tech);
        RepairOrder updatedOrder = orderRepository.save(order);
        return orderMapper.toResponse(updatedOrder);
    }

    // Métodos privados NO necesitan JavaDoc si son claros
    private Device findDeviceById(Long deviceId) {
        return deviceRepository.findById(deviceId)
            .orElseThrow(() -> new ResourceNotFoundException("Device not found with id: " + deviceId));
    }

    private void validateTechRole(User user) {
        if (user.getRole() != Role.TECH) {
            throw new BusinessException("User must have TECH role to be assigned to orders");
        }
    }
}
```

---

### 🔍 Verificar JavaDoc

**Comandos útiles**:
```bash
# Generar JavaDoc HTML
mvn javadoc:javadoc

# Ver warnings de JavaDoc
mvn javadoc:javadoc | grep warning

# JavaDoc se genera en: target/site/apidocs/
```

**Configuración Maven (opcional)**:
```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-javadoc-plugin</artifactId>
    <version>3.6.0</version>
    <configuration>
        <show>private</show>
        <nohelp>true</nohelp>
    </configuration>
</plugin>
```

---

## 📚 RECURSOS Y REFERENCIAS

- [Spring Boot Best Practices](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [Layered Architecture Pattern](https://www.baeldung.com/spring-boot-clean-architecture)
- [SOLID Principles](https://www.baeldung.com/solid-principles)
- [MapStruct Guide](https://mapstruct.org/documentation/stable/reference/html/)
- [Testing Best Practices](https://www.baeldung.com/spring-boot-testing)

---

**Última actualización**: 2025-10-29
**Mantenido por**: Juan Camilo
