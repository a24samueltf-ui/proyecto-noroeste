# Análisis de requisitos

## Proyecto Noroeste Diseño S.L.

## 1. Requisitos funcionales

| ID | Descripción | Prioridad |
| --- | --- | --- |
| RF01 | El sistema deberá permitir guardar los documentos en una ubicación compartida a la que se acceda desde los equipos de los trabajadores. | Must |
| RF02 | El sistema deberá permitir que cada trabajador tenga su propia cuenta de usuario y retirar el acceso a quien deje la empresa. | Must |
| RF03 | El sistema deberá impedir que los documentos de facturación y nóminas los vea alguien que no sea de administración o dirección. | Must |
| RF04 | El sistema deberá realizar una copia de seguridad automática cada día. | Must |
| RF05 | El sistema deberá permitir restaurar documentos de los últimos 30 días. | Must |
| RF06 | El sistema deberá permitir el acceso remoto a los recursos autorizados de cada trabajador. | Must |
| RF07 | El sistema deberá enviar avisos cuando fallen los servidores o las copias de seguridad. | Should |
| RF08 | El sistema deberá tener un panel para consultar el estado general de los servicios. | Could |

## 2. Requisitos no funcionales

| ID | Descripción | Prioridad |
| --- | --- | --- |
| RNF01 | El almacenamiento deberá tener una capacidad útil mínima de 4 TB para los documentos. | Must |
| RNF02 | Si falla el almacenamiento, el acceso a los datos deberá recuperarse en un máximo de 2 horas. | Must |
| RNF03 | Las comunicaciones del acceso remoto deberán ir cifradas. | Must |
| RNF04 | El acceso remoto deberá soportar 6 conexiones simultáneas. | Must |
| RNF05 | Deberá poder incorporarse a nuevos trabajadores sin sustituir toda la infraestructura. | Should |
| RNF06 | Deberá existir documentación técnica de cómo funciona la infraestructura. | Must |

## 3. Justificación de prioridades

- **Requisito:** RF04
- **Justificación:** Must. El director dice que lo más importante es no perder información de los clientes.

- **Requisito:** RF07
- **Justificación:** Should. Al no tener informáticos les interesa recibir avisos, pero el sistema funciona sin ellos.

- **Requisito:** RF08
- **Justificación:** Could. El cliente dice que el panel "sería interesante", no que sea obligatorio.

## 4. Restricciones del proyecto

| ID | Restricción | Implicaciones |
| --- | --- | --- |
| R01 | Presupuesto máximo de 8.000 €. | Hay que aprovechar lo que ya tienen. |
| R02 | Plazo máximo de seis semanas. | Casi no hay margen para retrasos. |
| R03 | Reutilizar los equipos existentes siempre que sea viable. | La solución tiene que funcionar con el servidor y el NAS actuales. |
| R04 | Conservar la información actual. | Hay que hacer copia antes de migrar y comprobar que no falta nada. |
| R05 | Minimizar las interrupciones en la jornada laboral (lunes a viernes, de 8:00 a 17:00). | Los trabajos que paren servicios se acuerdan antes con la dirección. |
| R06 | No se renuevan los ordenadores ni se hacen aplicaciones a medida. | Se trabaja con los 20 equipos actuales. |
| R07 | Solo hay 3 profesionales (responsable de proyecto, técnico de sistemas y técnico de redes y seguridad) y no están dedicados en exclusiva. | Hay que repartir bien las tareas al planificar. |

## 5. Criterios de aceptación

| Requisito | Criterio de aceptación |
| --- | --- |
| RF03 | Un usuario que no es de administración ni de dirección intenta abrir la carpeta de facturación y el acceso se le deniega. |
| RF05 | Se borra un documento y se restaura desde una copia de hace 30 días. Se cumple si vuelve completo. |
| RNF02 | Se simula una caída del almacenamiento y se mide el tiempo. Se cumple si los datos vuelven a estar accesibles en 2 horas o menos. |

## 6. Información pendiente de confirmar

1. ¿Los 8.000 € incluyen comprar hardware? El NAS tiene 4 TB en total y se piden al menos 4 TB útiles.
2. ¿En qué estado está el servidor de cinco años y se puede reutilizar?
3. ¿En cuánto tiempo hay que recibir un aviso cuando falle algo?
4. ¿Cuántos trabajadores nuevos esperan incorporar y en qué plazo?
