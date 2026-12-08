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
| [RELLENAR] | | |

## 4. Objetivos y alcance (CE 2d)

| Objetivo | Cómo se mide |
|---|---|
| OBJ-01 [RELLENAR] | |

| Entra en el proyecto | No entra (y por qué) |
|---|---|
| [RELLENAR] | |

## 5. Recursos (CE 2e)

*Semana del 3-dic. Recursos materiales y personales, con cantidades.*

## 6. Presupuesto (CE 2f)

*Semana del 3-dic. Presupuesto desglosado y coherente con los recursos.*

## 7. Financiación (CE 2g)

*Semana del 3-dic. Cuánto dinero hace falta para empezar y de dónde sale.*

## 8. Documentación de diseño (CE 2h)

### 8.1 Contexto: quién usa el sistema y con qué se conecta

```mermaid
flowchart LR
    U["[Persona que lo usa]"] -->|"[qué hace]"| S["[Mi aplicación]"]
    S -->|"[para qué]"| E["[Servicio externo]"]
```

**Cómo leerlo:** [RELLENAR: 1 o 2 frases]

### 8.2 Partes de la aplicación, datos e interfaz

*Semana del 3-dic.*

## 9. Calidad a controlar (CE 2i)

*Semana del 3-dic. Aspectos de calidad (accesibilidad, rendimiento, seguridad...) con su umbral.*
