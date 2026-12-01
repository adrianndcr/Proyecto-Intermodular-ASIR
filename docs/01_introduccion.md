# 1. Introducción

# 1. Introducción

## 1.1. Título del reto

**Sistema de alerta temprana de crecidas fluviales**

## 1.2. Contexto

En numerosos municipios y zonas rurales atravesadas por ríos o arroyos de caudal variable, las precipitaciones intensas pueden provocar crecidas repentinas en cuestión de minutos. En estos entornos suelen existir viviendas cercanas al cauce, explotaciones agrícolas o ganaderas, vías de comunicación e infraestructuras municipales expuestas a desbordamientos.

Actualmente, el seguimiento del nivel del agua en tramos locales o arroyos secundarios suele depender de la observación visual directa o de información meteorológica general que no refleja el estado exacto y en tiempo real de cada punto crítico del cauce.

## 1.3. Problemática o necesidad

La ausencia de información continua, automática y localizada sobre el aumento del nivel del agua genera varias carencias críticas:

- **Falta de antelación ante crecidas rápidas:** Cuando se detecta el desbordamiento de forma visual, el margen de reacción para proteger personas, vehículos, ganado o bienes materiales ya es muy reducido.
- **Dependencia de la vigilancia manual:** Supervisar puntos de riesgo de manera presencial durante temporales resulta ineficiente, costoso y peligroso para el personal encargado.
- **Brecha en la difusión inmediata de avisos:** Incluso cuando se detecta una subida peligrosa del caudal, no existe un canal directo e instantáneo que alerte automáticamente a los afectados sin depender de que estén consultando una aplicación web o redes sociales.

Por tanto, existe la necesidad de disponer de un mecanismo fiable que supervise de forma autónoma el nivel del cauce y notifique inmediatamente a las personas responsables y afectadas en cuanto se supere un umbral de riesgo.

## 1.4. Objetivos

### Objetivo general

Diseñar e implementar un sistema automatizado de monitorización continua del nivel de ríos y arroyos capaz de detectar crecidas peligrosas y emitir alertas tempranas inmediatas mediante mensajes SMS cuando se superen determinados umbrales de seguridad.

### Objetivos específicos

1. **Capturar mediciones periódicas y fiables** del nivel del agua en puntos críticos del cauce mediante sensores autónomos.
2. **Centralizar y procesar los datos recibidos** en una infraestructura de servidor que evalúe en tiempo real si se alcanzan los umbrales de prealerta o alarma.
3. **Automatizar el envío inmediato de avisos SMS** a los destinatarios configurados sin necesidad de intervención humana.
4. **Garantizar la disponibilidad y tolerancia a fallos** de las comunicaciones y servicios críticos ante condiciones meteorológicas adversas.
5. **Registrar un histórico de mediciones y alertas** que permita auditar incidentes y ajustar futuros umbrales de prevención.

## 1.5. Interesados

| Interesado | Relación con el proyecto | Necesidad principal |
|---|---|---|
| Ayuntamiento / Servicios municipales | Promotor y responsable de la gestión local | Disponer de información temprana del caudal para activar protocolos municipales |
| Protección Civil / Servicios de emergencia | Operadores de respuesta ante incidentes | Recibir alertas fiables y con antelación para coordinar evacuaciones o cortes de vías |
| Vecinos y propietarios cercanos al cauce | Usuarios afectados directamente por posibles crecidas | Recibir avisos inmediatos en su teléfono móvil sin depender de conexión a Internet |
| Agricultores y ganaderos de la zona | Usuarios con bienes y animales en zonas inundables | Contar con margen de tiempo suficiente para poner a salvo ganado y maquinaria |
| Administrador de sistemas (ASIR) | Responsable técnico del diseño, despliegue y mantenimiento | Asegurar la estabilidad, seguridad, monitorización y continuidad del servicio |
| Confederación Hidrográfica | Organismo regulador de la cuenca fluvial | Supervisar el cumplimiento normativo y recibir datos hidrológicos |
> **Nota:** Documentación inicial en fase de revisión para el Proyecto Intermodular de 2.º de ASIR.
