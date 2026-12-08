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
| ¿Cubre mis requisitos? | **Los 8**: reserva, carta editable al momento, página de cultura, carta en menos de 2 s y backend Java (REST-03) | Cubre reserva y carta, pero la página de cultura y el cambio de precio en vivo habría que montarlos; además el backend no sería Java y **rompe el REST-03** |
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

> **Guía.** Todo lo que necesitas: personas, equipos, programas y servicios. Con cantidades.

| Recurso | Tipo (personal / material) | Cantidad | Para qué parte |
|---|---|---|---|
| [RELLENAR] | | | |

## 6. Presupuesto (CE 2f)

> **Guía.** Una fila por cada recurso del apartado 5, aunque cueste 0 €.

| Concepto | Cantidad | Precio por unidad | Total | Enlace del precio, fecha y estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| [RELLENAR] | | | | |
| **Total** | | | **[RELLENAR] €** | |

## 7. Financiación (CE 2g)

> **Guía.** Cuánto dinero hace falta para ponerlo en marcha y de dónde sale.

**Dinero necesario para empezar:** [RELLENAR] €

| Origen del dinero | Cantidad | Condiciones |
|---|---|---|
| [RELLENAR] | | |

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
    U["[Persona que lo usa]"] --> W["[Parte web: tecnología]"]
    W --> S["[Servidor: tecnología]"]
    S --> B[("[Base de datos]")]
```

**Cómo leerlo:** [RELLENAR: 1 o 2 frases]

#### 8.2.2 Datos

```mermaid
erDiagram
    ENTIDAD_A ||--o{ ENTIDAD_B : "tiene"
    ENTIDAD_A {
        int id
        string nombre
    }
    ENTIDAD_B {
        int id
        date fecha
    }
```

**Cómo leerlo:** [RELLENAR]

#### 8.2.3 Interfaz

| Pantalla | Quién la usa | Qué se ve y qué se puede hacer | Requisitos |
|---|---|---|---|
| [RELLENAR] | | | |

```mermaid
flowchart LR
    P1["[Pantalla 1]"] -->|"[botón o acción]"| P2["[Pantalla 2]"]
```

**Cómo leerlo:** [RELLENAR]

## 9. Calidad a controlar (CE 2i)

> **Guía.** Tres aspectos o más. El umbral es el mínimo que aceptas.

| Aspecto | Umbral | Cómo lo voy a medir |
|---|---|---|
| Accesibilidad | [RELLENAR] | |
| Rendimiento | [RELLENAR] | |
| Seguridad | [RELLENAR] | |
