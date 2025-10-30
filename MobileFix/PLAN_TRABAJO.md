# 🎯 Plan de Trabajo - Completar FASE 0: Setup Inicial

**Fecha de creación:** 2025-10-29
**Última actualización:** 2025-10-29 21:15 COT
**Estado actual:** ~85% de FASE 0 completada
**Objetivo:** Completar todas las configuraciones iniciales para que el proyecto funcione

---

## 📊 ESTADO ACTUAL (2025-10-29 21:15 COT)

### ✅ COMPLETADO:
1. pom.xml mejorado - Swagger en versión correcta (2.8.13) ✅
2. Estructura completa de paquetes - Todas las carpetas creadas ✅
3. Enums completados - Role.java y OrderStatus.java perfectos ✅
4. Esqueletos creados - User.java, Device.java, RepairOrder.java, repositories ✅
5. Git commit hecho - "chore(setup): fix dependencies and configure project #6903" ✅
6. application.properties configurado con H2, JPA, Thymeleaf, Logging ✅
7. application-dev.properties creado ✅
8. pom.xml con MapStruct processor configurado ✅

### 🔴 PROBLEMA ENCONTRADO:
- **Error 403 Forbidden** en http://localhost:8080/
- Spring Security está bloqueando todas las peticiones
- Causa: No existe SecurityConfig.java que configure qué permitir

### ⚠️ PRÓXIMOS PASOS:
1. **PASO 3.5 (NUEVO)**: Crear SecurityConfig.java - soluciona error 403
2. PASO 4: Verificar que todo funciona
3. PASO 5: Hacer commit de FASE 0 completa

---

## 🎯 PLAN PASO A PASO

### PASO 1: Arreglar pom.xml - Agregar MapStruct al plugin

**⏱️ Tiempo estimado:** 5 minutos
**📁 Archivo:** `MobileFix/pom.xml`
**✅ ESTADO:** COMPLETADO

#### Lo que se hizo:
Se configuró correctamente el maven-compiler-plugin con MapStruct processor (líneas 106-122).

#### Instrucciones (REFERENCIA - YA ESTÁ HECHO):
1. Abre el archivo `MobileFix/pom.xml` ✅
2. Busca la sección `<build>` → `<plugins>` → `<plugin>` del `maven-compiler-plugin` ✅
3. El bloque ya contiene:

```xml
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
```

4. Guarda el archivo

#### Cómo probar:
```bash
cd MobileFix
mvn clean compile
```

#### Resultado esperado:
- ✅ Compila sin errores
- Verás en la consola que procesa anotaciones de Lombok y MapStruct

---

### PASO 2: Configurar application.properties

**⏱️ Tiempo estimado:** 10 minutos
**📁 Archivo:** `MobileFix/src/main/resources/application.properties`

#### Qué haremos:
Agregar toda la configuración necesaria para H2, JPA, Thymeleaf, Security y servidor.

#### Instrucciones:
1. Abre el archivo `MobileFix/src/main/resources/application.properties`
2. Elimina todo el contenido actual
3. Copia y pega TODO lo siguiente:

```properties
# Application Name
spring.application.name=MobileFix

# ============================================
# H2 Database Configuration
# ============================================
spring.datasource.url=jdbc:h2:mem:mobilefixdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

# H2 Console (for development)
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
spring.h2.console.settings.web-allow-others=false

# ============================================
# JPA / Hibernate Configuration
# ============================================
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.defer-datasource-initialization=true

# ============================================
# Server Configuration
# ============================================
server.port=8080
server.error.include-message=always
server.error.include-binding-errors=always

# ============================================
# Thymeleaf Configuration
# ============================================
spring.thymeleaf.cache=false
spring.thymeleaf.prefix=classpath:/templates/
spring.thymeleaf.suffix=.html
spring.thymeleaf.mode=HTML
spring.thymeleaf.encoding=UTF-8

# ============================================
# Logging Configuration
# ============================================
logging.level.root=INFO
logging.level.com.crudzaso.MobileFix=DEBUG
logging.level.org.springframework.web=DEBUG
logging.level.org.hibernate.SQL=DEBUG
logging.level.org.hibernate.type.descriptor.sql.BasicBinder=TRACE

# ============================================
# Spring Security (disable default for now)
# ============================================
# Will configure properly in SecurityConfig later
spring.security.user.name=admin
spring.security.user.password=admin123
```

4. Guarda el archivo

#### Cómo probar:
```bash
mvn spring-boot:run
```

#### Resultado esperado:
- ✅ Aplicación arranca sin errores
- Verás en consola: "Started MobileFixApplication in X seconds"
- Verás: "H2 console available at '/h2-console'"
- Puedes abrir navegador: http://localhost:8080/h2-console

**Para acceder a H2 Console:**
- JDBC URL: `jdbc:h2:mem:mobilefixdb`
- Username: `sa`
- Password: (dejar vacío)
- Click "Connect"

---

### PASO 3: Crear application-dev.properties

**⏱️ Tiempo estimado:** 5 minutos
**📁 Archivo:** `MobileFix/src/main/resources/application-dev.properties` (NUEVO archivo)

#### Qué haremos:
Crear perfil de desarrollo con configuraciones específicas para desarrollo local.

#### Instrucciones:
1. Crea un nuevo archivo en `MobileFix/src/main/resources/`
2. Nombre: `application-dev.properties`
3. Copia y pega esto:

```properties
# Development Profile

# H2 Console enabled
spring.h2.console.enabled=true

# Show SQL queries
spring.jpa.show-sql=true

# Hot reload enabled
spring.devtools.restart.enabled=true

# Thymeleaf cache disabled for live reload
spring.thymeleaf.cache=false

# Detailed logging
logging.level.com.crudzaso.MobileFix=DEBUG
```

4. Guarda el archivo

#### Cómo probar:
```bash
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

#### Resultado esperado:
- ✅ Aplicación arranca con perfil dev
- Verás en consola: "The following profiles are active: dev"

---

### PASO 4: Verificar que todo funciona

**⏱️ Tiempo estimado:** 5 minutos

#### Pruebas a realizar:

**Prueba 1: Compilar proyecto**
```bash
cd MobileFix
mvn clean compile
```
Resultado esperado: ✅ BUILD SUCCESS

**Prueba 2: Ejecutar aplicación**
```bash
mvn spring-boot:run
```
Resultado esperado:
- ✅ Started MobileFixApplication
- Sin errores en la consola
- Presiona CTRL+C para detener

**Prueba 3: Acceder a H2 Console**
1. Abre navegador: http://localhost:8080/h2-console
2. JDBC URL: `jdbc:h2:mem:mobilefixdb`
3. Username: `sa`
4. Password: (vacío)
5. Click "Connect"

Resultado esperado: ✅ Conecta correctamente

**Prueba 4: Ejecutar con perfil dev**
```bash
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```
Resultado esperado: ✅ "The following profiles are active: dev"

---

### PASO 5: Hacer Commit de FASE 0

**⏱️ Tiempo estimado:** 5 minutos

#### Qué haremos:
Hacer commit de todos los cambios de configuración.

#### Instrucciones:
```bash
cd MobileFix
git add .
git status
```

Verifica que se vea algo así:
```
On branch feature/6903-MobileFix-JuanCamilo
Changes to be committed:
  modified:   pom.xml
  new file:   src/main/resources/application-dev.properties
  modified:   src/main/resources/application.properties
```

Luego:
```bash
git commit -m "chore(config): complete Phase 0 setup - add MapStruct config and application properties #6903"
```

#### Resultado esperado:
```
[feature/6903-MobileFix-JuanCamilo xxxxx] chore(config): complete Phase 0 setup...
 2 files changed, XX insertions(+), XX deletions(-)
```

---

## 📊 RESUMEN DEL PLAN

| Paso | Archivo | Tiempo | Acción |
|------|---------|--------|--------|
| **1** | `pom.xml` | 5 min | Agregar MapStruct processor config |
| **2** | `application.properties` | 10 min | Configurar H2, JPA, Thymeleaf, Security |
| **3** | `application-dev.properties` | 5 min | Crear perfil de desarrollo |
| **4** | (pruebas) | 5 min | Compilar y ejecutar verificaciones |
| **5** | Git | 5 min | Hacer commit de FASE 0 |

**⏱️ TIEMPO TOTAL: ~30 minutos**

---

## 🎯 DESPUÉS DE COMPLETAR ESTO

✅ FASE 0 estará 100% completa
✅ Proyecto correctamente configurado
✅ Aplicación puede ejecutarse sin errores
✅ Base de datos H2 disponible
✅ Console H2 accesible en `/h2-console`
✅ Listo para implementar FASE 1 (Entidades y Datos)

---

## 📋 CHECKLIST DE FINALIZACIÓN

- [ ] PASO 1: pom.xml arreglado y compila sin errores
- [ ] PASO 2: application.properties configurado completamente
- [ ] PASO 3: application-dev.properties creado
- [ ] PASO 4: Todas las pruebas pasan correctamente
- [ ] PASO 5: Commit hecho en Git
- [ ] Verificación final: `mvn spring-boot:run` ejecuta sin errores

---

## 🚀 PRÓXIMAS FASES (Después de FASE 0)

Cuando termines los 5 pasos de arriba, pasaremos a:

**FASE 1: Implementar Entidades**
- Completar User.java con campos y anotaciones JPA
- Completar Device.java
- Completar RepairOrder.java
- Completar Repositories
- Crear data.sql con datos de prueba
- Habilitar JPA Auditing

---

**Nota:** Este documento es tu guía paso a paso para completar FASE 0. Síguelo en orden y dime si tienes preguntas en algún paso.
