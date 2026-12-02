# Alejandro Pichardo Martínez

Desarrollador full-stack · Último año de Ingeniería del Software en la Universidad de Sevilla

Construyo software de gestión para negocios reales. Casi todo lo que he hecho nació del mismo sitio: trabajar dentro de un negocio, ver dónde se pierde el tiempo y luego escribir el sistema que lo arregla.

Actualmente desarrollador en prácticas en **Soltel**, manteniendo aplicaciones para la administración pública andaluza, y cofundador de **[Edrai Solutions](https://edraisolutions.es)**, donde llevo la parte técnica.

---

## En qué trabajo

**TypeScript · Next.js · React · PostgreSQL · Supabase · Node.js**

**Java · Spring Boot · Python · FastAPI**

**PL/pgSQL · diseño de APIs REST · Vercel · n8n · Git**

Lo que más me interesa está debajo de la interfaz: integridad de datos, concurrencia, modelos de permisos y APIs pensadas para que las consuman terceros sin romperse.

---

## Proyectos

### iJump Operational System · *en producción*

Sistema operacional completo para un centro de paracaidismo tándem. Sustituyó un flujo de Excel, WhatsApp y papel; hoy gestiona más de 80 reservas al mes. Cubre el manifiesto diario de vuelos en tiempo real, el CRM de reservas, la contabilidad analítica y la tesorería, y expone una API versionada para un asistente conversacional de reservas.

Las decisiones de las que aprendí más:

- Asignación concurrente de plazas resuelta con funciones PL/pgSQL y bloqueo `SELECT ... FOR UPDATE`, en lugar de en código de aplicación.
- Lógica de negocio crítica aislada en motores puros sin I/O, con checks de regresión propios. El motor financiero se validó contra los cierres contables históricos del cliente hasta cuadrar al céntimo.
- API con autenticación por API key hasheada, scopes por permiso, rate limiting y escritura idempotente.
- Row Level Security en todas las tablas, con clientes de base de datos separados por contexto de ejecución.

`Next.js 16` `React 19` `TypeScript` `Supabase` `PL/pgSQL` `Vercel`

> Repositorio privado: contiene datos y credenciales de un cliente en producción. Puedo enseñarlo y explicarlo en una conversación.

### End of Line

Juego de estrategia multijugador online desarrollado en equipo: API REST con Spring Boot 3 sobre Java 21, autenticación con Spring Security y JWT, frontend en React y cobertura de pruebas con JUnit 5 y Mockito. Calificado con Sobresaliente.

`Java 21` `Spring Boot 3` `Spring Security` `React` `JUnit 5`

### Poker Equity Tracker

Cálculo de equity en Texas Hold'em mediante simulación de Monte Carlo: estima la probabilidad de victoria de cada mano según las cartas comunitarias ya reveladas.

`TypeScript`

### Automatizaciones con IA · Edrai Solutions

Chatbots de atención al cliente y asistentes de voz para reservas, integrados contra las APIs de reserva reales de cada negocio. Uno de ellos lleva en producción desde mayo de 2026 atendiendo más de 10 conversaciones diarias.

`n8n` `VAPI` `ElevenLabs` `integración de LLMs`

> Repositorios privados: son proyectos de clientes.

---

## Contacto

[LinkedIn](https://www.linkedin.com/in/alejandro-pichardo-martinez/) · alejandropm03@gmail.com · Sevilla, España

Español nativo · Inglés C1
