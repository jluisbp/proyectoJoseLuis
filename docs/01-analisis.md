# 01 · Análisis y documentación inicial (RA1)

> **Plantilla.** Se entrega como **H1 el 26-nov-2026**. Cada apartado indica el criterio de evaluación (CE) que evidencia y qué se espera. Borra las notas en cursiva al rellenar.

## 1. Sector y empresas (CE 1a, 1b)

**Sector:** Restaurantes de comida peruana en España, con servicio en local y reserva de mesa.

**CNAE:** 56.11

| Empresa | Tamaño | Forma jurídica | Ámbito | Servicio | Fuente y fecha | Estado |
|---|---|---|---|---|---|---|
| Mi Huarique (Gijón) | 5 personas | S.L. | Local: una sede en Gijón | Casa cevichera y pisco bar; carta peruana; reserva online | [mi-huarique.com](https://mi-huarique.com) · 2026-11-26 | leído |
| Qapaq (Tenerife) | 4 personas | S.L.U | Local: sur de Tenerife | Cocina peruana y mediterránea; menús degustación, infantil y vegetariano; reserva online | [qapaqtenerife.com](https://qapaqtenerife.com/) · 2026-11-26 | leído |
| Entre Dos Mons (Palamós) | 5 personas | Sociedad Civil | Local: una sede en Palamós | Fusión peruana y catalana; menús y cheques regalo; reserva online | [entredosmons.es](https://entredosmons.es/) · 2026-11-26 | leído |
| Inti de Oro (Madrid) | 11 a 50 personas | S.L. | Regional: cuatro sedes en Madrid | Cocina peruana; reserva online, a domicilio, menú degustación y terraza | [intideoro.com](https://intideoro.com/) · 2026-11-26 | leído |
| Grupo Quispe (Madrid) | 11 a 50 personas | S.L. | Nacional: Madrid y una sede en Lisboa | Grupo de restaurantes peruanos y nikkei: Quispe, Ponja y Sillao | [grupoquispe.com/es/historia](https://www.grupoquispe.com/es/historia) · 2026-11-26 | leído |

**Agrupación de las empresas:**

- **Restaurante peruano de una sola sede:** Mi Huarique, Qapaq, Entre Dos Mons.
- **Grupo con varias sedes:** Inti de Oro (cuatro en Madrid), Grupo Quispe (varias marcas en Madrid y Lisboa).

**Empresa tipo: Mi Huarique.** La elijo porque representa el caso más común de la tabla restaurante peruano de una sola sede y su web publica carta, bodega, cócteles y reserva, suficiente para describir sus departamentos.

```mermaid
flowchart TD
    DIR["Dirección"]
    DIR --> COC["Cocina"]
    DIR --> BAR["Barra · pisco bar"]
    DIR --> SAL["Sala"]
    DIR --> ADM["Administración"]
    COC --> AYU["Ayudantes de cocina"]
    SAL --> RES["Reservas y atención al cliente"]
    ADM --> COM["Compras y proveedores"]
```

*Organigrama y funciones: deducción mía a partir de lo que publica su web. La empresa no publica su estructura.*

- **Dirección:** decide carta, precios y horarios, y responde del negocio.
- **Cocina:** prepara los ceviches y los platos de carta (lomo saltado, ají de gallina, anticuchos).
- **Ayudantes de cocina:** preparan el género y apoyan en el servicio.
- **Barra · pisco bar:** prepara los cócteles de pisco (chilcano, pisquiri) y sirve la bodega.
- **Sala:** atiende a los clientes y organiza las mesas durante el servicio.
- **Reservas y atención al cliente:** gestiona las reservas por la web y por teléfono.

## 2. Necesidades y oportunidades (CE 1c, 1d)

**Criterio de orden:** cuántas de las cinco webs del apartado 1 ya ofrecen esa función. Cuantas más la ofrecen, más extendida está la necesidad. Aviso: una web enseña lo que el restaurante decidió vender, no necesariamente lo que le piden sus clientes.

1. **Reservar mesa sin llamar** (4 de 5): Mi Huarique, Qapaq, Entre Dos Mons e Inti de Oro.
2. **Consultar la carta actualizada** (4 de 5): las mismas cuatro.
3. **Leer la información en otro idioma** (2 de 5): Qapaq (inglés) y Entre Dos Mons (catalán, inglés y francés).
4. **Contratar menús para grupos y eventos** (2 de 5): Qapaq (cena de empresa) y Entre Dos Mons (menús y cheques regalo).

**Dato del sector:** Madrid tiene más de **300 restaurantes peruanos** (según el Ayuntamiento) y en toda España pasan de **600** (según el Ministerio de Relaciones Exteriores de Perú, presentado en Madrid Fusión). En Madrid solo la cocina italiana la supera, con **664** (datos de GastroRanking). Fuente: [El Confidencial, 2026-11-14](https://www.elconfidencial.com/gastronomia/2026-11-14/cocina-peruana-barrio-conquista-espana_4462564/), consultado el 2026-11-26 · `leído`.

**Valoración de la oportunidad:** Hay mercado y crece, pero algunas necesidades como reservar mesa sin llamar o consultar una carta actualizada no estan sin cubrir. Cuatro de cada cinco restaurantes de la tabla ya dejan reservar por internet y tienen una carta actualizada, así que no se inventa nada en ese aspecto, solo cubre una carencia concreta de un local que aún toma las reservas por teléfono y en papel. Por otro lado la parte de leer la información en otro idioma y poder contratar menús para grupos y eventos es algo que solo hacen 2 de las 5 empresas con lo que puedo ver que hay un pequeño margen en el que se puede innovar.

## 3. Tipo de proyecto elegido (CE 1e)

**Tres respuestas posibles al problema:**

| Opción | Qué es | Coste | Tiempo | Encaje con lo que sé | Encaje con los módulos de 2.º |
|---|---|---|---|---|---|
| **A. Aplicación web a medida** | Frontend + backend Java/Spring Boot + base de datos SQL; reservas para clientes y panel de gestión | 0 € de licencias (software libre); el coste es el tiempo | El del curso: varias semanas | Medio: HTML/CSS bien, JavaScript y backend | Alto: toca DWEC, DWES, DIW Y DAW |
| **B. Adaptar una herramienta existente (TheFork)** | Contratar la plataforma y configurar el restaurante | Unos 30 € al mes de suscripción, más 2-4 € por comensal que reserva desde la plataforma | Días: alta y configuración | Bajo: no se programa | Bajo: no encaja con ningún módulo |
| **C. Aplicación móvil nativa** | App para iOS y Android, instalada en el teléfono del cliente | 0 € de licencias; cuenta de desarrollador de pago (precio no comprobado) | Meses: aprender el entorno móvil, además del backend | Bajo: no he programado apps móviles | Medio: tocaría DWEC y DWES, pero no DAW ni DIW |

*Fuente del coste de TheFork: [ZUI Technology, 2026-09-19](https://www.zuitechnology.com/es/blog/comisiones-thefork), consultado el 2026-11-26 · `leído`.*

**Elijo A.** Es la única que ejercita los módulos de 2.º y la única que cumple lo que pide el dueño: que las reservas se guarden en la base de datos del restaurante y se gestionen con un CRUD propio. Descarto **B** porque resolvería la necesidad más rápido y con menos riesgo, pero no es un proyecto del ciclo: no hay nada que programar ni que defender como propio, y a la cuota mensual se le suma una comisión por cada comensal que llega de la plataforma. Descarto **C** porque obliga a aprender un entorno nuevo (Kotlin, Swift o un framework multiplataforma) dentro del mismo plazo y porque el dueño necesita gestionar las reservas desde un ordenador, no desde el móvil: acabaría haciendo también la web. Además, una app nativa no encaja con DAW ni con DIW.

## 4. Requisitos y restricciones (CE 1f)

| ID | Requisito | Tipo (funcional / no funcional / restricción) | Cómo se verifica |
|---|---|---|---|
| RF-01 | El cliente puede reservar mesa poniendo un día y una hora que esté dentro del horario de apertura y tenga mesa libre | funcional | Se crea una reserva de prueba y se comprueba que aparece en la lista del dueño |
| RF-02 | El cliente ve la carta con los precios de los platos | funcional | Se abre la carta y se comprueban los precios |
| RF-03 | El dueño cambia el precio de un plato y el cambio se ve en la carta del cliente sin recargar la página | funcional | Se cambia un precio y se comprueba que la carta abierta muestra el precio nuevo sin recargar |
| RF-04 | El cliente ve una página que explica los platos y la cultura peruana | funcional | 3 personas que no conocen la gastronomía ni la cultura peruana piden un plato en menos de 5 minutos |
| RF-05 | Solo el dueño, con su usuario y contraseña, puede ver las reservas y cambiar los precios | funcional | Se intenta abrir el panel sin sesión y no deja; con la sesión del dueño, sí |
| RNF-01 | La carta de la web carga en menos de 2 segundos | no funcional | Se mide con el cronómetro del navegador al abrir la carta |
| REST-01 | Todas las tecnologías usadas tienen un coste total de 0 €; solo planes gratuitos | restricción | Se revisa la lista de tecnologías y si se contrató algún plan de pago |
| REST-02 | El proyecto se entrega antes del 2027-06-18 (H3) | restricción | Se comprueba que la entrega se hace antes del 2027-06-18 |
| REST-03 | El backend se hace con Java/Spring Boot | restricción | Se revisa el código del repositorio |
| REST-04 | La web está publicada en internet, con una dirección pública | restricción | Se abre la dirección desde otro ordenador o desde datos móviles y carga la web |

### Matriz de trazabilidad

| Objetivo | Requisito | Caso de uso | Pantalla o endpoint | Prueba o indicador |
|---|---|---|---|---|
| **OBJ-01** Que un cliente reserve mesa desde la web, sin llamar por teléfono. *Medida:* el tutor hace una reserva desde la web y aparece en la lista del día | RF-01 | pendiente | pendiente | pendiente |
| **OBJ-02** Que el cliente vea en la carta los precios que ha puesto el dueño. *Medida:* con su usuario y contraseña, el dueño cambia un precio y el cambio se ve en la carta del cliente; sin sesión, el panel no deja entrar | RF-02 | pendiente | pendiente | pendiente |
| OBJ-02 | RF-03 | pendiente | pendiente | pendiente |
| OBJ-02 | RF-05 | pendiente | pendiente | pendiente |
| OBJ-02 | RNF-01 | pendiente | pendiente | pendiente |
| **OBJ-03** Que un cliente que no conoce la gastronomía ni la cultura peruana entienda qué se sirve. *Medida:* 3 personas que no la conocen piden un plato en menos de 5 minutos, las 3 | RF-04 | pendiente | pendiente | pendiente |
| Todos los objetivos | REST-01 | pendiente | pendiente | pendiente |
| Todos los objetivos | REST-02 | pendiente | pendiente | pendiente |
| Todos los objetivos | REST-03 | pendiente | pendiente | pendiente |
| Todos los objetivos | REST-04 | pendiente | pendiente | pendiente |

## 5. Obligaciones fiscales, laborales y de prevención (CE 1g)

**A quién ayuda el proyecto:** a una comunidad de bienes con dos socios, sin personas contratadas, que regenta un restaurante de comida peruana en Asturias.

| Obligación | Por qué le toca | Norma (con enlace) | Estado |
|---|---|---|---|
| IVA: repercutirlo en las consumiciones y presentar las declaraciones | El restaurante vende comida y bebida: es una actividad económica sujeta a IVA | [Ley 37/1992, del Impuesto sobre el Valor Añadido](https://www.boe.es/buscar/act.php?id=BOE-A-1992-28740&p=20261125&tn=1) · 2026-12-03 | leído |
| IRPF: cada socio declara su parte del beneficio | Es una comunidad de bienes, no una sociedad: la renta se atribuye a los socios | [Ley 35/2006, del IRPF](https://www.boe.es/buscar/act.php?id=BOE-A-2006-20764&p=20261125&tn=0) · 2026-12-03 | leído |
| Expedir factura o factura simplificada al cliente | Todo empresario tiene que documentar sus operaciones | [RD 1619/2012, de obligaciones de facturación](https://www.boe.es/buscar/act.php?id=BOE-A-2012-14696&p=20260331&tn=0) · 2026-12-03 | leído |
| Alta en el IAE (Impuesto sobre Actividades Económicas) y pago de la cuota municipal | Toda actividad económica se da de alta en un epígrafe. El de restaurantes es el grupo 671, que se divide por tenedores (671.1 a 671.5), pero el local no tiene categoría de tenedores | [RD Leg. 1175/1990, tarifas del IAE](https://www.boe.es/buscar/act.php?id=BOE-A-1990-23930) · 2026-12-03 | leído |
| Alta y cotización en el RETA | Los dos dueños trabajan sin contrato laboral; la ley incluye a los comuneros de bienes entre los autónomos | [Ley 20/2007, del Estatuto del trabajo autónomo](https://www.boe.es/buscar/act.php?id=BOE-A-2007-13409&p=20260902&tn=0) · 2026-12-03 | leído |
| Prevención de riesgos laborales: no aplica | No hay trabajadores por cuenta ajena ni personal de otras empresas en el local; la ley se aplica a las relaciones laborales | [Ley 31/1995, de Prevención de Riesgos Laborales](https://www.boe.es/buscar/act.php?id=BOE-A-1995-24292) · 2026-12-03 | leído |
| Protección de datos: cumplir el RGPD europeo | La app guarda nombre y teléfono de los clientes al reservar | [Reglamento (UE) 2016/679, RGPD](https://www.boe.es/buscar/doc.php?id=DOUE-L-2016-80807) · 2026-12-03 | leído |
| Protección de datos: la ley española que completa al RGPD | La app guarda nombre y teléfono de los clientes al reservar | [LO 3/2018, de Protección de Datos Personales](https://www.boe.es/buscar/act.php?id=BOE-A-2018-16673&p=20251227&tn=0) · 2026-12-03 | leído |

## 6. Ayudas y subvenciones (CE 1h)

**Ayuda:** «Incentivos Impulsa — Subvenciones al Emprendimiento, Innovación y Crecimiento Empresarial 2026», del Ayuntamiento de Gijón a través de Gijón Impulsa. **Línea III: Crecimiento Empresarial**.

**Fuente:** [Bases y convocatoria (PDF oficial del Ayuntamiento de Gijón)](https://www.gijon.es/sites/default/files/2026-03/1.%20Bases%20Acel.,%20IA%20y%20Crecim.%202026%20V5%20(definitivas).pdf) · 2026-12-03 · leído

| Dato | Qué dice la convocatoria |
|---|---|
| Quién puede pedirla | Micropymes y pequeñas empresas de hasta 49 trabajadores, autónomos y personas físicas. También **comunidades de bienes**, que la convocatoria admite expresamente. Hace falta tener el domicilio social, el fiscal y el centro de trabajo en **Gijón** |
| Qué cubre | **Fase A:** consultoría para el diagnóstico y el plan de crecimiento. **Fase B:** consultoría de apoyo, licencias y suscripciones de software, publicidad y formación. **No cubre inversiones ni desarrollos a medida** |
| Cuánto | **80 %** del presupuesto elegible. Máximo **18.000 €** para las dos fases (22.500 € de gasto elegible): 5.000 € la fase A y 15.000 € la fase B |
| Plazo | Dos plazos: 20 días naturales desde la publicación en el BOPA (cerró en abril de 2026) y del **2026-09-01 al 2026-09-20**. 100.000 € en cada plazo |
| Cómo se solicita | Sede electrónica del Ayuntamiento de Gijón, con los anexos III.A (datos del proyecto) y III.B (presupuesto). Hace falta certificado electrónico o tarjeta ciudadana |
| Estado | **cerrada** (los dos plazos de 2026 han terminado) |

**Encaje con el proyecto (opinión del autor, no de las bases):** la app a medida **no** entraría como gasto, porque las bases excluyen los «desarrollos a medida». Sí entrarían las licencias o suscripciones de software y la consultoría de la fase B.

**Lo que no pude comprobar:**

- El **código BDNS**: las bases dicen que la convocatoria se publica ahí, pero no he encontrado el número.
- Si el restaurante cumple los requisitos concretos de la línea (tamaño y datos económicos que piden los anexos): no lo sé.

## 7. Guion de trabajo (CE 1i)

**Fechas:** las del calendario del curso. Son provisionales hasta que el centro apruebe el calendario.

| Fase | Fechas | Tareas principales | Responsable | Hito |
|---|---|---|---|---|
| 1. Análisis | 2026-11-06 a 2026-11-26 | Cerrar el documento de inicio y los apartados 1-6 del análisis; buscar las normas y la ayuda y anotar su estado | Autor | **H1** 2026-11-26 |
| 2. Diseño | 2026-11-26 a 2026-12-10 | Diseñar la base de datos y los mockups de las tres pantallas (reserva, carta y cultura); definir la arquitectura Java/Spring Boot + SQL | Autor | — |
| 3. Planificación | 2026-12-10 a 2027-01-21 | Desglosar los 10 requisitos en tareas y estimar tiempos; montar el tablero de GitHub Projects | Autor | **H2** 2027-01-21 |
| 4. Implementación | 2027-01-21 a 2027-03-31 | Programar el backend (entidades, endpoints y base de datos); programar las vistas de reserva, carta en tiempo real y cultura | Autor | — |
| 5. Pruebas | 2027-04-01 a 2027-04-23 | Probar los 10 requisitos con la matriz de trazabilidad; medir la carga de la carta (menos de 2 s) y hacer la prueba de las 3 personas; corregir los fallos | Autor | — |
| 6. Despliegue | 2027-04-26 a 2027-05-07 | Publicar la web y la base de datos; comprobar que todo sigue en 0 € y que el backend es Java/Spring Boot | Autor | **H3** 2027-05-07 |
| 7. Seguimiento y cierre | 2027-02-11 a 2027-06-18 | Revisar el avance cada dos semanas contra este guion; actualizar la bitácora de IA y la documentación; cerrar antes del 2027-06-18 (REST-02) | Autor | — |

## 8. Glosario

| Término | Definición | Sinónimos que NO uso |
|---|---|---|
| **Reserva** | Día, hora y número de comensales que un cliente pide para comer en el restaurante. | «reservación», «booking» |
| **Comensal** | Cada persona que ocupa una plaza en una reserva. | «cubierto», «pax» |
| **Carta** | Lista de platos y bebidas con su precio, la que el dueño edita. | «menú» (es otra cosa: el del día), «carta digital» |
| **Panel de gestión** | Zona privada del dueño para ver las reservas y editar la carta. | «backoffice», «administración», «zona admin» |
| **Comunidad de bienes** | Forma jurídica de dos o más socios que explotan un negocio en común; no es una sociedad y no tiene personalidad propia. | «sociedad», «empresa conjunta» |

---

## Criterios de evaluación de este documento (RA1, texto literal)

- **1a)** Se han clasificado las empresas del sector por sus características organizativas y el tipo de producto o servicio que ofrecen.
- **1b)** Se han caracterizado las empresas tipo indicando la estructura organizativa y las funciones de cada departamento.
- **1c)** Se han identificado las necesidades más demandadas a las empresas.
- **1d)** Se han valorado las oportunidades de negocio previsibles en el sector.
- **1e)** Se ha identificado el tipo de proyecto requerido para dar respuesta a las demandas previstas.
- **1f)** Se han determinado las características específicas requeridas al proyecto.
- **1g)** Se han determinado las obligaciones fiscales, laborales y de prevención de riesgos y sus condiciones de aplicación.
- **1h)** Se han identificado posibles ayudas o subvenciones para la incorporación de nuevas tecnologías de producción o de servicio que se proponen.
- **1i)** Se ha elaborado el guión de trabajo que se va a seguir para la elaboración del proyecto.
