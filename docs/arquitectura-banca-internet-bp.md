# Arquitectura de Solución: Sistema de Banca por Internet BP

**Autor:** Kevin Carvajal · **Rol:** Arquitecto de Soluciones · **Fecha:** diciembre de 2026  
**Modelo:** C4 (Contexto, Contenedores, Componentes) · **Nube de referencia:** AWS

---

## 1. Resumen ejecutivo

Se propone una plataforma de banca por internet desacoplada, orientada a eventos y nativa de la nube (AWS). Los clientes la usan desde una SPA web (Angular) y una app móvil multiplataforma (Flutter). Toda la información del cliente proviene de la plataforma Core y de un sistema complementario; la plataforma solo agrega, orquesta y protege esos datos.

Pilares de la solución:

| Pilar | Cómo se resuelve |
|---|---|
| Seguridad | OAuth 2.0 / OIDC con Authorization Code + PKCE, BFF para la web, tokens con prueba de posesión (DPoP), MFA y *step-up* en transacciones, WAF, mTLS entre servicios, cifrado con KMS |
| Desacoplamiento | Microservicios por dominio, API Gateway, capa anticorrupción hacia el Core y bus de eventos (Kafka) |
| Notificaciones obligatorias | Servicio de notificaciones dirigido por eventos con 3 canales (push, email, SMS) y *fallback* |
| Auditoría | Registro *append-only* con hash encadenado, firmado con KMS y archivado en S3 Object Lock (WORM) |
| Rendimiento | Caché *cache-aside* para clientes frecuentes (Redis), CDN y paginación |
| Alta disponibilidad y DR | 3 zonas de disponibilidad + segunda región en *warm standby* (RPO < 1 min, RTO < 15 min) |
| Operación | IaC (Terraform), GitOps, observabilidad con OpenTelemetry, *auto-healing* en Kubernetes |

## 2. Alcance y supuestos

**Funcionalidades:** consulta del histórico de movimientos; transferencias entre cuentas propias e interbancarias; pagos; registro de nuevos clientes (onboarding) con reconocimiento facial; notificación de cada movimiento.

**Supuestos:**

1. La plataforma Core es la fuente de verdad de clientes, cuentas, movimientos y productos. Está en el centro de datos del banco y se expone mediante servicios (SOAP/REST/MQ).
2. La compañía ya tiene un Proveedor de Identidad compatible con OAuth 2.0 / OpenID Connect (por ejemplo Keycloak, Okta o Microsoft Entra). No se implementa la lógica de OAuth, solo se configura.
3. Existe conectividad privada entre AWS y el centro de datos (Direct Connect).
4. Hay presupuesto para una arquitectura multirregión y baja latencia.
5. Se toma como referencia la regulación de Ecuador, pero los controles aplican a cualquier entidad financiera.

## 3. Requerimientos

**Funcionales:** autenticación segura en web y móvil; onboarding biométrico; consulta de datos básicos y detallados del cliente; consulta de movimientos; transferencias y pagos; notificaciones por al menos 2 canales; auditoría de todas las acciones.

**No funcionales (objetivos):**

| Atributo | Objetivo |
|---|---|
| Disponibilidad | 99,95 % mensual |
| Latencia de consultas | p95 < 300 ms (con caché < 50 ms) |
| RPO / RTO (desastre regional) | < 1 min / < 15 min |
| Seguridad | OWASP ASVS nivel 2 (web), OWASP MASVS L2 (móvil), PCI DSS si se manejan datos de tarjeta |
| Escalabilidad | Escalado horizontal automático ante picos (quincena, fin de mes) |
| Trazabilidad | 100 % de las acciones del cliente auditadas, retención de 15 años en formato digital (COMF, art. 225) |

---

## 4. Diagrama de Contexto (C4 · nivel 1)

Vista general de la solución: quiénes usan el sistema y con qué sistemas internos y externos se relaciona. Es el nivel pensado para presentar la solución a áreas de negocio y a la gerencia.

| Elemento | Tipo | Descripción |
|---|---|---|
| Cliente BP | Persona | Consulta movimientos, transfiere y paga desde la web o el celular |
| Nuevo cliente | Persona | Se registra desde la app con su rostro y su documento |
| Sistema de Banca por Internet BP | Sistema a construir | Expone las funcionalidades y protege la información |
| Proveedor de Identidad | Existente | Inicia sesión y emite los tokens (OAuth 2.0 / OIDC) |
| Plataforma Core | Existente | Datos básicos del cliente, cuentas, movimientos y productos |
| Sistema Complementario | Existente | Información detallada del cliente |
| Verificación de identidad | Externo | Reconocimiento facial, prueba de vida y lectura del documento |
| Registro Civil | Externo | Fuente oficial para validar la identidad |
| Red de pagos interbancarios | Externo | Envía y recibe transferencias con otros bancos |
| Proveedores de notificaciones | Externos | Email, SMS y push |

![Diagrama de contexto](../diagramas/img/01-contexto.png)

---

## 5. Diagrama de Contenedores (C4 · nivel 2)

Detalle de las aplicaciones, servicios, bases de datos y mensajería que forman el sistema, con la tecnología elegida para cada uno.

El diagrama se divide en dos vistas para que sea legible: la primera muestra los canales y la entrada al sistema; la segunda, los microservicios, sus datos y los sistemas con los que se integran.

![Contenedores, vista 1: canales y entrada](../diagramas/img/02a-contenedores-canales.png)

**Servicios agregados respecto a los 3 iniciales.** Se separan *Beneficiarios*, *Límites y Antifraude*, *Onboarding*, *Notificaciones*, *Auditoría* e *Integración Core*. Así cada servicio tiene una sola responsabilidad (alta cohesión), escala por separado y el Core queda aislado detrás de una sola capa.

![Contenedores, vista 2: servicios, datos y eventos](../diagramas/img/02b-contenedores-servicios.png)

| Contenedor | Tecnología | Responsabilidad |
|---|---|---|
| SPA Web | Angular, TypeScript; S3 + CloudFront | Interfaz web del cliente |
| App Móvil | Flutter (iOS y Android) | Interfaz móvil, onboarding y biometría |
| Borde | CloudFront, AWS WAF, Shield Advanced | CDN, protección DDoS y reglas OWASP |
| BFF Web / Token Handler | NestJS en EKS | Hace el flujo OAuth por la SPA y guarda los tokens del lado del servidor |
| API Gateway | Amazon API Gateway | Punto único de entrada: valida token y prueba DPoP (Lambda Authorizer), limita tráfico, enruta y versiona |
| MS Clientes | Spring Boot en EKS | Datos básicos y detallados (Core + Complementario), caché |
| MS Movimientos | Spring Boot en EKS | Histórico de movimientos paginado |
| MS Transferencias y Pagos | Spring Boot en EKS | Transferencias propias, interbancarias y pagos (Saga) |
| MS Beneficiarios *(nuevo)* | Spring Boot en EKS | Cuentas de terceros registradas |
| MS Límites y Antifraude *(nuevo)* | Spring Boot en EKS | Límites diarios, reglas y *scoring* de riesgo |
| MS Onboarding *(nuevo)* | Spring Boot en EKS | Alta de clientes con biometría |
| MS Notificaciones | Spring Boot en EKS | Avisos por push, email y SMS |
| MS Auditoría | Spring Boot en EKS | Registro inmutable de acciones |
| MS Integración Core (ACL) *(nuevo)* | Spring Boot en EKS | Adaptadores hacia Core y Complementario |
| Caché | ElastiCache Redis | Datos de clientes frecuentes |
| BD transaccional | Aurora PostgreSQL Global | Transferencias, beneficiarios, límites, onboarding, notificaciones y outbox, con un esquema por servicio |
| Bus de eventos | Amazon MSK (Kafka) | Comunicación asíncrona entre servicios |
| BD de auditoría | DynamoDB + S3 Object Lock | Auditoría consultable y archivo inmutable |

---

## 6. Diagramas de Componentes (C4 · nivel 3)

Las secciones 6.1 y 6.2 explican cada grupo de componentes; sus dos diagramas van a continuación, a página completa.

### 6.1 Capa de integración y consultas

API Gateway, MS Clientes, MS Movimientos y la capa anticorrupción hacia el Core.

- API Gateway encadena: WAF → *Lambda Authorizer* (token: firma, `exp`, `aud`, *scopes*; prueba DPoP, ver sección 7) → *throttling* por cliente → validación contra OpenAPI → enrutamiento versionado (`/v1`).
- MS Clientes aplica el patrón API Composition: junta los datos básicos (Core) con los detallados (Complementario) en una sola respuesta.
- Cache-Aside para clientes frecuentes: primero busca en Redis; si no está, consulta el Core y guarda el resultado con TTL. Cuando el Core cambia un dato, un evento CDC (Debezium → Kafka) invalida la entrada, así la caché no queda desactualizada.
- ACL (Anti-Corruption Layer) traduce el modelo del Core al modelo de dominio. Protege las llamadas con Circuit Breaker, Retry con backoff, Timeout y Bulkhead (Resilience4j), para que una falla del Core no tumbe la plataforma.
- Comunicación interna con gRPC sobre mTLS gracias a la malla de servicios (Istio).

### 6.2 Transacciones, notificaciones y auditoría

- Idempotency-Key en cada transferencia: si el cliente reintenta por un corte de red, no se duplica el débito.
- **Step-up authentication:** antes de transferir se exige un nivel de autenticación más alto (OTP o biometría, validado con el claim `acr` del token).
- **Saga orquestada:** débito → envío a la red → confirmación. La compensación (reversa del débito) solo se ejecuta cuando la red rechaza de forma explícita; un timeout no se trata como rechazo (ver sección 9.1).
- Strategy por tipo de operación (propia, interbancaria, pago), fácil de extender con nuevos tipos.
- **Transactional Outbox:** el cambio de estado y el evento se guardan en la misma transacción. Un *relay* los publica en Kafka, así no se pierde ningún evento ni se publica uno que no ocurrió.
- **MS Notificaciones:** consume eventos (Publisher/Subscriber), lee las preferencias del cliente, arma la plantilla y envía con un Dispatcher (Strategy) que tiene *fallback*: si el push falla, envía SMS. Los fallos van a una cola SQS DLQ para reintentos.
- **MS Auditoría:** consume todos los eventos, calcula un hash encadenado por partición (cada registro incluye el hash del anterior), lo firma con KMS y lo escribe *append-only* en DynamoDB. Exporta a S3 Object Lock en modo Compliance (WORM) para retención legal.

![Componentes de consultas](../diagramas/img/03-componentes-consultas.png)

![Componentes de transacciones](../diagramas/img/04-componentes-transacciones.png)

### 6.3 Aplicaciones Front-end y Móvil

![Componentes front-end](../diagramas/img/05-componentes-frontend.png)

**SPA (Angular):** módulos por funcionalidad con *lazy loading*, estado con NgRx Signals, interceptores HTTP (CSRF, errores, trazas). No guarda tokens en el navegador: el BFF los mantiene y la SPA usa una cookie `HttpOnly; Secure; SameSite=Strict`. CSP estricta contra XSS.

**App móvil (Flutter):** *Clean Architecture* (presentación con BLoC, dominio con casos de uso, datos con repositorios). Usa AppAuth para OAuth con PKCE, guarda el *refresh token* en Keychain/Keystore protegido por biometría, aplica *certificate pinning*, detección de root/jailbreak, ofuscación y RASP.

---

## 7. Autenticación y autorización

Flujo recomendado: Authorization Code + PKCE para las dos aplicaciones, según OAuth 2.0 Security BCP (RFC 9700) y OAuth 2.1.

| Aplicación | Flujo | Detalle |
|---|---|---|
| SPA web | Authorization Code + PKCE a través de un BFF (cliente confidencial) | Los tokens nunca llegan al navegador; si hubiera XSS no se pueden robar |
| App móvil | Authorization Code + PKCE con el navegador del sistema (RFC 8252) | Cliente público; PKCE evita el robo del código; *App Links / Universal Links* |
| Servicio a servicio | Client Credentials + mTLS | Para procesos internos sin usuario |

**Flujos descartados:** *Implicit* (los tokens viajan en la URL; está deprecado) y *Resource Owner Password Credentials* (la app vería la clave del usuario; está prohibido en OAuth 2.1).

**Refuerzos de nivel bancario (perfil FAPI 2.0):** *Pushed Authorization Requests* (PAR); tokens con prueba de posesión DPoP (un token robado no sirve en otro dispositivo); *access tokens* de 5 minutos y *refresh tokens* rotativos; MFA adaptativo por riesgo; passkeys / FIDO2 como segundo factor; huella o Face ID solo para desbloquear localmente el *refresh token*, nunca para enviar datos biométricos al servidor.

**Dónde se valida DPoP.** El *JWT Authorizer* estándar de API Gateway solo valida la firma y los claims del token, no la prueba DPoP. Por eso se usa un *Lambda Authorizer* propio que, en cada petición:

1. Valida el *access token* (firma con las claves públicas del IdP, `exp`, `aud`, *scopes*).
2. Valida la cabecera `DPoP`: firma con la clave pública que trae, método y URL (`htm`, `htu`) iguales a los de la petición y `iat` dentro de una ventana de 60 segundos.
3. Comprueba el vínculo con el token: el hash de esa clave debe coincidir con el claim `cnf.jkt` del *access token*.
4. Evita el *replay*: guarda el `jti` de cada prueba en Redis con un TTL igual a la ventana y rechaza los repetidos. Para transferencias exige además un `nonce` emitido por el servidor.

La caché de resultados del autorizador se desactiva (TTL 0), porque reutilizar una autorización dejaría pasar una prueba repetida. Para no sumar latencia solo se guardan en memoria las claves públicas del IdP, y el `jti` se registra en Redis con una operación atómica (`SET NX`). En la app móvil la clave DPoP se genera en el Secure Enclave o StrongBox y nunca sale del dispositivo. En la web la clave la tiene el BFF, que es el cliente OAuth; el navegador solo usa una cookie de sesión `HttpOnly; Secure; SameSite=Strict` y un token anti-CSRF en las peticiones que cambian datos.

![Secuencia de autenticación](../diagramas/img/06-secuencia-autenticacion.png)

---

## 8. Onboarding con reconocimiento facial

![Secuencia de onboarding](../diagramas/img/07-secuencia-onboarding.png)

1. El nuevo cliente acepta los términos y da su consentimiento explícito para tratar datos biométricos (exigido por la ley de protección de datos).
2. El SDK captura el documento (OCR y validación de seguridad) y una selfie con prueba de vida (*liveness*), que detecta fotos, videos y máscaras.
3. El proveedor biométrico compara el rostro con la foto del documento y con el Registro Civil, y entrega al banco un resultado firmado, sin imágenes.
4. Se revisan listas restrictivas (KYC/AML: PEP, OFAC, UAFE).
5. Se crea o vincula al cliente en el Core y su usuario en el Proveedor de Identidad. Se registra el dispositivo y una *passkey*.
6. El cliente define usuario y clave y activa huella o Face ID para los siguientes ingresos.

**Herramientas de industria sugeridas:** FacePhi, Jumio, Onfido o Amazon Rekognition Face Liveness. Se prefieren proveedores con certificación ISO/IEC 30107-3 (PAD) nivel 2 e iBeta.

**Métodos de ingreso posteriores:** usuario y clave + segundo factor; huella o Face ID (desbloqueo local); passkey.

#### Excepciones y tratamiento de la biometría

| Situación | Tratamiento |
|---|---|
| La prueba de vida o el cotejo fallan | Hasta 3 intentos; después la solicitud pasa a revisión manual por un analista en un plazo de 24 horas |
| Puntaje en zona gris (posible falso positivo o negativo) | Revisión manual obligatoria; los umbrales se ajustan con las métricas FAR/FRR del proveedor |
| Registro Civil o proveedor biométrico no disponibles | La solicitud queda en espera y se reintenta automáticamente; se avisa al cliente cuando pueda continuar. No se aprueba sin esa validación |
| Coincidencia en listas restrictivas | Se detiene el alta y pasa al oficial de cumplimiento |
| Cliente que no puede usar el flujo facial (accesibilidad) | Alternativa: validación por videollamada con un asesor o alta en agencia |

- **Minimización y retención:** el banco no guarda la imagen del rostro ni la plantilla biométrica; solo el resultado, el puntaje y el identificador de la verificación. Las imágenes que retiene el proveedor se eliminan en el plazo pactado en el contrato (por ejemplo 30 días), con evidencia de borrado.
- **Base legal:** consentimiento explícito y específico para el dato biométrico, con evaluación de impacto (DPIA) antes de salir a producción, como pide la LOPDP para datos sensibles.

---

## 9. Transferencias, notificaciones y auditoría

![Secuencia de transferencia](../diagramas/img/08-secuencia-transferencia.png)

- **Notificaciones (mínimo 2 canales):** push (Firebase Cloud Messaging / APNs), email (Amazon SES) y SMS (Amazon SNS o Twilio como segundo proveedor). Al tener dos proveedores de SMS no se depende de uno solo.
- **Auditoría:** cada acción (login, consulta, transferencia, cambio de datos) genera un evento con quién, qué, cuándo, desde dónde (IP, dispositivo) y el resultado. El registro se procesa de forma asíncrona: la operación solo espera a que el evento quede guardado (en el outbox o en Kafka), no a que se escriba en la base de auditoría.

### 9.1 Estados de la transferencia y resultado desconocido

El caso más delicado es que la red interbancaria procese el pago pero la respuesta se pierda por un timeout. Si en ese momento se reversa el débito, el banco pierde ese monto: el dinero llega al destino y además se devuelve al cliente. Por eso la transferencia es una máquina de estados y la compensación solo ocurre con un rechazo confirmado:

| Estado | Significado | Siguiente paso |
|---|---|---|
| PENDIENTE | Validada (límites, antifraude, *step-up*) y guardada | Debitar en el Core |
| DEBITADA | El Core confirmó el débito | Enviar a la red con la referencia única |
| COMPLETADA | La red aceptó | Notificar al cliente |
| RECHAZADA_RED | La red respondió con un código de rechazo | Compensar (reversa) y pasar a REVERSADA |
| EN_VERIFICACION | Timeout o corte: resultado desconocido | Consultar el estado en la red; si no hay respuesta, decide la conciliación |
| REVERSADA | Débito devuelto al cliente | Notificar al cliente |

- **Idempotencia de extremo a extremo:** la app envía un `Idempotency-Key`; el servicio lo guarda con restricción única y responde lo mismo si llega repetido. Hacia la red se usa una referencia única (*end-to-end id* de ISO 20022) que se repite en cada reintento, así la red tampoco procesa dos veces.
- **Consulta de estado:** en EN_VERIFICACION un proceso programado consulta a la red por la referencia, con *backoff*, durante una ventana definida. El cliente ve "en proceso" y no puede reintentar la misma operación.
- **Conciliación:** cada día se cruza el archivo de liquidación de la red con las transferencias del día. Las que siguen en EN_VERIFICACION se resuelven según ese archivo (COMPLETADA o reversa) y las diferencias generan un caso para el área de operaciones. Contabilidad cuadra los débitos del Core contra los estados finales.
- **Fuente autorizada:** MS Transferencias es dueño del estado de la transferencia; el Core, del saldo y del movimiento contable.

### 9.2 Comportamiento si el Core no está disponible

- Las consultas de datos y movimientos se sirven desde la caché, mostrando la fecha y hora de la última actualización. No se muestra un saldo disponible para operar.
- Las transferencias y pagos se rechazan con un mensaje claro y no se encolan: operar sobre un saldo que no se puede confirmar es un riesgo mayor que no operar.
- El *circuit breaker* de la capa ACL evita saturar al Core cuando se recupera.

### 9.3 Completitud de la auditoría

El origen de la acción define cómo se garantiza que su evento llegue:

| Origen | Mecanismo | Si falla |
|---|---|---|
| Cambios de datos (transferencias, beneficiarios, límites, onboarding, preferencias) | Transactional Outbox en Aurora | El *relay* reintenta hasta publicar |
| Consultas (MS Clientes y MS Movimientos, que no tienen base propia) | Evento de acceso publicado en Kafka con `acks=all` antes de responder | Se envía a una cola SQS de respaldo; si tampoco confirma, la consulta se rechaza |
| Login, cierre de sesión e intentos fallidos | Registro de eventos del Proveedor de Identidad, enviado a Kafka por un conector | El conector retoma desde la última posición leída |

- Cada evento lleva un identificador único y se particiona por cliente. Los eventos del outbox llevan además un número de secuencia por servicio.
- El consumidor de auditoría es idempotente (descarta duplicados por identificador) y detecta huecos en la secuencia; un hueco genera una alerta y una relectura desde Kafka, que guarda los eventos 7 días.
- Se monitorea el retraso (*consumer lag*) con alerta si supera un umbral; los mensajes que fallan van a una DLQ y se reprocesan.
- Una conciliación diaria compara los registros de auditoría con cada outbox y, para las consultas, con el log de accesos del API Gateway; un proceso semanal verifica la cadena de hash completa.

---

## 10. Arquitectura de acceso a datos

### 10.1 Propiedad de los datos

Cada servicio es dueño de sus datos y ningún otro los lee directamente: se accede a ellos por su API o por sus eventos. En Aurora cada servicio tiene su propio esquema y sus propias credenciales (*database per service*).

| Servicio | Datos de los que es dueño | Almacén | Consistencia |
|---|---|---|---|
| Core (existente) | Clientes, cuentas, saldos, movimientos contables | Centro de datos del banco | Fuente de verdad |
| Sistema complementario (existente) | Datos detallados del cliente | Centro de datos del banco | Fuente de verdad |
| MS Clientes / Movimientos | Ninguno propio: componen y cachean datos del Core | Redis | Eventual (TTL + invalidación CDC) |
| MS Transferencias | Transferencias, estados, claves de idempotencia, outbox | Aurora (esquema transferencias) | Fuerte (ACID) |
| MS Beneficiarios | Cuentas de terceros del cliente | Aurora (esquema beneficiarios) | Fuerte |
| MS Límites y Antifraude | Límites por cliente y canal, contadores diarios, reglas | Aurora + contadores en Redis | Fuerte en límites |
| MS Onboarding | Solicitudes de alta y resultado de la verificación (sin imágenes) | Aurora (esquema onboarding) | Fuerte |
| MS Notificaciones | Preferencias del cliente y bitácora de envíos | Aurora (esquema notificaciones) | Eventual |
| MS Auditoría | Registros de auditoría | DynamoDB + S3 Object Lock | Append-only |

**Patrones de acceso:** *Repository* (Spring Data JPA) para aislar el dominio de la base; las consultas pesadas van a las réplicas de lectura de Aurora; el histórico de movimientos usa paginación por cursor (*keyset*), que no se degrada con páginas profundas como `OFFSET`; *pool* de conexiones con RDS Proxy para soportar el autoescalado sin agotar conexiones.

**Clasificación de datos:** público, interno, confidencial y restringido. Los restringidos (número de documento, datos de contacto, resultado biométrico) se cifran a nivel de campo con KMS además del cifrado del disco y se enmascaran en logs. Las transacciones y la auditoría se conservan 15 años en formato digital, el plazo que fija el artículo 225 del Código Orgánico Monetario y Financiero (COMF) para los archivos contables; se aplica el mismo a la auditoría por prudencia. Los datos de solicitudes de alta rechazadas se eliminan al cumplir su plazo.

### 10.2 Persistencia para clientes frecuentes (patrones de diseño)

**Propuesta: Cache-Aside + invalidación por eventos (CDC) + modelo de lectura (CQRS ligero).**

| Componente | Rol |
|---|---|
| MS Clientes / Movimientos | Aplican *cache-aside*: leen de Redis; si no hay dato, leen del Core y lo guardan |
| ElastiCache Redis (Multi-AZ, Global Datastore) | Guarda el perfil y los últimos movimientos de los clientes frecuentes, con TTL |
| Debezium / CDC → Kafka | Publica los cambios del Core para invalidar o actualizar la caché |
| Política de "frecuente" | Contador de accesos (ventana de 30 días); solo esos clientes se precargan al iniciar sesión (*refresh-ahead*) |

**Alternativas evaluadas:** *Read-Through* (acopla la caché a la fuente; más difícil de controlar); réplica completa del Core en la nube (cara y con riesgo de inconsistencia); caché local en memoria (no se comparte entre réplicas). Se elige *cache-aside* por su simplicidad y control, y CDC para evitar datos desactualizados.

#### Reglas de la caché

- Se guarda: perfil básico (TTL 10 min) y los últimos 50 movimientos (TTL 2 min). No se guarda: el saldo para operar (siempre se lee del Core antes de transferir), tokens, datos biométricos ni datos de tarjeta.
- Las claves usan el identificador interno del cliente, nunca el número de documento. Redis tiene cifrado en tránsito y en reposo, autenticación por usuario (ACL de Redis) y no es accesible fuera de la VPC.
- Si la invalidación por CDC falla, el TTL corto limita cuánto tiempo puede verse un dato viejo; el retraso del CDC se monitorea con alerta.
- Si el Core no está disponible se aplica lo descrito en la sección 9.2.

---

## 11. Infraestructura en AWS, alta disponibilidad y recuperación ante desastres

| Capacidad | Implementación |
|---|---|
| Alta disponibilidad (HA) | Todo se despliega en 3 zonas de disponibilidad: EKS, Aurora (writer + réplicas), Redis Multi-AZ, MSK con 3 brokers |
| Tolerancia a fallos | Circuit Breaker, reintentos con backoff, colas DLQ, Saga con compensaciones, idempotencia |
| Recuperación ante desastres (DR) | Warm standby en una segunda región: Aurora Global Database (replicación < 1 s), DynamoDB Global Tables, Redis Global Datastore, MSK Replicator para los eventos y replicación entre regiones de S3; Route 53 con *health checks* para conmutar |
| Eventos tras una conmutación | MSK Replicator es asíncrono, así que los últimos segundos podrían no haberse copiado. Los *relays* vuelven a publicar los eventos recientes desde el outbox replicado en Aurora, y los consumidores descartan los duplicados |
| RPO / RTO | Objetivo < 1 min / < 15 min, por validar en simulacros de DR trimestrales |
| Auto-healing | *Liveness/readiness probes* en Kubernetes, ReplicaSets, HPA y Karpenter; Aurora y MSK reemplazan nodos caídos solos |
| Baja latencia | CloudFront en el borde, región cercana a los usuarios, caché Redis, conexiones persistentes y gRPC interno |
| Conectividad al Core | 2 enlaces Direct Connect redundantes + VPN IPSec de respaldo |
| Copias de seguridad | AWS Backup con copias entre regiones y *point-in-time recovery* |

![Infraestructura AWS](../diagramas/img/09-infraestructura-aws.png)

---

## 12. Seguridad

- **Perímetro:** AWS WAF (OWASP Top 10, *bot control*, *rate limiting*), Shield Advanced contra DDoS.
- **Red:** VPC con subredes privadas, *security groups* mínimos, VPC Endpoints/PrivateLink; ningún microservicio es público.
- **Identidad:** OAuth 2.0/OIDC, DPoP, MFA, *step-up*, principio de menor privilegio con IAM Roles for Service Accounts (IRSA).
- **Datos:** TLS 1.2+ (preferente 1.3) en tránsito; cifrado en reposo con KMS (llaves administradas por el banco); Secrets Manager con rotación; enmascaramiento de cuentas y datos personales en logs.
- **Aplicaciones:** SAST, DAST, análisis de dependencias (SCA) y de imágenes en el pipeline; *pentesting* periódico; OWASP ASVS y MASVS.
- **Detección:** GuardDuty, Security Hub, CloudTrail, AWS Config y un SIEM.

## 13. Monitoreo y excelencia operativa

- **Observabilidad:** OpenTelemetry para métricas, logs y trazas distribuidas → CloudWatch, X-Ray, Amazon Managed Grafana/Prometheus y OpenSearch.
- **SLO y alertas:** SLO por servicio (disponibilidad, latencia p95, errores); alertas por *burn rate* integradas con PagerDuty/Opsgenie; *runbooks* por alerta.
- **Monitoreo de negocio:** transferencias por minuto, tasa de rechazo, notificaciones no entregadas.
- **Operación:** infraestructura como código con Terraform; CI/CD con GitHub Actions y GitOps con Argo CD; despliegues canary / blue-green; *chaos engineering* con AWS Fault Injection Service; *postmortems* sin culpables.

## 14. Gestión de costos (FinOps)

- Autoescalado (HPA + Karpenter) e instancias Graviton (≈ 20 % más baratas); *Savings Plans* para la carga base y *Spot* para entornos no productivos.
- Región secundaria en *warm standby* (capacidad mínima) en vez de activo-activo completo: buen equilibrio entre costo y RTO.
- Caché para reducir llamadas al Core; ciclos de vida en S3 (Glacier para auditoría antigua).
- Etiquetado por servicio, presupuestos y alertas con AWS Budgets y Cost Explorer.

### 14.1 Dimensionamiento y costo estimado

Supuestos de carga: 500 000 clientes digitales, 40 000 sesiones concurrentes en hora pico, 400 peticiones por segundo de consulta y 30 transferencias por segundo en los picos de quincena y fin de mes, unos 250 millones de llamadas al API Gateway por mes.

| Componente (región principal) | Dimensionamiento inicial | Costo mensual aprox. (USD) |
|---|---|---|
| EKS | Plano de control + 6 a 12 nodos Graviton (m7g.xlarge) con autoescalado | 1 300 |
| Aurora PostgreSQL | 1 escritor + 2 réplicas (r7g.large), almacenamiento e I/O | 900 |
| ElastiCache Redis | 3 nodos r7g.large Multi-AZ | 500 |
| Amazon MSK | 3 brokers m7g.large + almacenamiento (7 días) | 600 |
| API Gateway + Lambda Authorizer | ~250 M peticiones REST, autorizador sin caché | 1 000 |
| CloudFront + WAF | CDN de la SPA y reglas administradas | 400 |
| Shield Advanced | Protección DDoS con soporte de respuesta (costo fijo) | 3 000 |
| DynamoDB + S3 (auditoría) | Escrituras bajo demanda + archivo con Object Lock | 300 |
| Direct Connect + NAT | 2 puertos de 1 Gbps + transferencia de datos | 800 |
| Observabilidad | CloudWatch, X-Ray, Managed Grafana/Prometheus | 800 |
| Seguridad | GuardDuty, Security Hub, KMS, Secrets Manager | 400 |
| Notificaciones | Push sin costo, SES; SMS solo como respaldo | 600 |
| Subtotal región principal | | 10 600 |
| Región secundaria (*warm standby*, ~30 % de capacidad) | Réplicas de datos, MSK con Replicator y nodos mínimos | 3 600 |
| Total estimado | | ~14 200 |

Es una estimación propia de orden de magnitud para comparar rubros y decidir el alcance; antes de aprobar presupuesto debe validarse en AWS Pricing Calculator con la región y los volúmenes reales. No incluye impuestos, plan de soporte de AWS, ambientes de desarrollo y pruebas (que con Spot y apagado nocturno suman cerca de un 25 % adicional) ni el proveedor biométrico, que cobra por verificación. Con *Savings Plans* a un año el cómputo baja entre 25 % y 30 %. El rubro más alto, Shield Advanced, se puede posponer si el banco ya tiene un servicio anti-DDoS contratado.

### 14.2 Justificación de la complejidad y adopción por fases

La arquitectura objetivo tiene varias piezas, pero no todas se necesitan el primer día. Se propone llegar a ella por fases, y cada pieza entra cuando hay una razón medible:

| Fase | Alcance | Simplificaciones |
|---|---|---|
| 1. Lanzamiento | Consultas, transferencias propias, notificaciones y auditoría | Beneficiarios y Límites como módulos dentro de MS Transferencias (monolito modular por dominio); sin malla de servicios (mTLS con certificados de ACM Private CA); MSK Serverless; DR con *pilot light* |
| 2. Transferencias interbancarias y onboarding | Red interbancaria, onboarding biométrico | Se activa el *warm standby* antes de abrir las interbancarias, porque ahí el RTO es crítico |
| 3. Escala | Más de ~10 servicios o varios equipos | Se separan Beneficiarios y Límites, se incorpora Istio y MSK aprovisionado |

**Por qué Kafka y no solo SQS/SNS o EventBridge:** la auditoría y la conciliación necesitan volver a leer eventos (*replay*) durante días; el orden por cliente importa para la secuencia de auditoría; y un mismo evento lo consumen varios servicios (notificaciones, auditoría, antifraude, analítica). SQS/SNS no permite relectura ni orden por clave con varios consumidores, y EventBridge tiene archivo y *replay*, pero sin orden garantizado. SQS sí se usa donde basta una cola simple: la DLQ de notificaciones.

---

## 15. Decisiones de arquitectura (ADR) con justificación

| # | Decisión | Justificación | Alternativas evaluadas |
|---|---|---|---|
| 1 | Microservicios por dominio | (1) Cada dominio escala y se despliega por separado; (2) un fallo queda aislado; (3) permite equipos autónomos | Monolito modular: más simple, pero escala todo junto y un fallo afecta a todo |
| 2 | Amazon API Gateway como capa de integración | (1) *Throttling*, versionado y punto de extensión para el autorizador (token y DPoP) administrados; (2) un único punto de control y auditoría; (3) integración nativa con WAF y VPC Link | Kong / Apigee: más flexibles pero con más operación o costo |
| 3 | BFF para la SPA | (1) Los tokens no quedan expuestos en el navegador (recomendación IETF para apps de navegador); (2) adapta las respuestas a la web | Tokens en el navegador: vulnerable a XSS |
| 4 | Authorization Code + PKCE + DPoP | (1) Es el flujo recomendado por OAuth 2.1 y RFC 9700; (2) DPoP evita reutilizar tokens robados; (3) compatible con el IdP existente | Implicit y ROPC: inseguros y deprecados |
| 5 | Angular para la web | (1) Framework completo y opinado, ideal para equipos grandes; (2) TypeScript estricto y soporte de largo plazo; (3) seguridad integrada (sanitización, protección XSS) | React: muy flexible, pero requiere elegir y mantener más librerías |
| 6 | Flutter para móvil | (1) Un solo código para iOS y Android con rendimiento casi nativo (motor propio de renderizado); (2) interfaz idéntica en ambas plataformas; (3) usado en banca (por ejemplo Nubank) | React Native: reutiliza conocimiento de JavaScript, pero depende más de librerías puente y su UI varía entre plataformas |
| 7 | Arquitectura orientada a eventos (Kafka / MSK) | (1) Desacopla notificaciones y auditoría de la transacción; (2) persistente y reprocesable; (3) un mismo evento sirve a varios consumidores | SQS/SNS: más simple, pero sin reprocesamiento ni orden por partición; EventBridge: tiene *replay*, pero sin orden garantizado |
| 8 | Saga + Transactional Outbox | (1) Consistencia entre Core, red interbancaria y base local sin transacciones distribuidas; (2) ningún evento se pierde | 2PC (two-phase commit): bloquea recursos y no lo soportan los sistemas externos |
| 9 | Anti-Corruption Layer + Circuit Breaker | (1) Aísla el modelo heredado del Core; (2) evita fallos en cascada | Llamar al Core desde cada servicio: alto acoplamiento |
| 10 | Cache-Aside con Redis + CDC | (1) Latencia < 50 ms para clientes frecuentes; (2) menos carga sobre el Core; (3) invalidación por eventos | Read-Through, réplica completa del Core |
| 11 | Auditoría append-only en DynamoDB + S3 Object Lock | (1) Alta escritura a bajo costo; (2) inmutabilidad (WORM) exigida por los reguladores; (3) integridad comprobable con hash encadenado | Tablas en la BD transaccional: mezcla cargas y permite modificar registros |
| 12 | EKS (Kubernetes) | (1) *Auto-healing* y autoescalado; (2) portabilidad y malla de servicios (mTLS) | ECS Fargate: menos operación, pero menos control de la malla |
| 13 | Warm standby multirregión | (1) Cumple RTO < 15 min; (2) costo menor que activo-activo | Activo-activo: más caro y complejo; *backup & restore*: RTO de horas |

---

## 16. Consideraciones normativas

| Norma / estándar | Aplicación en la solución |
|---|---|
| Ley Orgánica de Protección de Datos Personales (LOPDP, Ecuador) | Consentimiento explícito (sobre todo para datos biométricos, que son sensibles); minimización; derechos ARCO; notificación de brechas; evaluación de impacto (DPIA) |
| LOPDP: transferencia internacional de datos | Las regiones de AWS propuestas están en Estados Unidos, así que los datos personales salen del país. Se requiere definir la garantía aplicable (nivel adecuado reconocido o garantías contractuales con AWS), informarlo al titular e incluirlo en la DPIA. Los datos maestros siguen en el Core, en Ecuador, y a la nube solo va lo necesario |
| Código Orgánico Monetario y Financiero (art. 225) | Archivos contables y respaldos: 10 años en físico y 15 años en formato digital |
| Normas de la Superintendencia de Bancos (seguridad de la información, riesgo operativo, canales electrónicos) | MFA, notificación de cada transacción, registro de auditoría, continuidad del negocio y DR |
| Normativa contra lavado de activos (UAFE) | KYC en el onboarding, revisión de listas restrictivas, monitoreo de transacciones inusuales |
| PCI DSS v4.0 | Si se procesan datos de tarjetas: segmentación, cifrado y tokenización |
| ISO/IEC 27001 y 27701 | Sistema de gestión de seguridad y de privacidad |
| OWASP ASVS / MASVS / API Security Top 10 | Requisitos de seguridad de web, móvil y APIs |
| FAPI 2.0 (OpenID Foundation) | Perfil de seguridad OAuth para APIs financieras |
| ISO/IEC 30107-3 | Detección de ataques de presentación en la biometría facial |
| GDPR (referencia) | Si hay clientes en la Unión Europea |

## 17. Evolución futura

La arquitectura permite agregar sin cambiar lo existente: Open Banking (exponiendo APIs a terceros desde el mismo API Gateway), nuevos canales de notificación (WhatsApp), nuevos tipos de pago (*Strategy*), y analítica o detección de fraude con *machine learning* consumiendo los mismos eventos de Kafka.

**Entregables de la fase de diseño detallado:** contratos OpenAPI y esquemas versionados de eventos (con registro de esquemas), modelo de amenazas STRIDE, matriz de cumplimiento con controles y responsables, *runbook* de conmutación de región con simulacros cronometrados para validar el RPO y RTO, y plan de pruebas de carga y resiliencia con criterios de aceptación.
