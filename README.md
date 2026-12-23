# Camilo Soto Villegas

Estudiante de 5.º año de **Ingeniería Civil en Mecatrónica** en la USACH (Santiago, Chile).
Me interesa la **robótica desde la integración de sistemas**: que la mecánica, la electrónica, el control y el software de un robot funcionen juntos.
Hago mi práctica en el laboratorio de electrónica de **Maquintel**, con robots de inspección, hasta fines de febrero de 2027.
Busco práctica profesional desde **marzo de 2027** en robótica, integración de sistemas o automatización.

[LinkedIn](https://www.linkedin.com/in/camilo-soto-villegas/) · [RAI Lab USACH](https://github.com/railab-usach)

## Qué hago, en un diagrama

<img src="img/que-hago.svg" alt="Sensores y cámaras alimentan el control (PID, MPC, PLC) de robots y máquinas, y los datos (Python, Power BI, Bayes) que guían decisiones de operación y mantención" width="760">

## En movimiento

| Péndulo PID equilibrándose | Simulación 3D en Simio |
|---|---|
| <img src="https://raw.githubusercontent.com/railab-usach/pendulo-pid/HEAD/docs/media/pendulo-en-banco.gif" height="300"> | <img src="https://raw.githubusercontent.com/camilo-soto-villegas/simio-bordado-camisas/HEAD/img/simulacion-3d.gif" height="300"> |

## Tesis en curso: manipulador móvil

Robot con base omnidireccional y brazo de 6 grados de libertad, para el RAI Lab USACH.
Primero lo simulo en **ROS 2 y Gazebo**; después se construye. Calibro sus parámetros con **inferencia bayesiana (NUTS)** para que tome objetos con precisión aunque el modelo no sea perfecto.

## Cómo uso la IA (y qué hago yo)

<img src="img/como-trabajo-ia.svg" alt="1. Yo defino el problema, las reglas y la meta. 2. El agente de IA propone y ejecuta. 3. Pruebas automáticas revisan. 4. Yo reviso y decido si se acepta; si no cumple, vuelve a corregirse" width="760">

Uso la IA como un equipo que ejecuta rápido, no como piloto automático.

| Qué uso | Para qué | Ejemplo real |
|---|---|---|
| **Claude Code** (agente que programa) | Escribir código, documentación y análisis | Los README de estos repos y los scripts de mis proyectos |
| **Reglas y pruebas automáticas** | Que el agente no se equivoque en silencio | Un filtro que bloquea claves y datos personales antes de cada commit |
| **Notas en git** | Que cada decisión quede escrita con fecha | Retomo un proyecto semanas después sin perder el hilo |
| **Servidor propio** (Linux con GPU) | Correr lo pesado fuera del notebook | Simulaciones de ROS 2, automatizaciones con n8n y un modelo de IA local |

**Lo que no delego:** qué problema resolver, el diseño, revisar cada cambio antes de aceptarlo y comprobar que el resultado tenga sentido físico.

## Proyectos

| Proyecto | Qué hace | Herramientas |
|---|---|---|
| [Péndulo PID](https://github.com/railab-usach/pendulo-pid) | Péndulo con hélice que se equilibra solo, para docencia | Arduino, MPU-6050, PID |
| [Cabeza InMoov](https://github.com/railab-usach/inmoov-cabeza) | Cabeza robótica que mira, conversa por voz y recuerda | ROS 2, Python, 20 servos |
| [Robot balancín](https://github.com/railab-usach/RobotBalancinSeguidorDeLinea) | Robot que se equilibra y sigue una línea, paso a paso | Arduino, control |
| [Inspección de golillas](https://github.com/camilo-soto-villegas/inspeccion-golillas) | Visión artificial que detecta piezas defectuosas | Python, OpenCV, PatchCore |
| [Bayes en motores turbofán](https://github.com/camilo-soto-villegas/bayes-mh-turbofan) | Inferencia bayesiana con Metropolis-Hastings desde cero sobre datos de NASA | Python, MCMC, multiproceso |
| [Bordado de camisas](https://github.com/camilo-soto-villegas/simio-bordado-camisas) | Simulación 3D para decidir cuántas máquinas comprar | Simio, Power BI |

## Herramientas

ROS 2 · Arduino · Python (pandas, SciPy, OpenCV) · PLC Delta y SCADA · MATLAB · Power BI · Simio · Git · Claude Code · n8n
