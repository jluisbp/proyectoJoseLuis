# 01b · Estado del arte (SOTA) de mi proyecto

> **Plantilla.** En **H1 (26-nov-2026)** entregas una **versión breve** (2-3 páginas: apartados **1, 2 y 5**), junto al `01-analisis.md`. Los apartados 3, 4, 6, 7 y 8 se completan en **H2 (21-ene-2027)** hasta las **4-6 páginas** del documento final. Aquí estudias qué soluciones, **modelos de negocio** y **herramientas** existen ya para el problema que has elegido, y justificas tus decisiones con ello. Cada apartado indica el criterio de evaluación (CE) que alimenta. Borra los bloques «Guía» al rellenar.

> **Guía.** Calendario de H1: **hasta el 18-nov** preguntas de búsqueda y tabla de soluciones (apartados 1 y 2) · **hasta el 25-nov** hueco y diferenciación (apartado 5). Los apartados 3, 4, 6, 7 y 8 son de H2.
>
> **Reglas.**
>
> - Solo cuenta lo que tiene **enlace y fecha de acceso**.
> - Si usas IA para buscar, **abre cada fuente** y comprueba que existe y dice lo que te cuenta la IA. Puede inventar productos, precios o referencias. Decláralo en [`declaracion-uso-ia.md`](declaracion-uso-ia.md).
> - Usa **solo información pública** de las soluciones que estudias. **Nada** de la empresa de prácticas ni de clientes reales.
> - Compara herramientas con **los mismos criterios**, no por opinión. Salvo razón argumentada, prefiere lo que has visto en el ciclo (Java 21, Spring Boot, SQL).
> - Si algo no lo has podido comprobar, dilo en el apartado 8.

## 1. Problema y preguntas de búsqueda (CE 1c)

**Problema:** El cliente solo puede hacer reservas llamando o yendo personalmente al local.

| # | Pregunta | Dónde busqué | Fecha |
|---|---|---|---|
| P1 | ¿Qué soluciones existen para reservar mesa en un restaurante? | Buscador, Google Play | 2026-11-26 |
| P2 | ¿Cuánto cuestan? | Google (buscador web) | 2026-11-26 |
| P3 | ¿Cómo gestionan las reservas (disponibilidad de mesas, cancelaciones, avisos)? | Buscador, Google Play | 2026-11-26 |
| P4 | ¿Qué les falta? | Reseñas | 2026-11-26 |

## 2. Soluciones existentes (CE 1a, 1c, 2a)

| Solución | Para quién | Qué hace | Modelo de precio | Enlace y fecha de acceso | Estado (`leído` / `sin leer`) |
|---|---|---|---|---|---|
| TheFork (ElTenedor) | Restaurantes que quieren captar clientes nuevos | Marketplace: el cliente busca y reserva; el restaurante gestiona con TheFork Manager | Suscripción ~30 €/mes + 2-4 € por comensal | [thefork.es](https://www.thefork.es/) · 2026-12-02 | leído |
| CoverManager | Restaurantes y grupos en España | Gestión de reservas y mesas | Unos 150 € al mes | [covermanager.com](https://www.covermanager.com/) · 2026-12-02 | leído |
| Reserva en la web del propio restaurante | Restaurantes con web propia | Formulario de reserva (nombre, teléfono, fecha y hora, número de personas); el restaurante confirma después | no lo dice | [gastrochigre.com/reservas](https://gastrochigre.com/reservas/) · 2026-12-08 | leído |
| TastyIgniter (código abierto) | Restaurantes que quieren su propio sistema | Plataforma PHP/Laravel con pedidos, reserva de mesa y gestión | Gratuito, licencia MIT | [github.com/tastyigniter](https://github.com/tastyigniter/TastyIgniter) · 2026-12-02 | leído |
| Libreta de papel y teléfono | Restaurantes pequeños | Se apunta la reserva a mano cuando el cliente llama | 0 €, pero cuesta tiempo | no aplica · 2026-12-02 | sin leer |
| Hoja de cálculo compartida (Google Sheets) | Restaurantes con poco volumen | Lista compartida que se rellena a mano | Gratuito con cuenta de Google | [google.com/sheets/about](https://www.google.com/sheets/about/) · 2026-12-02 | leído |

*Fuentes de los precios: TheFork, [ZUI Technology, 2026-09-19](https://www.zuitechnology.com/es/blog/comisiones-thefork) · `leído`. CoverManager: dato aportado por el autor del trabajo, pendiente de enlace y fecha de acceso.*

*Figura: comparativa de las soluciones (opcional, un cuadrante o un esquema).*

## 3. Modelos de negocio (CE 1d, 1e)

*Qué **patrones** se repiten en las soluciones del apartado 2 (suscripción, *freemium*, comisión por operación, licencia, publicidad, servicio gratuito o público) y por qué. Describe con un **Business Model Canvas** (opcional; el profesor te da el material) **2-3 casos**. Termina con el modelo que seguiría **tu** proyecto, o qué ahorra o mejora si no es un negocio.*

| Patrón | Soluciones que lo usan | Ventaja | Riesgo |
|---|---|---|---|
| [RELLENAR] | | | |

## 4. Herramientas y tecnologías (CE 2a, 2b)

*Para cada decisión técnica importante (lenguaje y *framework*, base de datos, despliegue, autenticación…), compara **2-3 opciones con los mismos criterios**. Marca la que eliges.*

| Decisión | Opción | Madurez | Licencia | Coste | Curva de aprendizaje | Encaje con el ciclo | Elegida |
|---|---|---|---|---|---|---|---|
| [RELLENAR: p. ej. base de datos] | | | | | | | |

*Cada decisión importante se convierte en una decisión registrada en [`decisiones/`](decisiones/0000-plantilla.md).*

## 5. Hueco y diferenciación (CE 1e)

**TheFork** y **CoverManager** resuelven la reserva, pero se pagan todos los meses, y TheFork suma además una comisión por comensal: para un restaurante pequeño con dos socios, ese gasto pesa.

**La reserva en la web del propio restaurante (Gastrochigre)** es gratis, pero lo que consta es un formulario que manda una solicitud: la propia página avisa de que la reserva no está hecha hasta que la confirme el restaurante, y no consta que se guarden en una base de datos ni que el dueño pueda editar la carta desde un panel.

**Mi proyecto cubre ese hueco:** reserva, carta con los precios que pone el dueño y una página de cultura peruana, en una web propia y con coste 0 €.

**Donde otras son mejores:** TheFork sirve mejor para captar clientes nuevos que no conocen el restaurante, y TastyIgniter ya trae el sistema hecho; mi web no hace ni lo uno ni lo otro.

*El importe mensual de CoverManager (unos 150 €) no tiene enlace ni fecha de acceso: queda anotado en el apartado 8.*

## 6. Decisiones derivadas (CE 1e, 1f, 2b)

*Qué consecuencias tiene este estudio en tu proyecto.*

- **Tipo de proyecto elegido** (enlaza con el apartado 3 de [`01-analisis.md`](01-analisis.md)): [RELLENAR]
- **Requisitos que salen del estudio** (con su ID del apartado 4 de `01-analisis.md`): [RELLENAR]
- **Decisiones técnicas** (enlace a cada archivo de `decisiones/`): [RELLENAR]

## 7. Fuentes y calidad (CE 2a)

*Al menos **2 fuentes independientes** (no dos páginas de la misma empresa). Datos oficiales o primarios antes que blogs.*

| # | Fuente (enlace) | Tipo | Fecha de acceso | Fiabilidad (alta / media / baja) y por qué |
|---|---|---|---|---|
| F1 | [RELLENAR] | | | |

## 8. Límites

*Qué **no pudiste comprobar** y qué datos son estimaciones. Una lista corta y honesta es mejor que fingir certeza.*

- [RELLENAR]

---

## Criterios de evaluación que alimenta este documento (texto literal)

- **1a)** Se han clasificado las empresas del sector por sus características organizativas y el tipo de producto o servicio que ofrecen.
- **1c)** Se han identificado las necesidades más demandadas a las empresas.
- **1d)** Se han valorado las oportunidades de negocio previsibles en el sector.
- **1e)** Se ha identificado el tipo de proyecto requerido para dar respuesta a las demandas previstas.
- **1f)** Se han determinado las características específicas requeridas al proyecto.
- **2a)** Se ha recopilado información relativa a los aspectos que van a ser tratados en el proyecto.
- **2b)** Se ha realizado el estudio de viabilidad técnica del mismo.

> El SOTA **no añade criterios de evaluación**: reúne en un solo sitio lo que 1a-1f y 2a-2b ya piden. La evaluación sigue las listas de cotejo de H1 y H2.
