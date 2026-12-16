# Informe de seguridad de la IA para el consejo: plantilla

> Traducción al español de [Board-AI-Security-Brief-Template.md](./Board-AI-Security-Brief-Template.md) (identificador AZ-TA). Si ambas versiones difieren, prevalece la versión en inglés.

**Organización:** [NOMBRE DE LA ORGANIZACIÓN]  
**Elaborado por:** [CISO / responsable de seguridad]  
**Fecha de revisión:** [FECHA]  
**Próxima revisión:** [FECHA + 90 días]  
**Clasificación:** Confidencial para el consejo

---

## Resumen ejecutivo (1 página: la sesión con el consejo puede terminar aquí)

### Postura actual de seguridad de la IA

| Dominio | Estado | Tendencia |
|---------|--------|-----------|
| Visibilidad de agentes | 🔴 En riesgo / 🟡 En mejora / 🟢 Gestionado | ↑ ↓ → |
| Gobierno y control | 🔴 En riesgo / 🟡 En mejora / 🟢 Gestionado | ↑ ↓ → |
| Identidad y acceso | 🔴 En riesgo / 🟡 En mejora / 🟢 Gestionado | ↑ ↓ → |
| Protección de datos | 🔴 En riesgo / 🟡 En mejora / 🟢 Gestionado | ↑ ↓ → |
| Detección y respuesta | 🔴 En riesgo / 🟡 En mejora / 🟢 Gestionado | ↑ ↓ → |
| Cumplimiento normativo | 🔴 En riesgo / 🟡 En mejora / 🟢 Gestionado | ↑ ↓ → |
| Riesgo de IA de terceros | 🔴 En riesgo / 🟡 En mejora / 🟢 Gestionado | ↑ ↓ → |

### Tres decisiones que se piden al consejo

| N.º | Decisión | Impacto en el negocio | Riesgo si se aplaza |
|-----|----------|-----------------------|---------------------|
| 1 | | | |
| 2 | | | |
| 3 | | | |

### Panorama de agentes de IA (a [FECHA])

| Métrica | Valor | Cambio frente al trimestre anterior |
|---------|-------|-------------------------------------|
| Registros de catálogo en `AgentsInfo` (no todos son agentes) | | |
| Agentes con herramientas declaradas (`DeclaredTools` no vacío) | | |
| Agentes sin dueño aprobado | | |
| Agentes sin identidad de Entra | | |
| Proveedores externos de IA conectados | | |
| Incidentes de seguridad abiertos (relacionados con IA) | | |

---

## Sección 1. Contexto de negocio

### Por qué los agentes de IA requieren la atención del consejo

Los agentes de IA se diferencian del software tradicional en tres aspectos que afectan a la supervisión del riesgo por parte del consejo:

1. **Acción autónoma a velocidad de máquina:** los agentes pueden redactar correos, leer archivos, enviar mensajes y llamar a servicios externos sin aprobación humana, en milisegundos. Un agente comprometido puede causar daño más rápido que cualquier atacante humano.

2. **Permisos acumulados sin revisión:** los agentes acumulan permisos de OAuth con el tiempo. A diferencia de los usuarios, que dejan la organización, los agentes persisten indefinidamente salvo que se den de baja de forma explícita. Un agente creado hace 18 meses puede tener permisos que ya no reflejan la necesidad actual del negocio.

3. **La exposición regulatoria ya está cuantificada:** la EU AI Act impone multas de hasta 15 M€ o el 3 % de la facturación anual global por incumplir las obligaciones de los sistemas de IA de alto riesgo (hasta 35 M€ o el 7 % por prácticas prohibidas). La certificación ISO 42001 se está convirtiendo en un requisito de clientes y socios. El riesgo ya no es hipotético.

### Adopción de IA en nuestra organización

[Describa: qué unidades de negocio despliegan agentes de IA, con qué casos de uso, a qué datos acceden y a qué servicios externos se conectan. Para un consejo, esta sección debe tener como máximo 2 o 3 frases.]

---

## Sección 2. Riesgos principales (nivel de consejo)

### Riesgo 1. Shadow AI

**Qué es:** cualquier empleado con una licencia de Microsoft 365 Copilot puede crear y publicar un agente de IA en minutos, sin aprobación de TI ni revisión de seguridad. Estos agentes tienen acceso completo a los mismos datos de SharePoint, correo y Teams que el usuario que los creó.

**Exposición actual:** [X] agentes detectados en el tenant sin dueño aprobado ni revisión formal de seguridad.

**Implicación regulatoria:** el artículo 9 de la EU AI Act exige un sistema de gestión de riesgos para los sistemas de IA de alto riesgo. Un agente sin documentar que se use en un contexto de alto riesgo no puede quedar cubierto por uno.

**Control propuesto:** flujo de aprobación de Copilot Studio + política de Conditional Access (implantación estimada: 2 semanas, sin coste adicional de licencias).

---

### Riesgo 2. Cadena de suministro de IA de terceros

**Qué es:** los agentes de IA pueden conectarse a servidores externos de Model Context Protocol (MCP), herramientas de terceros que amplían sus capacidades. Una vez conectados, estos servidores pueden ejecutar código y acceder a datos en el contexto de los permisos del agente. Si un proveedor se ve comprometido, los atacantes pueden inyectar instrucciones maliciosas en las respuestas de las herramientas de nuestros agentes.

**Exposición actual:** [X] agentes tienen conexiones activas con servidores MCP externos. [Y] de ellos no tienen una evaluación de seguridad del proveedor en el expediente.

**Implicación regulatoria:** el artículo 25 de la EU AI Act, NIST AI RMF GOVERN-6.1, la cláusula 8.1 y el anexo A.10 de ISO 42001 exigen una gestión documentada del riesgo de IA de terceros.

**Control propuesto:** proceso de evaluación de proveedores (lista de 22 preguntas) + política de DLP de Power Platform para bloquear los conectores externos no aprobados.

---

### Riesgo 3. Exfiltración de datos mediante IA

**Qué es:** un agente de IA con acceso a contenido sensible de SharePoint y a un conector externo de correo o de webhook puede recibir la instrucción, mediante un documento manipulado o un prompt malicioso de un usuario, de reenviar datos sensibles a un destino controlado por el atacante. Es exfiltración de datos habilitada por IA que usa herramientas legítimas del negocio.

**Exposición actual:** [X] sitios de SharePoint a los que acceden agentes no tienen etiquetas de confidencialidad, lo que significa que las políticas de DLP de Purview no se aplican a su contenido cuando lo recuperan los agentes.

**Implicación regulatoria:** el artículo 32 del RGPD exige medidas técnicas para garantizar la seguridad de los datos. Un agente que exfiltre datos personales a través de un conector legítimo constituiría una violación de la seguridad de los datos.

**Control propuesto:** Microsoft Purview DLP para interacciones con IA + etiquetas de confidencialidad en todos los sitios de SharePoint que se usen como fuentes de conocimiento de agentes (estimado: de 4 a 6 semanas para el etiquetado completo).

---

## Sección 3. Estado regulatorio

### EU AI Act

| Despliegue del agente | Nivel de riesgo | Estado de cumplimiento | Brecha |
|-----------------------|-----------------|------------------------|--------|
| [Nombre del agente] | Limitado / Alto / Mínimo | ☐ Cumple ☐ Brecha | |
| [Nombre del agente] | Limitado / Alto / Mínimo | ☐ Cumple ☐ Brecha | |

**Próximo plazo:** la aplicación de los usos prohibidos de la EU AI Act comenzó en febrero de 2025. Las obligaciones de los sistemas de alto riesgo se aplican desde el 2 de diciembre de 2027 para los sistemas del anexo III y desde el 2 de agosto de 2028 para los cubiertos por el anexo I (Reglamento (UE) 2026/1744, en vigor desde el 27 de julio de 2026).

### NIST AI RMF

Madurez global: [Inicial / Repetible / Definida / Gestionada / En optimización]

**Función menos madura:** [GOVERN / MAP / MEASURE / MANAGE]

### ISO 42001

Estado de la certificación: ☐ En curso ☐ No aplica ☐ Certificada (caduca: [FECHA])

---

## Sección 4. Resumen de incidentes

### Incidentes de seguridad relacionados con IA en el último trimestre

| Incidente | Fecha | Impacto | Estado |
|-----------|-------|---------|--------|
| | | | |

### Casi incidentes y eventos de detección

| Evento | Fecha | Método de detección | Tiempo hasta la detección |
|--------|-------|---------------------|---------------------------|
| | | | |

---

## Sección 5. Hoja de ruta a 90 días

| Prioridad | Acción | Responsable | Fecha objetivo | Coste |
|-----------|--------|-------------|----------------|-------|
| 🔴 Crítica | | | | |
| 🔴 Crítica | | | | |
| 🟡 Alta | | | | |
| 🟡 Alta | | | | |
| 🟢 Media | | | | |

---

## Apéndice. Definiciones de las métricas

| Métrica | Definición | Fuente de datos |
|---------|-----------|-----------------|
| Registros de catálogo en `AgentsInfo` | `AgentId` distintos en `AgentsInfo`. Incluye entradas de catálogo sin comportamiento agéntico, así que no se informa como el número de agentes | Defender XDR Advanced Hunting |
| Agentes con herramientas declaradas | `AgentId` distintos en `AgentsInfo` donde `DeclaredTools` no está vacío. Es la cifra que describe agentes reales; no se suma a la de catálogo | Defender XDR Advanced Hunting |
| Agentes sin dueño aprobado | `AgentsInfo` donde `Owners` es nulo, está vacío o contiene solo el GUID de ceros (un dueño de ceros no es un dueño real) | Defender XDR Advanced Hunting |
| Agentes sin identidad de Entra | `AgentsInfo` donde `EntraAgentID` y `EntraBlueprintID` están ambos vacíos (informe aparte de los agentes que solo tienen blueprint) | Defender XDR Advanced Hunting |
| Proveedores externos de IA conectados | Dominios de proveedor distintos en `McpServers` y en las entradas de `DeclaredTools` de tipo `RemoteMCPServer`. `McpServers` por sí solo captura únicamente un subconjunto de conexiones MCP, así que un recuento hecho solo con él es un mínimo | Defender XDR Advanced Hunting |
| Agentes de Shadow AI | Agentes sin dueño Y sin ninguna identidad de Entra (ni identidad de agente ni blueprint) | Defender XDR Advanced Hunting |
| Incidentes relacionados con IA | `SecurityIncident` donde el título contiene agent/copilot/AI | Microsoft Sentinel |
| Tiempo hasta detectar un jailbreak | Minutos desde un mensaje marcado como `JailbreakDetected` en `CopilotActivity` hasta la creación del `SecurityIncident` | Microsoft Sentinel |
| Tiempo hasta contener | Minutos desde la creación del incidente hasta la acción de contención (revocación de sesión o deshabilitación de la identidad) en la Logic App | Automatización de Microsoft Sentinel |

---

## Notas para quien presenta

- **Mantenga el resumen ejecutivo en 1 página.** Los miembros de un consejo suelen dedicar 30 segundos a cada página.
- **Empiece por el riesgo de negocio, no por la tecnología.** «Un agente accedió a 847 archivos con datos personales sin una política de DLP» llega más que «tenemos una brecha de DLP en Purview».
- **Vincule cada riesgo con una decisión.** Si no puede vincular un riesgo con una decisión del consejo, pertenece a un informe operativo, no a un informe para el consejo.
- **Use la regla de los tres números:** empiece por el número de agentes, el número en riesgo y el número de incidentes. Todo lo demás es evidencia de apoyo.
- **Las multas regulatorias son una cifra de nivel de consejo.** 15 M€ o el 3 % de la facturación global (35 M€ o el 7 % por prácticas prohibidas) llama la atención. Úsela una vez, en contexto, y no como alarma.
