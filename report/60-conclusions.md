# Conclusiones

## Conclusiones y recomendaciones

### Conclusiones

* **Validación de la problemática y pertinencia de una solución sin hardware.** Las nueve entrevistas de descubrimiento y las seis de validación respaldaron el problema planteado para las cadenas de papa andina y café de especialidad. Los agricultores describieron registros manuales de gastos y la necesidad de anticiparse a riesgos climáticos y fitosanitarios. Los directivos señalaron dificultades para reunir la información de origen y calidad de cada lote, mientras que los agrónomos reportaron que los antecedentes de sus visitas se dispersan entre cuadernos, hojas de cálculo y mensajes. La propuesta de SumaqAgro reúne el monitoreo satelital (NDVI y NDWI), el cálculo de costos y la certificación digital sin exigir sensores IoT en campo.

* **Coherencia arquitectónica y delimitación clara del alcance funcional.** La aplicación de *Domain-Driven Design* (DDD) y la definición de un lenguaje ubicuo organizaron la solución en seis contextos delimitados que abarcan *Identity and Access Management*, *Profiles*, *Subscriptions and Payments*, *Field Management*, *Crop Health* y *Harvest Certification*. Esta separación permitió definir las responsabilidades de cada módulo y mantener el foco del producto en la gestión agrícola, la asistencia técnica, los costos de campaña y la trazabilidad. Los reportes y certificados aportan información para las decisiones comerciales, cuyas negociaciones y transacciones ocurren fuera de la plataforma.

* **Diseño centrado en el usuario para entornos rurales y múltiples perfiles.** Los *User Personas*, *Journey Maps*, *Wireflows* y prototipos de alta fidelidad orientaron el diseño de los recorridos para agricultores, directivos y asesores. La validación con dos participantes por perfil precisó las condiciones de uso. Los productores valoraron el registro de gastos y destacaron la importancia del acceso desde el celular y del guardado sin conexión. Los directivos encontraron útil consultar el origen y la calidad de los lotes y solicitaron exportaciones para su trabajo en Excel. Los asesores valoraron el mapa para priorizar visitas y pidieron un historial por parcela. Además, tres de los seis participantes señalaron dificultades para interpretar los indicadores satelitales, lo que puso de relieve la necesidad de explicarlos con acciones concretas.

* **Estandarización del desarrollo y entrega continua en el Sprint 1.** El uso de Jira, GitHub, Figma y Structurizr, junto con GitFlow, *Semantic Versioning* y *Conventional Commits*, facilitó el seguimiento del trabajo y de las versiones publicadas. En este sprint, Dymbia desplegó la primera versión bilingüe de la Landing Page en Cloudflare Pages, con GitHub Pages como respaldo. El sitio permitió presentar la propuesta de valor y los planes de suscripción. La conversión a planes activos quedó como una hipótesis por medir.

* **Implementación funcional del MVP frontend y validación temprana en el Sprint 2.** El equipo desplegó la aplicación web en Firebase Hosting con Angular 22, Angular Signals, Angular Material y Leaflet, conectada a una API de prueba en Render. El entorno permitió demostrar la delimitación de parcelas, la consulta de índices, el registro de gastos, el cálculo del punto de equilibrio, los reportes de plagas y la consulta de certificados. Estos recorridos sirvieron de base para extender la aplicación a cooperativas y asesores e incorporar el backend propio.

* **Integración de los servicios y ampliación de los recorridos en los Sprints 3 y 4.** El Sprint 3 incorporó los servicios REST en Spring Boot y su documentación OpenAPI. En Render se comprobó la respuesta del servicio de autenticación y quedó pendiente verificar su conexión con Azure MySQL. En el Sprint 4, el backlog registró como completadas tareas de suscripción con Mercado Pago, sincronización de gastos sin conexión, generación de alertas a partir de pronósticos de AgroMonitoring y emisión de certificados PDF con hash SHA-256 y QR de verificación pública. También se documentaron recorridos para los tres perfiles y se incorporó el video *About-the-Product* a la Landing Page. En la TB2, la Web Application se publicó en Firebase Hosting y los servicios REST y MySQL quedaron alojados en Railway.

* **Resultados de Lean UX y criterios de éxito.** Las entrevistas respaldaron la utilidad percibida del monitoreo para priorizar visitas, del registro de gastos para conocer el punto de equilibrio, de los certificados para auditorías y negociaciones, y del historial técnico para dar seguimiento a las parcelas. Los efectos esperados de estas cuatro hipótesis quedan por medir durante el piloto y mediante el seguimiento de las suscripciones. Entre ellos están superar el 70 % de retención mensual activa, alcanzar el 12 % de conversión a planes de cooperativas, captar usuarios por recomendación y ampliar en un 40 % la cobertura de los asesores. Los criterios de éxito del *Problem Statement* siguen siendo el registro sostenido de lotes, la reducción de las pérdidas estacionales reportadas y la adopción del registro digital de costos durante la campaña. Para comprobar si las pérdidas disminuyen al menos un 25 % y si el tiempo de consolidación en cooperativas baja más del 50 %, se requiere una línea base.

### Recomendaciones

1. **Mejorar la Web Application antes del piloto.** Explicar los índices satelitales en lenguaje cercano al usuario, con fecha de observación, aviso cuando falten datos y una acción sugerida. Mostrar en las alertas la zona, la vigencia y el plazo de atención. Dar acceso al historial de visitas, diagnósticos y recomendaciones desde la ficha de la parcela. Completar la exportación financiera a Excel y priorizar los reportes de producción y calidad solicitados por los directivos. Probar en celulares la cola de gastos ya implementada con pérdida y recuperación de señal, y evaluar después su ampliación a las inspecciones de campo.
2. **Completar y verificar los servicios del piloto.** Cerrar la verificación en dos pasos y la consulta satelital programada con control de cuota. Verificar en el entorno de TB2 la conexión entre la Web Application en Firebase Hosting y los servicios REST en Railway, la persistencia en MySQL y los recorridos de activación de una suscripción tras un pago confirmado, registro de gastos y cálculo del punto de equilibrio, y emisión de un certificado cuyo QR abra su verificación pública. Comprobar también el circuito que conecta un reporte del productor con la inspección y la recomendación del asesor.
3. **Medir la captación desde la Landing Page.** Registrar cuántos visitantes consultan los planes, cuántos inician el proceso de suscripción y cuántos activan un plan. Revisar con los tres segmentos si el video, los planes y el acceso por perfil explican el valor del servicio y su costo. Usar las altas confirmadas para evaluar la conversión y compararlas por canal para estimar el costo de adquisición.
4. **Realizar un piloto durante una campaña de papa andina y café de especialidad.** Empezar con el hito del Impact Mapping de formalizar un convenio piloto con una cooperativa y certificar 20 lotes en los primeros cuatro meses. Registrar al inicio las pérdidas reportadas, el tiempo de consolidación documental y las hectáreas atendidas por asesor. Durante la campaña, hacer seguimiento al registro activo de lotes, al uso del libro de costos, a la retención mensual, al tiempo de consolidación, a la cobertura de los asesores y al uso de certificados en auditorías y negociaciones. Comparar los resultados con la línea base antes de ampliar el piloto y ajustar los planes de suscripción.

## Video About-the-Team

En **About-the-Team**, el equipo Dymbia explica cómo organizó los cuatro sprints de SumaqAgro y qué cambió después de cada retrospectiva. La primera parte muestra la planificación en Jira, la coordinación en Discord y la integración del trabajo en GitHub. En la segunda parte, los cinco integrantes cuentan qué aportaron y qué aprendieron al trabajar con los demás módulos del producto.

| Campo | Detalle |
| :--- | :--- |
| Entrega | TB2 · Sprint 4 |
| Archivo | `upc-pre-202620-1asi0729-7742-dymbia-about-the-team-sprint-4.mp4` |
| Duración | 10 min 01 s |
| Microsoft Stream | [https://upcedupe-my.sharepoint.com/…/stream.aspx](https://upcedupe-my.sharepoint.com/personal/u20241g152_upc_edu_pe/_layouts/15/stream.aspx?id=%2Fpersonal%2Fu20241g152%5Fupc%5Fedu%5Fpe%2FDocuments%2FV%C3%ADdeos%2FATT%2Fupc%2Dpre%2D202620%2D1asi0729%2D7742%2Ddymbia%2Dabout%2Dthe%2Dteam%2Dsprint%2D4%2Emp4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&ga=1&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2Ed59e846a%2D7404%2D4c08%2Db01b%2Dc65a267ad4c5) |
| YouTube | <https://www.youtube.com/watch?v=7oh5t_QflqM> |
| Landing Page | <https://sumaqagro-landing-page.pages.dev/#about-team> |

![img-about-the-team.png](assets/img/img-about-the-team.png)

### Contenido del video

| Inicio | Contenido |
| :--- | :--- |
| 00:00:00 | Presentación de Dymbia y organización del trabajo por sprints. |
| 00:00:40 | Sprints 1 y 2. Publicación del sitio web y primera demostración del recorrido entre el agricultor y el asesor. |
| 00:01:27 | Sprint 3. Integración de la API REST con Spring Boot y MySQL, documentación en Swagger y acuerdos de integración. |
| 00:02:33 | Sprint 4. Incorporación de Gustavo y Alexis, distribución del trabajo y retrospectiva sobre integración, despliegue y validación. |
| 00:04:28 | **Gustavo Olivares.** Documentación del backend, pruebas de IAM y configuración de ESLint, Karma y Jasmine para el frontend. |
| 00:05:18 | **Miguel Sanca.** Diseño de la arquitectura, implementación de Farming e integración de los servicios externos. |
| 00:06:29 | **Yamil Tejada.** Coordinación del equipo, gestión de Jira y desarrollo del monitoreo de cultivos en Angular y Spring Boot. |
| 00:07:35 | **Alexis Torres.** Certificación de cosechas y ajuste del QR para abrir la pantalla pública de verificación. |
| 00:08:38 | **Cristina Yarleque.** Desarrollo de perfiles, cooperativas y asignaciones de agrónomos, con aportes al frontend y al informe. |
