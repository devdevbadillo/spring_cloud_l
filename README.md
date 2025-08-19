# Spring Cloud & Microservicios

## Tabla de Contenido

### Fundamentos de Microservicios
- **Arquitectura monolítica vs. microservicios**
  - Características y diferencias clave.
  - Ventajas y desventajas.
- **Principios de microservicios**
  - Bounded Context y Single Responsibility Principle.
- **Patrones y anti-patrones**
  - Patrones de diseño (Saga, Strangler Fig).
  - Anti-patrones comunes (Monolithic Database).
- **Comunicación síncrona vs. asíncrona**

### Spring Cloud Config
- **Configuración distribuida**
  - Spring Cloud Config Server y Client.
- **Backends de configuración**
  - Git, HashiCorp Vault.
- **Refresh en caliente**
  - Uso del actuator `refresh`.
- **Seguridad en la configuración**
  - Cifrado de propiedades.

### Service Discovery
- **Eureka Server y Client**
  - Registro de servicios y auto-descubrimiento.
- **Load Balancing (Balanceo de Carga)**
  - Balanceo de carga del lado del cliente.
- **Comparación con Consul**
  - Características y diferencias con Eureka.

### API Gateway
- **Patrón API Gateway**
  - Propósito y beneficios.
- **Spring Cloud Gateway**
  - Configuración de rutas, *predicates* y *filters*.
- **Seguridad en el Gateway**
  - Autenticación y autorización con Spring Security (OAuth2, JWT).
- **Funcionalidades avanzadas**
  - Rate Limiting.

### Comunicación entre microservicios
- **Feign Clients**
  - Creación de clientes REST declarativos.
- **RestTemplate vs. WebClient**
  - Comparativa y cuándo usar cada uno.

### Resiliencia y tolerancia a fallos
- **Circuit Breaker**
  - Patrón de diseño y funcionamiento.
- **Resilience4j**
  - Implementación del Circuit Breaker en Spring.
  - Módulos adicionales: Retry, Rate Limiter.
- **Fallbacks**
  - Implementación de un método alternativo para gestionar fallos.
