# 02 · Diseño de mi proyecto (RA2)

> **Plantilla.** Se entrega con **H2, el 21-ene-2027**. La rellenas en dos semanas: apartados **1 a 4** y el **contexto** del 8 (26-nov a 3-dic), y el resto (3 a 10-dic).
> Cómo se hace: guía **H2-A** del repositorio del curso. Borra los bloques «Guía» al rellenar.
> Tu repositorio es público: no escribas claves ni datos personales.

## 1. Información recopilada (CE 2a)

Cuatro temas, cada uno con dos fuentes independientes:

| Tema | Qué he averiguado | Enlace | Fecha de acceso | Estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| **Qué ofrece la competencia** (reservas y carta) | Gastrochigre publica carta, eventos y una página de reservas con formulario (nombre, teléfono, fecha y hora, número de personas); el restaurante confirma después | [gastrochigre.com/reservas](https://gastrochigre.com/reservas/) | 2026-12-08 | `leído` |
| | Entre Dos Mons publica menús y cheques regalo para packs gastronómicos, y también deja reservar online | [entredosmons.es](https://entredosmons.es/) | 2026-11-26 | `leído` |
| **Cuánto cuestan las plataformas de reserva** | TheFork cobra suscripción (~30 €/mes) y además 2-4 € por comensal | [ZUI Technology, 2026-09-19](https://www.zuitechnology.com/es/blog/comisiones-thefork) | 2026-11-26 | `leído` |
| | CoverManager cobra una cuota mensual (unos 150 €) | [covermanager.com](https://www.covermanager.com/) | 2026-12-02 | `leído` |
| **Datos personales de quien reserva** | El RGPD obliga a informar al cliente y a no guardar más datos de los necesarios | [RGPD](https://www.boe.es/buscar/doc.php?id=DOUE-L-2016-80807) | 2026-12-03 | `leído` |
| | La LO 3/2018 completa al RGPD en España y añade derechos como la supresión | [LO 3/2018](https://www.boe.es/buscar/act.php?id=BOE-A-2018-16673&p=20251227&tn=0) | 2026-12-03 | `leído` |
| **Dónde publicar la web con 0 €** | Render: plan Hobby 0 $/mes y servicio web gratis con 512 MB de RAM y 5 GB de tráfico al mes | [render.com/pricing](https://render.com/pricing) | 2026-12-08 | `leído` |
| | Railway: plan Free 0 $/mes con 5 $ de consumo al mes; los servicios se duermen a los 5-10 minutos sin tráfico y despiertan con la siguiente visita | [railway.com/pricing](https://railway.com/pricing) | 2026-12-08 | `leído` |

## 2. Viabilidad técnica (CE 2b)

| Criterio | Alternativa A: app web a medida (Java + Spring Boot + MySQL, publicada en Render) | Alternativa B: TastyIgniter instalado y adaptado |
|---|---|---|
| ¿La sé usar o la veo en el ciclo? | **Sí**: Java, SQL, HTML, CSS y JavaScript se dan en DWES, DWEC y DIW | **No**: es PHP con Laravel, y eso no lo he cursado |
| Coste | **0 €**: Spring Boot, MySQL, Render y Thymeleaf son gratuitos; el coste es mi tiempo | 0 € de licencia (MIT), pero TastyIgniter **no da hosting**: habría que buscar uno con PHP y MySQL por mi cuenta |
| ¿Cubre mis requisitos? | **Los 10**: reserva, carta editable al momento, página de cultura, carta en menos de 2 s, backend Java (REST-03), login del dueño (RF-05) y web publicada (REST-04) | Cubre reserva y carta, pero la página de cultura y el cambio de precio en vivo habría que montarlos; además el backend no sería Java y **rompe el REST-03** |
| Principal riesgo | El **plazo**: programar todo desde cero, y que el plan gratuito se quede corto en RAM o tráfico | Depender de un código ajeno que no domino: adaptar plantillas en PHP y resolver los fallos sin saber el lenguaje |

**Decisión y motivo:** **la A**. Es la única que cumple el REST-03 (backend Java/Spring Boot) y la que puedo defender como trabajo propio; la B resolvería antes la reserva, pero me dejaría sin el módulo y sin control del código.

*Sobre TastyIgniter: su web dice «Free & open-source · Zero commission · **Self-hosted**» y que el núcleo se instala gratis en un servidor propio. Fuente: [tastyigniter.com](https://tastyigniter.com/) · 2026-12-08 · `leído`.*

## 3. Partes del proyecto (CE 2c)

| Parte | Qué contiene | Requisitos que cubre |
|---|---|---|
| **Base de datos** (MySQL) | Tablas de platos con su descripción y precio, reservas, y horarios y mesas | RF-01, RF-02, RF-03, RF-04 |
| **Backend** (Java + Spring Boot) | Lógica y puntos de acceso: crear una reserva comprobando horario y mesa libre; leer la carta; cambiar un precio; listar las reservas del día; login del dueño con su usuario y contraseña (Spring Security) | RF-01, RF-02, RF-03, RNF-01, REST-03 |
| **Web pública** (Thymeleaf + CSS + JavaScript) | Tres páginas: reserva, carta y cultura peruana | RF-01, RF-02, RF-04, RNF-01 |
| **Panel del dueño** | Entrada con usuario y contraseña, lista de reservas del día y edición de los platos y sus precios | RF-01, RF-03 |
| **Despliegue** | Publicación de la web y de la base de datos en Render, con el plan gratuito | REST-01, REST-04 |

`REST-02` (entregar antes del 2027-06-18) no se asigna a ninguna parte: es del proyecto entero, no de una pieza.

## 4. Objetivos y alcance (CE 2d)

| Objetivo | Cómo se mide |
|---|---|
| **OBJ-01** Que un cliente reserve mesa desde la web, sin llamar por teléfono | El tutor hace una reserva desde la web y aparece en la lista del día |
| **OBJ-02** Que el cliente vea en la carta los precios que ha puesto el dueño | Con su usuario y contraseña, el dueño cambia un precio y el cambio se ve en la carta del cliente; sin sesión, el panel no deja entrar |
| **OBJ-03** Que un cliente que no conoce la gastronomía ni la cultura peruana entienda qué se sirve | 3 personas que no la conocen piden un plato en menos de 5 minutos, las 3 |

| Entra en el proyecto | No entra (y por qué) |
|---|---|
| Reserva online, comprobando horario y mesa libre | **Cobro o pago online**: en el local se cobra al terminar y una pasarela añadiría otro sistema y comisiones |
| Carta con los precios que el dueño cambia al momento | **Facturación**: no es una gestión que resuelva la web |
| Página de cultura peruana | **App móvil**: duplica el trabajo y ya se descartó en el análisis (no encaja con DAW ni DIW) |
| Panel del dueño con usuario y contraseña | **Multiidioma**: no está en los requisitos; si sobra tiempo, se puede añadir después |
| Publicación en Render con coste 0 € | **Avisos por correo o SMS**: haría falta un servicio de envío y no hay ninguno comprobado que sea gratis |

## 5. Recursos (CE 2e)

| Recurso | Tipo (personal / material) | Cantidad | Para qué parte |
|---|---|---|---|
| **Desarrollador** (el autor) | personal | 1 persona · **125 h** | Todas: base de datos, backend, web pública, panel y despliegue |
| **Ordenador portátil** | material | 1 (propiedad del autor) | Backend, web pública, panel y base de datos en local |
| **Visual Studio Code** | material | 1 instalación (gratuita) | Todo el código |
| **Java 21 y Spring Boot** | material | 1 instalación (gratuita) | Backend y panel del dueño |
| **MySQL** | material | 1 base de datos (gratuita) | Base de datos |
| **Docker Desktop** | material | 1 instalación (versión gratuita) | Base de datos en local |
| **Git y GitHub** | material | 1 cuenta (gratuita) | Repositorio y entrega |
| **Navegador web** | material | 1 | Web pública y pruebas |
| **Render** | material | 1 servicio (plan gratuito) | Despliegue, con la dirección gratuita que da el propio servicio |
| **Conexión a internet** | material | 1 | Todas las partes |

## 6. Presupuesto (CE 2f)

| Concepto | Cantidad | Precio por unidad | Total | Enlace del precio, fecha y estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| **Desarrollador** (el autor) | 125 h | 16,64 €/h | **2.080,00 €** | [BOE-A-2025-7766, XIX convenio de consultoría y TIC, anexo I](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2025-7766) · 2026-12-09 · `leído` |
| Ordenador portátil | 1 | 0 € | 0 € | Ya es del autor: no se compra |
| Visual Studio Code | 1 | 0 € | 0 € | Gratuito: [code.visualstudio.com](https://code.visualstudio.com/) · 2026-12-09 · `leído` |
| Java 21 y Spring Boot | 1 | 0 € | 0 € | Gratuito: [spring.io](https://spring.io/projects/spring-boot) · 2026-12-09 · `leído` |
| MySQL | 1 | 0 € | 0 € | Gratuito: [dev.mysql.com](https://dev.mysql.com/downloads/) · 2026-12-09 · `leído` |
| Docker Desktop | 1 | 0 € | 0 € | Versión gratuita: [docker.com](https://www.docker.com/products/docker-desktop/) · 2026-12-09 · `leído` |
| Git y GitHub | 1 | 0 € | 0 € | Cuenta gratuita: [github.com](https://github.com/) · 2026-12-09 · `leído` |
| Navegador web | 1 | 0 € | 0 € | Ya lo tiene el autor |
| Render | 1 | 0 € | 0 € | [render.com/pricing](https://render.com/pricing) · 2026-12-08 · `leído` |
| Conexión a internet | 1 | 0 € | 0 € | Ya la tiene el autor: no hay gasto nuevo |
| **Total** | | | **2.080,00 €** | |

*Cálculo del precio por hora: 29.949,83 € al año (salario base más plus convenio de 2026 de «Titulado de Grado Superior») ÷ 1.800 h de jornada anual (art. 20) = 16,64 €/h. Esa categoría es «ad personam»: solo la mantienen quienes ya la tenían antes del convenio (disposición transitoria primera); el área 3 (Programación) tiene sus propios grupos y niveles.*

## 7. Financiación (CE 2g)

**Dinero necesario para empezar:** **0 €**. El portátil, los programas, GitHub y Render ya están o son gratuitos. Los 2.080,00 € del presupuesto son las **horas del autor**: no es dinero que haya que pagar ahora.

| Origen del dinero | Cantidad | Condiciones |
|---|---|---|
| **Aportación de los dos socios** de la comunidad de bienes | 0 € (no hace falta para empezar) | Solo si aparece un gasto no previsto, como un dominio o un plan de pago; lo deciden entre los dos |

*No se cuenta con la ayuda de Gijón Impulsa: los dos plazos de 2026 están cerrados (`01-analisis.md:130-132`).*

## 8. Documentación de diseño (CE 2h)

### 8.1 Contexto: quién usa el sistema y con qué se conecta

```mermaid
flowchart LR
    C["Cliente<br/>quien reserva"] -->|"reserva, consulta la carta<br/>y lee la cultura"| W["Web pública<br/>Thymeleaf + CSS + JS"]
    D["Dueño"] -->|"entra con usuario y contraseña,<br/>ve las reservas y cambia precios"| P["Panel de gestión"]
    W --> B["Backend<br/>Java + Spring Boot"]
    P --> B
    B -->|"lee y guarda reservas, platos y precios"| DB[("Base de datos<br/>MySQL")]
    R["Render<br/>alojamiento gratis"] -.->|"donde se ejecuta"| B
```

**Cómo leerlo:** Quien reserva usa la web pública para reservar y consultar la carta y la cultura; el dueño entra en el panel con su usuario y contraseña para ver las reservas del día y cambiar precios. Las dos partes hablan con el mismo backend, que guarda todo en la base de datos. **La aplicación no se conecta a ningún servicio externo**: no cobra, no manda correos y no usa mapas ni redes sociales.

### 8.2 Partes de la aplicación, datos e interfaz

#### 8.2.1 Partes de la aplicación

```mermaid
flowchart LR
    C["Cliente<br/>navegador"] --> W["Web pública<br/>Thymeleaf + CSS + JavaScript"]
    D["Dueño<br/>navegador"] --> P["Panel del dueño<br/>Thymeleaf + Spring Security"]
    W --> S["Backend<br/>Java 21 + Spring Boot"]
    P --> S
    S --> B[("Base de datos<br/>MySQL")]
    R["Render<br/>plan gratuito"] -.->|"donde se ejecuta"| S
```

**Cómo leerlo:** El cliente y el dueño usan el navegador. La web pública y el panel están hechos con Thymeleaf, CSS y JavaScript, y el panel además pide usuario y contraseña con Spring Security. Los dos hablan con el backend de Java 21 y Spring Boot, que lee y guarda en MySQL. Todo se ejecuta en Render, con el plan gratuito.

#### 8.2.2 Datos

```mermaid
erDiagram
    MESA ||--o{ RESERVA : "se reserva en"
    HORARIO ||--o{ RESERVA : "marca el tramo"
    CATEGORIA ||--o{ PLATO : "agrupa"
    RESERVA {
        int id
        date fecha
        time hora
        int comensales
        string nombre_cliente
        string telefono
        boolean cancelada
    }
    MESA {
        int id
        int numero
        int capacidad
    }
    HORARIO {
        int id
        string dia_semana
        time apertura
        time cierre
    }
    CATEGORIA {
        int id
        string nombre
    }
    PLATO {
        int id
        string nombre
        string descripcion
        decimal precio
    }
    USUARIO {
        int id
        string usuario
        string contrasena
    }
```

**Cómo leerlo:** Una mesa tiene muchas reservas a lo largo del tiempo, y cada reserva se guarda en un tramo de horario, que es lo que permite comprobar que la hora cae dentro de la apertura (RF-01). Cada reserva apunta el día, la hora, cuántos comensales son, cómo contactar con quien reserva y si está cancelada. La carta agrupa los platos por categorías, y cada plato guarda su descripción y su precio, que es lo que el dueño cambia (RF-02 y RF-03). El usuario es la cuenta del dueño para entrar en el panel (RF-05). Platos y usuario no se relacionan con las reservas.

#### 8.2.3 Interfaz

| Pantalla | Quién la usa | Qué se ve y qué se puede hacer | Requisitos |
|---|---|---|---|
| **Reserva** | Cliente | Formulario con día, hora, comensales, nombre y teléfono; se comprueba que la hora está en el horario y que hay mesa libre | RF-01 |
| **Carta** | Cliente | Los platos agrupados por categoría, con su precio; el precio cambia sin recargar | RF-02, RF-03, RNF-01 |
| **Cultura peruana** | Cliente | Qué se sirve y qué es la gastronomía peruana | RF-04 |
| **Entrada del dueño** | Dueño | Usuario y contraseña; sin sesión no deja pasar | RF-05 |
| **Reservas del día** | Dueño | Lista de las reservas del día, con la opción de cancelarlas | RF-01, RF-05 |
| **Editar plato** | Dueño | Cambia nombre, descripción, categoría y precio de un plato | RF-02, RF-03, RF-05 |

```mermaid
flowchart LR
    M["Menú superior"] <-->|"cambiarse de página"| R["Reserva"]
    M <-->|"cambiarse de página"| C["Carta"]
    M <-->|"cambiarse de página"| CU["Cultura peruana"]
    L["Entrada del dueño<br/>dirección aparte"] -->|"usuario y contraseña"| LIS["Reservas del día"]
    LIS -->|"botón editar"| ED["Editar plato"]
    ED -->|"guardar"| LIS
```

**Cómo leerlo:** El menú superior está en las tres páginas públicas y lleva a cualquiera de ellas: reserva, carta y cultura. La entrada del dueño no aparece en ese menú: tiene su propia dirección, para que no se encuentre por casualidad. Desde ella, con usuario y contraseña, el dueño pasa a las reservas del día o a editar un plato; al guardar, vuelve a la lista de reservas.

## 9. Calidad a controlar (CE 2i)

| Aspecto | Umbral | Cómo lo voy a medir |
|---|---|---|
| Accesibilidad | Las tres páginas públicas pasan el comprobador del navegador con 90 o más | Pestaña Lighthouse del navegador, en las tres páginas |
| Rendimiento | La carta carga en menos de 2 s | Cronómetro del navegador al abrir la carta (RNF-01) |
| Seguridad | Ninguna pantalla del dueño se abre sin sesión, y la contraseña no se guarda en claro | Intento abrir cada pantalla sin entrar; miro la base de datos (RF-05) |
| Usabilidad | 3 personas que no conocen la comida peruana piden un plato en menos de 5 minutos | Pruebo con 3 personas y cronometro (RF-04 y OBJ-03) |
| Móvil | Las tres páginas públicas se ven sin desplazamiento horizontal y el menú se usa con el dedo, en una pantalla de 360 px de ancho | Modo móvil del navegador a 360×640 y la revisión de Lighthouse en móvil |
