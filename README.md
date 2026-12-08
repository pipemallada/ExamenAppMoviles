<div align="center">

# Red Textil Circular

### Gestión de Perfil, Catálogo Gráfico y Contactos para la Red Textil Circular

App móvil Android para la **Fundación Textil Circular** (Región de Valparaíso)

Examen Transversal · DSY1105 Desarrollo de Aplicaciones Móviles · Duoc UC Viña del Mar · Sección 003D · Equipo 3

**[Descargar el APK firmado](RedTextilCircular-release.apk)** · **[Código fuente de la app y del microservicio](https://github.com/pipemallada/FundacionTextil26)**

</div>

---

## 1. Integrantes

| Integrante |
|---|
| Luis Felipe Mallada |
| Cristóbal Stenger |
| Alex Aburto |
| Cristóbal Ramos |

**Docente:** Nancy Beatriz Bernal Sanchez

---

## 2. El caso

La **Fundación Textil Circular** administra el *Directorio Textil Circular*, que conecta a **más de 980 emprendedoras textiles** de las 16 regiones de Chile con personas que buscan sus servicios. Las emprendedoras trabajan en siete rubros: suprarreciclaje (upcycling), reparación y ajustes, segunda mano, arriendo de prendas, talleres, accesorios y tejido.

Hoy el directorio funciona con **Google Forms, Google Sheets y Apps Script dentro de un sitio WordPress**, y eso genera cinco problemas:

| Problema | Qué pasa hoy |
|---|---|
| **Fichas invisibles** | Al cambiar de región en el formulario se crean varias columnas de comuna. La ficha queda con la comuna en la columna equivocada y deja de aparecer en las búsquedas. |
| **Enlaces rotos** | Nada se valida: muchos números de WhatsApp y cuentas de Instagram están mal escritos y el cliente no logra contactar. |
| **Sin fotos** | La emprendedora depende de Instagram para mostrar su trabajo; el directorio no tiene catálogo propio. |
| **Sin trazabilidad** | No se sabe cuántas personas buscan ni cuántas contactan a cada emprendedora, por región o por rubro. |
| **Gestión manual** | Las altas, bajas, correcciones y correos de bienvenida los hace a mano la administradora. |

Además, muchas emprendedoras trabajan en **zonas rurales con mala señal** y usan **celulares de gama media o baja**, y sus datos personales deben protegerse según la **Ley 19.628** y la **Ley 21.719**.

El sistema tiene tres tipos de usuarias:

- **Emprendedora:** se registra, mantiene su ficha y su catálogo, y responde consultas.
- **Cliente:** busca emprendimientos por región, comuna y rubro, y los contacta.
- **Administradora:** revisa y aprueba fichas, mira métricas y supervisa los correos automáticos.

---

## 3. La solución propuesta

Una **app Android *offline-first*** (Kotlin + Jetpack Compose) conectada a un **microservicio propio en Spring Boot** con base de datos, que además consume una **API externa** de indicadores económicos. Todo se guarda primero en el teléfono, así la app funciona sin señal, y se sincroniza con el microservicio apenas hay conexión.

### 3.1 Cómo responde a cada problema

| Problema | Respuesta de la app |
|---|---|
| Fichas invisibles | La región y la comuna se eligen de listas oficiales (16 regiones y 346 comunas). Al cambiar la región, la comuna se reinicia. Las 982 fichas antiguas se **depuran e integran** sin pedir un nuevo registro. |
| Enlaces rotos | Cada dato se valida al escribirlo: RUT con dígito verificador, correo, teléfono +569, Instagram y sitio web. Los botones de WhatsApp e Instagram solo abren enlaces válidos. |
| Sin fotos | **Catálogo fotográfico** propio: la foto se toma con la cámara o se elige de la galería y se **comprime** (1080 px, JPEG al 75 %) para subirla rápido con mala señal. |
| Sin trazabilidad | Se registran las búsquedas y los clics de contacto, y la administradora ve **métricas por las 16 regiones y los 7 rubros**. |
| Gestión manual | La administradora aprueba, observa o da de baja fichas desde la app, y los **correos automáticos** de bienvenida, confirmación y aprobación se envían solos. |
| Mala señal | Modo sin señal: los cambios quedan en el teléfono como “por enviar” y se **sincronizan solos** al volver la conexión. |

### 3.2 Funcionalidades por perfil

La barra superior tiene un **selector de perfil** para cambiar entre los tres modos.

- **Modo Emprendedora**
  - Registro con validación visual campo a campo y consentimiento de privacidad.
  - Ficha de **32 campos** en 5 secciones, con preguntas que aparecen según las respuestas (formalización, atención presencial, donaciones, talleres, arriendo) y un máximo de 2 rubros.
  - Catálogo de trabajos: crear, ver, editar y eliminar, con foto.
  - Bandeja de consultas: recibirlas, responderlas, marcarlas y eliminarlas, con acceso directo a WhatsApp.
- **Modo Directorio Cliente**
  - Búsqueda por texto con filtros de región, comuna y rubro.
  - Tarjeta **Indicadores del día** (dólar, euro y UF) de la API externa **mindicador.cl**.
  - Ficha ampliada con galería y **precios convertidos a dólares**, contacto por WhatsApp o Instagram y formulario de consulta.
- **Modo Administradora**
  - Gestión de fichas: aprobar, observar con una nota o dar de baja, con revisión de consistencia.
  - Integración del dataset histórico de 982 emprendimientos.
  - Métricas de búsquedas y contactos, y seguimiento de los correos automáticos.

### 3.3 Capturas de pantalla

| Directorio del cliente | Detalle del emprendimiento | Catálogo de la emprendedora | Gestión de fichas |
|:---:|:---:|:---:|:---:|
| <img src="capturas/directorio.png" width="200" alt="Directorio con la tarjeta de indicadores del día"> | <img src="capturas/detalle.png" width="200" alt="Detalle de un emprendimiento con precios en dólares"> | <img src="capturas/catalogo.png" width="200" alt="Catálogo de trabajos de la emprendedora"> | <img src="capturas/admin.png" width="200" alt="Gestión de fichas de la administradora"> |
| Búsqueda con filtros y la tarjeta de **indicadores del día** de mindicador.cl. | Datos del taller y catálogo con el precio en pesos y **≈ US$**. | Trabajos con foto, botones para editar o eliminar y **Actualizar** desde el servidor. | Fichas pendientes con su revisión de consistencia y las acciones **Aprobar**, **Observar** y **Dar de baja**. |

La franja verde superior muestra los cambios guardados en el teléfono que aún no se envían al microservicio, con el botón **Sincronizar**.

### 3.4 Diagramas

#### Arquitectura de la solución

La app sigue el patrón **MVVM**: las pantallas solo muestran el estado, los ViewModels aplican la lógica y las validaciones, y los repositorios deciden de dónde vienen los datos.

```mermaid
flowchart TB
    subgraph APP["App Android"]
        UI["Pantallas<br/>Compose · Material 3"] --> VM["ViewModels<br/>StateFlow"] --> REP["Repositorios"] --> ROOM[("Room<br/>base local")]
    end
    subgraph MS["Microservicio Spring Boot"]
        CTRL["Controllers REST<br/>fichas · catálogo · consultas<br/>métricas · correos · histórico"] --> SRV["Services<br/>reglas de negocio"] --> JPA["Spring Data JPA"] --> H2[("Base de datos H2")]
    end
    EXT["API externa<br/>mindicador.cl"]
    REP -->|"Retrofit · HTTP/JSON"| CTRL
    REP -->|"Retrofit · HTTPS"| EXT
```

#### Sincronización con y sin señal

Ejemplo: la emprendedora publica un trabajo con foto.

```mermaid
sequenceDiagram
    actor E as Emprendedora
    participant APP as App (ViewModel y repositorio)
    participant ROOM as Room (teléfono)
    participant MS as Microservicio Spring Boot
    participant DB as Base de datos H2
    E->>APP: Guarda un trabajo con foto
    APP->>ROOM: Lo guarda como "por enviar"
    alt Hay señal
        APP->>MS: POST /api/catalogo
        MS->>DB: Guarda el trabajo
        MS-->>APP: 201 Created (id del servidor)
        APP->>MS: POST /api/catalogo/{id}/foto (foto comprimida)
        APP->>ROOM: Lo marca como sincronizado
    else Sin señal
        APP-->>E: Muestra "Por enviar"
        Note over APP,MS: Al volver la señal, la app envía sola todo lo pendiente
    end
```

#### Modelo de datos del microservicio

Cada trabajo, consulta e interacción guarda en `ficha_id` el identificador de la ficha a la que pertenece. Las búsquedas del directorio se registran como interacciones sin ficha.

```mermaid
erDiagram
    FICHA ||--o{ FICHA_RUBRO : "rubros (máximo 2)"
    FICHA ||--o{ PUBLICACION : "catálogo"
    FICHA ||--o{ CONSULTA : "recibe"
    FICHA |o--o{ INTERACCION : "contactos y búsquedas"
    FICHA {
        bigint id PK
        string nombre_emprendedora
        string rut
        string nombre_comercial
        string region
        string comuna
        string estado
    }
    FICHA_RUBRO {
        bigint ficha_id FK
        string rubro
    }
    PUBLICACION {
        bigint id PK
        bigint ficha_id
        string titulo
        string categoria
        int precio_referencial
        string url_foto
    }
    CONSULTA {
        bigint id PK
        bigint ficha_id
        string nombre_cliente
        string mensaje
        string estado
        string respuesta
    }
    INTERACCION {
        bigint id PK
        bigint ficha_id
        string tipo
        string region
        string rubro
    }
    CORREO {
        bigint id PK
        string destinatario
        string asunto
        string tipo
        string estado
    }
    FICHA_HISTORICA {
        bigint id PK
        string id_historico
        string nombre_comercial
        string region
        string rubros
    }
```

### 3.5 Flujo de navegación

La app abre en **Mi perfil** (modo Emprendedora). Con el selector de perfil de la barra superior se cambia de modo, y en cada modo la barra inferior lleva a sus pestañas.

```mermaid
flowchart TB
    SEL{{"Selector de perfil · barra superior"}}
    SEL -->|"al abrir la app"| PERFIL
    SEL --> DIR
    SEL --> AF

    subgraph EMP["Modo Emprendedora"]
        PERFIL["Mi perfil"] -->|"Crear mi cuenta nueva"| REG["Registro"]
        REG -->|"Cuenta creada"| PERFIL
        PERFIL --> FICHA["Mi ficha<br/>32 campos"]
        PERFIL --> CAT["Catálogo"]
        CAT -->|"Nuevo trabajo / Editar"| PUB["Formulario del trabajo<br/>cámara o galería"]
        PUB -->|"Guardar"| CAT
        PERFIL --> BAN["Consultas<br/>bandeja"]
        NOTI(["Notificación de<br/>nueva consulta"]) -.-> BAN
    end

    subgraph CLI["Modo Directorio Cliente"]
        DIR["Buscar<br/>directorio + indicadores"] -->|"Abrir emprendimiento"| DET["Detalle<br/>galería y precios US$"]
        DET -->|"Enviar consulta"| CON["Formulario de consulta"]
        CON -->|"Ver mis consultas"| MIS["Mis consultas"]
        DET -->|"WhatsApp / Instagram"| EXTERNA(["App externa"])
    end

    subgraph ADM["Modo Administradora"]
        AF["Fichas<br/>aprobar · observar · baja"] --- MET["Métricas<br/>región y rubro"] --- COR["Correos<br/>automáticos"]
    end
```

**Flujos principales, paso a paso:**

1. **La emprendedora publica un trabajo:** Mi perfil → elige su cuenta → Catálogo → *Nuevo trabajo* → toma la foto → completa los datos → *Guardar* → el trabajo aparece en su catálogo y se envía al microservicio.
2. **El cliente contacta a una emprendedora:** Buscar → filtra por región, comuna o rubro → abre un emprendimiento → revisa la galería y los precios → *Enviar consulta por formulario* (o WhatsApp) → la emprendedora recibe una notificación.
3. **La emprendedora responde:** la notificación abre la bandeja de Consultas → *Actualizar* → escribe la respuesta → *Guardar*.
4. **La administradora aprueba una ficha nueva:** selector de perfil → Administradora → Fichas → revisa la consistencia → *Aprobar* → se envía el correo de aprobación y la ficha aparece en el directorio.

---

## 4. Tecnologías

| Parte | Tecnologías |
|---|---|
| App Android | Kotlin 2.0, Jetpack Compose (Material 3), Navigation Compose, ViewModel + StateFlow, Room, Retrofit + Gson, Coroutines, Coil |
| Microservicio | Spring Boot 3.5 (Java 17), Spring Web, Spring Data JPA, Bean Validation, base de datos H2 |
| API externa | mindicador.cl (dólar, euro y UF del día) |
| Calidad | 173 pruebas unitarias de ViewModel y Repository (JUnit + MockK) con 99,2 % de cobertura (Kover), y 12 pruebas del microservicio (MockMvc) |

---

## 5. APK firmado

| Dato | Detalle |
|---|---|
| **Archivo** | [`RedTextilCircular-release.apk`](RedTextilCircular-release.apk) |
| **Versión** | 1.0.0 (versionCode 1) · build *release* optimizado con R8 |
| **Paquete** | `cl.duoc.redtextil` |
| **Compatibilidad** | Android 7.0 (API 24) o superior · `targetSdk 35` |
| **Firma** | APK Signature Scheme v2, con la llave del equipo (alias `redtextil`, RSA 2048) |
| **Certificado** | CN=Red Textil Circular, OU=Equipo 3 Seccion 003D, O=Duoc UC, L=Vina del Mar, ST=Valparaiso, C=CL |

Huella SHA-256 del certificado:

```
73:37:00:FD:62:19:B3:38:4C:4E:0A:EA:FC:2E:CD:69:BF:DE:2A:75:75:7A:00:CB:3F:6B:52:22:0A:12:7D:17
```

**Cómo probarlo:**

1. Descargar el APK e instalarlo en un emulador (arrastrándolo a su ventana) o en un teléfono con Android 7.0 o superior (permitiendo instalar apps de origen desconocido). Si ya hay una versión de desarrollo instalada, desinstalarla primero: tiene otra firma.
2. La app funciona de inmediato con cuentas de demostración guardadas en el teléfono. La tarjeta de indicadores necesita internet.
3. Para sincronizar con el microservicio, levantarlo desde el [repositorio del código](https://github.com/pipemallada/FundacionTextil26) (carpeta `backend`, comando `.\mvnw.cmd spring-boot:run`). Desde el emulador, la app lo encuentra en `http://10.0.2.2:8080/api/`.

<!-- Video (opcional, hasta 120 segundos): agregar aquí el enlace, por ejemplo [Ver video demostrativo](https://...) -->
