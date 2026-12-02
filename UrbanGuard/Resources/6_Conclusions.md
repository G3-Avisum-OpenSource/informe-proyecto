# Conclusiones

## Conclusiones generales

1. **Avisum cumple el propósito con el que nació.** El proyecto partió de una problemática real, la inseguridad que enfrentan los conductores de transporte público, y terminó en una solución completa: un Landing Page informativo, una aplicación web con áreas separadas para conductor y administrador, un API RESTful documentada y una base de datos en la nube, todo desplegado en internet.

2. **La investigación inicial fue la base de las decisiones del producto.** Las entrevistas, el análisis de competidores, los User Personas, el Impact Mapping y las User Stories (79 historias en 7 epics) permitieron priorizar las funcionalidades que más aportan a los segmentos objetivo: verificación de identidad, alerta de pánico y monitoreo de flota.

3. **El diseño centrado en el usuario y en el dominio ordenó el desarrollo.** Los wireframes, mock-ups, el EventStorming y la arquitectura por contextos (identidad, emergencias y flota) hicieron que frontend y backend se construyeran con un lenguaje común y que el trabajo se pudiera dividir entre los integrantes.

4. **El desarrollo incremental por sprints permitió entregar valor en cada etapa.**

| Sprint | Resultado principal |
|---|---|
| Sprint 1 | Landing Page publicado en Vercel |
| Sprint 2 | Aplicación web con áreas de conductor y administrador, con una API simulada (json-server) |
| Sprint 3 | Backend con API RESTful (conductores, unidades, alertas y ubicación), documentado en Swagger UI y desplegado en Render y TiDB Cloud |
| Sprint 4 | Integración del frontend con el backend real, correo de bienvenida a los conductores y despliegue final del sistema completo |

5. **La integración final reemplazó los datos simulados por una API real.** El frontend consume el API desplegado y la información se guarda en TiDB Cloud, por lo que el sistema ya no depende de datos locales de prueba.

6. **La automatización del alta de conductores mejoró la operación.** El servidor asigna el menor código EMP-### libre, reutiliza los códigos de conductores eliminados y envía al conductor un correo con su código, su unidad y el enlace de la aplicación.

7. **Los incidentes se convirtieron en conocimiento documentado.** Los problemas de codificación de caracteres, del bloqueo de SMTP en el plan gratuito y de los identificadores de TiDB Cloud se resolvieron y quedaron registrados, y sirven de guía para proyectos futuros.

## Conclusiones sobre el trabajo en equipo

8. El equipo trabajó con **liderazgo compartido**: en cada sprint cada integrante lideró un área distinta (landing, aplicación web, servicios del backend, despliegue y documentación), sin depender de una sola persona.

9. El uso de **GitHub (ramas y commits), Trello y revisiones de evidencias** permitió coordinar el trabajo y mantener trazabilidad de los aportes de cada integrante.

## Aprendizajes

10. Separar la configuración por entornos (desarrollo y producción) y mantener las claves fuera del repositorio mediante variables de entorno evita errores de despliegue y protege la información sensible.

11. Documentar el API con Swagger UI facilita que frontend y backend se integren sin ambigüedades.

12. Probar pronto en el entorno real revela problemas que el entorno local no muestra, como los bloqueos de red del servidor, las diferencias entre bases de datos y los tiempos de arranque del servicio gratuito.

# Recomendaciones

## Mejoras técnicas prioritarias

1. **Mover la autenticación y los roles al servidor.** Hoy el acceso del administrador y la separación de roles se controlan en el frontend. Se recomienda usar autenticación con tokens (por ejemplo, JWT) y validar el rol en el backend (US22, US50, US72 y US73).

2. **Dar seguimiento en tiempo real a las alertas entre dispositivos.** Se recomienda cargar el historial de alertas desde el API al iniciar la aplicación y usar WebSockets o consultas periódicas, para que el administrador reciba una alerta enviada desde otro equipo.

3. **Guardar los destinatarios de las alertas en el backend.** Hoy se guardan en el navegador, por lo que no se comparten entre dispositivos (US23, US33, US56 y US57).

4. **Calcular las métricas en el backend.** Se recomienda crear el endpoint de métricas para que los indicadores sean consistentes y reutilizables (US35, US44, US49, US62 y US63).

5. **Completar las reglas de alertas pendientes:** detección de unidad sin señal, desvío de ruta, reintento de envío y escalamiento de alertas no atendidas (US17, US24, US36 y US41).

## Operación y calidad

6. **Mejorar la disponibilidad.** El plan gratuito de Render suspende el servicio tras un periodo sin uso. Se recomienda un plan que lo mantenga activo o un monitor de disponibilidad.

7. **Rotar las claves de desarrollo antes de la entrega final** y mantener todos los secretos en variables de entorno.

8. **Agregar pruebas automatizadas** del backend y del frontend, con integración continua.

9. **Validar el producto con usuarios reales** (conductores y empresas de transporte) y ajustar la interfaz con su retroalimentación.

## Trabajo futuro

10. Implementar la verificación facial mencionada en el Landing Page, que aún no está desarrollada.
11. Desarrollar una aplicación móvil para el conductor.
12. Integrar el envío de alertas a canales reales de respuesta (por ejemplo, policía o central de la empresa).
