# 📦 DEPENDENCIES - MobileFix Project

> **Guía Completa de Dependencias Maven**
> Este archivo explica TODAS las dependencias necesarias, cómo agregarlas y para qué sirven.

---

## 🚀 CONFIGURACIÓN EN START.SPRING.IO

Cuando crees tu proyecto en [start.spring.io](https://start.spring.io), configúralo así:

### Configuración Base

| Campo | Valor |
|-------|-------|
| **Project** | Maven |
| **Language** | Java |
| **Spring Boot** | 3.2.x o latest (la última estable) |
| **Group** | com.mobilefix |
| **Artifact** | mobilefix |
| **Name** | MobileFix |
| **Description** | Mobile device repair order management system |
| **Package name** | com.mobilefix |
| **Packaging** | Jar |
| **Java** | 21 |

---

## ✅ DEPENDENCIAS DISPONIBLES EN START.SPRING.IO

Estas dependencias las puedes seleccionar directamente en el generador:

### 1. Spring Web
**Nombre en Spring Initializr**: "Spring Web"
**Para qué sirve**:
- Crear controllers REST (@RestController)
- Manejo de HTTP requests/responses
- Incluye Spring MVC, Tomcat embebido, Jackson para JSON

**Uso en el proyecto**:
- OrderController, DeviceController, UserController
- Retornar ResponseEntity con JSON

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

---

### 2. Spring Data JPA
**Nombre en Spring Initializr**: "Spring Data JPA"
**Para qué sirve**:
- Persistencia de datos con JPA/Hibernate
- Repositories (@Repository)
- Queries automáticas basadas en nombres de métodos
- Manejo de relaciones entre entidades

**Uso en el proyecto**:
- UserRepository, DeviceRepository, RepairOrderRepository
- Entidades: User, Device, RepairOrder
- Relaciones @ManyToOne, @OneToMany

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```

---

### 3. H2 Database
**Nombre en Spring Initializr**: "H2 Database"
**Para qué sirve**:
- Base de datos en memoria (ideal para desarrollo y testing)
- Console web para ver datos
- No requiere instalación de base de datos

**Uso en el proyecto**:
- Almacenar Users, Devices, RepairOrders
- Datos de prueba (data.sql)
- Acceder a H2 Console en http://localhost:8080/h2-console

```xml
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>
```

---

### 4. Spring Security
**Nombre en Spring Initializr**: "Spring Security"
**Para qué sirve**:
- Autenticación y autorización
- Proteger endpoints por roles (USER, TECH, ADMIN)
- Encriptación de passwords (BCrypt)
- Login/logout

**Uso en el proyecto**:
- SecurityConfig con roles
- CustomUserDetailsService
- Proteger rutas: /api/orders, /api/devices, /api/users

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

---

### 5. Validation
**Nombre en Spring Initializr**: "Validation"
**Para qué sirve**:
- Validar datos de entrada (@Valid, @NotNull, @Size, @Email)
- Validaciones automáticas en DTOs
- Mensajes de error claros

**Uso en el proyecto**:
- Validar CreateOrderRequest, CreateDeviceRequest, CreateUserRequest
- @NotNull, @Size(min=10), @Email en campos
- GlobalExceptionHandler para errores de validación

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

---

### 6. Thymeleaf
**Nombre en Spring Initializr**: "Thymeleaf"
**Para qué sirve**:
- Motor de templates para vistas HTML (mejor que JSP)
- Integración perfecta con Spring Boot
- Sintaxis natural HTML5

**Uso en el proyecto**:
- login.html
- dashboard-user.html, dashboard-tech.html, dashboard-admin.html
- Renderizar vistas con datos del servidor

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
```

---

### 7. Spring Boot DevTools (OPCIONAL pero RECOMENDADO)
**Nombre en Spring Initializr**: "Spring Boot DevTools"
**Para qué sirve**:
- Recarga automática de la aplicación al guardar cambios
- Mejora la experiencia de desarrollo
- No se incluye en producción

**Uso en el proyecto**:
- Desarrollo más rápido, sin reiniciar manualmente

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <scope>runtime</scope>
    <optional>true</optional>
</dependency>
```

---

## ➕ DEPENDENCIAS ADICIONALES (Agregar manualmente a pom.xml)

Estas dependencias **NO están disponibles en Spring Initializr**. Debes agregarlas manualmente editando el `pom.xml`.

### 8. Springdoc OpenAPI (Swagger)
**Para qué sirve**:
- Documentación automática de tu API REST
- Interfaz web interactiva para probar endpoints
- Estándar en la industria

**Uso en el proyecto**:
- Documentar todos los endpoints de OrderController, DeviceController, UserController
- Acceder a Swagger UI en http://localhost:8080/swagger-ui.html

**Cómo agregar**:
```xml
<!-- Swagger/OpenAPI Documentation -->
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.3.0</version>
</dependency>
```

**Ubicación en pom.xml**: Dentro de la sección `<dependencies>`, después de las dependencias de Spring Boot.

---

### 9. MapStruct (DTO Mapping)
**Para qué sirve**:
- Mapear automáticamente entre Entities y DTOs
- Evitar escribir código repetitivo de conversión
- Type-safe en tiempo de compilación

**Uso en el proyecto**:
- UserMapper: User ↔ UserResponse
- DeviceMapper: Device ↔ DeviceResponse
- OrderMapper: RepairOrder ↔ RepairOrderResponse

**Cómo agregar**:
```xml
<!-- MapStruct for DTO mapping -->
<dependency>
    <groupId>org.mapstruct</groupId>
    <artifactId>mapstruct</artifactId>
    <version>1.5.5.Final</version>
</dependency>
```

**IMPORTANTE: También necesitas el processor**:
```xml
<!-- MapStruct processor (para generar código en compilación) -->
<dependency>
    <groupId>org.mapstruct</groupId>
    <artifactId>mapstruct-processor</artifactId>
    <version>1.5.5.Final</version>
    <scope>provided</scope>
</dependency>
```

**Y configurar el plugin de compilación**:
```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.11.0</version>
            <configuration>
                <source>21</source>
                <target>21</target>
                <annotationProcessorPaths>
                    <path>
                        <groupId>org.mapstruct</groupId>
                        <artifactId>mapstruct-processor</artifactId>
                        <version>1.5.5.Final</version>
                    </path>
                    <path>
                        <groupId>org.projectlombok</groupId>
                        <artifactId>lombok</artifactId>
                        <version>1.18.30</version>
                    </path>
                    <path>
                        <groupId>org.projectlombok</groupId>
                        <artifactId>lombok-mapstruct-binding</artifactId>
                        <version>0.2.0</version>
                    </path>
                </annotationProcessorPaths>
            </configuration>
        </plugin>
    </plugins>
</build>
```

---

### 10. Lombok (OPCIONAL pero MUY RECOMENDADO)
**Para qué sirve**:
- Reducir boilerplate (getters, setters, constructores, toString, equals, hashCode)
- Código más limpio y mantenible
- @Data, @Builder, @NoArgsConstructor, @AllArgsConstructor

**Uso en el proyecto**:
- En todas las Entities y DTOs
- Evitar escribir 50 líneas de getters/setters

**Cómo agregar**:
```xml
<!-- Lombok for reducing boilerplate -->
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <version>1.18.30</version>
    <scope>provided</scope>
</dependency>
```

**NOTA**: Si usas IDE (IntelliJ, Eclipse, VS Code), necesitas instalar el plugin de Lombok.

---

### 11. Spring Boot Starter Test (YA INCLUIDO)
**Nombre en Spring Initializr**: Incluido automáticamente
**Para qué sirve**:
- JUnit 5, Mockito, AssertJ para testing
- @SpringBootTest, @WebMvcTest, @DataJpaTest
- Testing completo de la aplicación

**Uso en el proyecto**:
- OrderServiceTest, DeviceServiceTest
- OrderControllerTest
- Tests de integración

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

---

### 12. Spring Security Test (Para tests de seguridad)
**Para qué sirve**:
- Testear endpoints protegidos
- @WithMockUser en tests
- Verificar autenticación/autorización

**Cómo agregar**:
```xml
<!-- Spring Security Test -->
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-test</artifactId>
    <scope>test</scope>
</dependency>
```

---

## 📝 POM.XML COMPLETO RECOMENDADO

Aquí está el pom.xml completo con TODAS las dependencias:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.0</version> <!-- Usa la última versión estable -->
        <relativePath/>
    </parent>

    <groupId>com.mobilefix</groupId>
    <artifactId>mobilefix</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>MobileFix</name>
    <description>Mobile device repair order management system</description>

    <properties>
        <java.version>21</java.version>
        <mapstruct.version>1.5.5.Final</mapstruct.version>
        <lombok.version>1.18.30</lombok.version>
        <springdoc.version>2.3.0</springdoc.version>
    </properties>

    <dependencies>
        <!-- Spring Boot Starters (de Spring Initializr) -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-thymeleaf</artifactId>
        </dependency>

        <dependency>
            <groupId>org.thymeleaf.extras</groupId>
            <artifactId>thymeleaf-extras-springsecurity6</artifactId>
        </dependency>

        <!-- H2 Database -->
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>runtime</scope>
        </dependency>

        <!-- DevTools (opcional) -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>

        <!-- Swagger/OpenAPI (MANUAL) -->
        <dependency>
            <groupId>org.springdoc</groupId>
            <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
            <version>${springdoc.version}</version>
        </dependency>

        <!-- MapStruct (MANUAL) -->
        <dependency>
            <groupId>org.mapstruct</groupId>
            <artifactId>mapstruct</artifactId>
            <version>${mapstruct.version}</version>
        </dependency>

        <dependency>
            <groupId>org.mapstruct</groupId>
            <artifactId>mapstruct-processor</artifactId>
            <version>${mapstruct.version}</version>
            <scope>provided</scope>
        </dependency>

        <!-- Lombok (MANUAL) -->
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>${lombok.version}</version>
            <scope>provided</scope>
        </dependency>

        <!-- Test Dependencies -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>

        <dependency>
            <groupId>org.springframework.security</groupId>
            <artifactId>spring-security-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <configuration>
                    <excludes>
                        <exclude>
                            <groupId>org.projectlombok</groupId>
                            <artifactId>lombok</artifactId>
                        </exclude>
                    </excludes>
                </configuration>
            </plugin>

            <!-- Maven Compiler Plugin con annotation processors -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.11.0</version>
                <configuration>
                    <source>21</source>
                    <target>21</target>
                    <annotationProcessorPaths>
                        <path>
                            <groupId>org.mapstruct</groupId>
                            <artifactId>mapstruct-processor</artifactId>
                            <version>${mapstruct.version}</version>
                        </path>
                        <path>
                            <groupId>org.projectlombok</groupId>
                            <artifactId>lombok</artifactId>
                            <version>${lombok.version}</version>
                        </path>
                        <path>
                            <groupId>org.projectlombok</groupId>
                            <artifactId>lombok-mapstruct-binding</artifactId>
                            <version>0.2.0</version>
                        </path>
                    </annotationProcessorPaths>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## 🔧 PASOS PARA AGREGAR DEPENDENCIAS MANUALES

1. **Descargar proyecto de start.spring.io** con las dependencias básicas
2. **Abrir `pom.xml`** en tu editor
3. **Buscar la sección `<dependencies>`**
4. **Agregar las dependencias adicionales** (Springdoc, MapStruct, Lombok)
5. **Buscar o crear la sección `<build><plugins>`**
6. **Agregar configuración del maven-compiler-plugin** con annotation processors
7. **Guardar el archivo**
8. **Ejecutar `mvn clean install`** para descargar las dependencias
9. **Si usas IDE**, hacer "Reload Maven Project" o "Refresh"

---

## ✅ VERIFICAR QUE TODO FUNCIONA

Después de configurar las dependencias, ejecuta:

```bash
# Limpiar y compilar
mvn clean compile

# Debería compilar sin errores
# Si hay errores, verifica que:
# - Java 21 esté instalado (java -version)
# - Las versiones en pom.xml sean correctas
# - El annotation processor esté configurado
```

---

## 📚 RESUMEN DE DEPENDENCIAS

| Dependencia | Origen | Obligatoria | Uso Principal |
|-------------|--------|-------------|---------------|
| Spring Web | Spring Initializr | ✅ Sí | Controllers REST |
| Spring Data JPA | Spring Initializr | ✅ Sí | Persistencia |
| H2 Database | Spring Initializr | ✅ Sí | Base de datos |
| Spring Security | Spring Initializr | ✅ Sí | Autenticación |
| Validation | Spring Initializr | ✅ Sí | Validaciones |
| Thymeleaf | Spring Initializr | ✅ Sí | Vistas HTML |
| DevTools | Spring Initializr | ⚠️ Recomendado | Desarrollo |
| Springdoc OpenAPI | Manual | ⚠️ Recomendado | Documentación API |
| MapStruct | Manual | ⚠️ Recomendado | Mapeo DTOs |
| Lombok | Manual | ⚠️ Recomendado | Reducir boilerplate |
| Spring Boot Test | Automático | ✅ Sí | Testing |
| Spring Security Test | Manual | ⚠️ Recomendado | Tests de seguridad |

---

## 🆘 TROUBLESHOOTING

### Error: "Cannot resolve symbol 'Lombok'"
**Solución**: Instala el plugin de Lombok en tu IDE
- IntelliJ: Settings → Plugins → Buscar "Lombok" → Install
- Eclipse: Descargar lombok.jar y ejecutarlo

### Error: "MapStruct generated code not found"
**Solución**: Verifica que el maven-compiler-plugin esté configurado correctamente con annotationProcessorPaths

### Error: "Failed to configure a DataSource"
**Solución**: Agrega configuración de H2 en application.properties (ver ARCHITECTURE.md)

### Error: versión de dependencia incompatible
**Solución**: Usa las versiones especificadas en este documento, son compatibles entre sí

---

**Última actualización**: 2025-10-29
**Mantenido por**: Juan Camilo
