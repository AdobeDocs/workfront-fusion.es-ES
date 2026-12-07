---
content-type: reference
title: Establecer la configuración del escenario
description: Puede configurar opciones específicas para escenarios en el panel Configuración de escenarios.
author: Becky
feature: Workfront Fusion
exl-id: 105e3d39-b0ef-4c22-901d-fb4f29e685a9
TQID: 'https://experienceleague.adobe.com/3EtKXHUMeJ7FL9pEJpYVpT59fvnlyeC1BMpMK2KGD6M'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '2005'
ht-degree: 29%
---
# Establecer la configuración del escenario

Puede configurar opciones específicas para escenarios en el panel Configuración de escenarios.

>[!NOTE]
>
>Workfront Fusion está cambiando el editor de escenarios a una nueva experiencia. Durante esta transición, tanto las experiencias clásicas como las nuevas están disponibles y puede cambiar entre ellas en cualquier momento. Recomendamos utilizar la nueva experiencia. Para obtener más información, consulte [Experiencias nuevas y clásicas](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/scenario-editor.md#new-and-classic-experiences) en el artículo Editor de escenarios.

## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo.

<table style="table-layout:auto">
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Paquete de Adobe Workfront</td> 
   <td> <p>Cualquier paquete del flujo de trabajo de Adobe Workfront y cualquier paquete de integración y automatización de Adobe Workfront</p><p>Workfront Ultimate</p><p>Paquetes Workfront Prime y Select, con una compra adicional de Workfront Fusion.</p> </td> 
  </tr> 
  <tr data-mc-conditions=""> 
   <td role="rowheader">Licencias de Adobe Workfront</td> 
   <td> <p>Estándar</p><p>Trabajo o superior</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Producto</td> 
   <td>
   <p>Si su organización tiene un paquete de Workfront Select o Prime que no incluye la automatización y la integración de Workfront, su organización debe adquirir Adobe Workfront Fusion.</li></ul>
   </td> 
  </tr>
 </tbody> 
</table>

Para obtener más información sobre el contenido de esta tabla, consulte [Requisitos de acceso en la documentación](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

+++

## Abrir la configuración del escenario

* [Abra la configuración de escenario en la nueva experiencia (recomendado)](#open-the-scenario-settings-in-the-new-experience-recommended)
* [Abra la configuración de escenario en la experiencia clásica](#open-the-scenario-settings-in-the-classic-experience)

### Abra la configuración de escenario en la nueva experiencia (recomendado)

1. Haga clic en **Escenarios** en el panel izquierdo.
1. Busque el escenario que desee y haga clic en el nombre.
1. Haga clic en cualquier lugar del escenario para ingresar al editor de escenarios.
1. Haga clic en el icono **Configuración de escenario** ![Icono de configuración de escenario](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/assets/scenario-settings-icon-new.png) en el área Controles.

   Es posible que tenga que hacer clic primero en el icono de tres puntos del área Controles para verlo.

   En el panel [!UICONTROL Configuración de escenario] que se muestra, puede configurar varias opciones avanzadas para el escenario.
1. Habilite o deshabilite la configuración de Escenario según sea necesario. Consulte [Opciones de configuración de escenarios](#scenario-settings-options) a continuación.

### Abra la configuración de escenario en la experiencia clásica

1. Haga clic en **Escenarios** en el panel izquierdo.
1. Busque el escenario que desee y haga clic en el nombre.
1. Haga clic en cualquier lugar del escenario para ingresar al editor de escenarios.
1. Haga clic en el icono de engranaje situado cerca de la esquina inferior izquierda de la página.

   ![Configuración de escenario](assets/scenario-settings-350x221.png)

   En el panel [!UICONTROL Configuración de escenario] que se muestra, puede configurar varias opciones avanzadas para el escenario.
1. Habilite o deshabilite la configuración de Escenario según sea necesario. Consulte [Opciones de configuración de escenarios](#scenario-settings-options) a continuación.

## Opciones de configuración de escenarios

### Descripción

Aquí puede escribir una descripción para el escenario, que aparecerá en la lista Escenarios. Las descripciones están limitadas a 240 caracteres.

Haga clic en **[!UICONTROL Describir con IA]** para que AI genere una descripción del escenario automáticamente, según los módulos y la configuración del escenario.

### [!UICONTROL Procesamiento secuencial]

Esta opción fuerza que todas las ejecuciones se produzcan en orden y es principalmente relevante para los webhooks y para las ejecuciones incompletas.

Cuando se habilita el procesamiento secuencial, se desactivan las ejecuciones paralelas del escenario.

**Webhooks instantáneos**: Si un déclencheur de webhook está configurado como `instant` y el &quot;Procesamiento secuencial&quot; está habilitado, todas las cargas instantáneas de webhook se pondrán en cola y se procesarán en el orden en que lleguen. Esto puede resultar útil cuando se procesan eventos de sistemas externos en un orden exacto.

>[!NOTE]
>
>Habrá retrasos de procesamiento automático a medida que cada carga útil se procese antes de que se inicie la siguiente.

El procesamiento secuencial limita un escenario a un trabajador cada vez, lo que puede ralentizarlo. Para obtener más información, consulte [Procesamiento secuencial](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#sequential-processing) en el artículo Acelerar los escenarios.

**Ejecuciones incompletas**: si también está habilitada la opción &quot;Ejecuciones incompletas&quot;, si se produce un error durante la ejecución de un escenario, este se detendrá. A continuación, se produce una de las siguientes acciones:

* Si la opción Sequential processing está **habilitada**, Workfront Fusion deja de procesar la secuencia preexistente hasta que se resuelven todas las ejecuciones incompletas.
* Si la opción de procesamiento secuencial está **deshabilitada**, el escenario seguirá ejecutándose según su programación, acompañado de repetidos intentos de volver a ejecutar las ejecuciones incompletas.

  Para obtener más información sobre las ejecuciones incompletas, vea [Ver y resolver ejecuciones incompletas](/help/workfront-fusion/manage-scenarios/view-and-resolve-incomplete-executions.md).

  >[!NOTE]
  >
  >El procesamiento secuencial puede provocar un retraso en la ejecución de un escenario. Si todavía hay ejecuciones incompletas en la cola cuando se activa un escenario instantáneo o uno programado está configurado para ejecutarse, este se ejecutará después de que se hayan completado todas las ejecuciones antes de que esté en la cola.
  >
  >Si el caso de uso para sus escenarios no requiere procesamiento secuencial, se recomienda desactivar la opción de procesamiento secuencial.

  Para obtener más información sobre la programación, consulte [Programar un escenario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md).

### Los datos son confidenciales

Una vez ejecutado un escenario, puede mostrar de forma predeterminada información sobre los datos que han procesado los módulos en el escenario. Si no desea almacenar esta información, habilite la opción [!UICONTROL Datos confidenciales].

>[!IMPORTANT]
>
>Si habilita esta opción, puede resultar difícil resolver los errores que pueden producirse durante la ejecución de un escenario.

### [!UICONTROL Permitir el almacenamiento de ejecuciones incompletas]

Esta opción determina cómo procede Adobe Workfront Fusion si se produce un error durante la ejecución de un escenario. Con esta opción habilitada, el escenario se detiene y se mueve a la carpeta de ejecución incompleta. Esto le ofrece la posibilidad de solucionar el problema y seguir ejecutando desde el lugar en el que se detuvo el escenario. Si esta opción está desactivada, la ejecución del escenario se detiene y se inicia una fase de reversión.

Para obtener más información sobre las ejecuciones incompletas, vea [Ver y resolver ejecuciones incompletas](/help/workfront-fusion/manage-scenarios/view-and-resolve-incomplete-executions.md).

### Habilitar la pérdida de datos

Esta opción tiene que ver con la activación de la pérdida de datos si Workfront Fusion no puede guardar un paquete en la cola de ejecuciones incompletas (por ejemplo, debido a la falta de espacio libre). Con esta opción habilitada, los datos se pierden para evitar interrupciones en la ejecución general del escenario. Esto resulta útil en escenarios en los que la prioridad más alta es la ejecución continua y los datos erróneos entrantes no son tan importantes.

Aparte de esto, al ejecutar un escenario, un módulo a veces puede encontrar un archivo que sea más grande que el tamaño máximo permitido. En este caso, Workfront Fusion se ejecuta de acuerdo con la configuración de la opción [!UICONTROL Habilitar pérdida de datos] y se muestra un mensaje de advertencia.

Para obtener más información sobre las ejecuciones incompletas, vea [Ver y resolver ejecuciones incompletas](/help/workfront-fusion/manage-scenarios/view-and-resolve-incomplete-executions.md).

Para obtener más información sobre el tamaño máximo de archivo, consulte [Protecciones de rendimiento de Fusion](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#files).

Para obtener más información sobre las advertencias, consulte [Tipos de error](/help/workfront-fusion/references/errors/error-processing.md).

### [!UICONTROL Confirmación automática]

La configuración [!UICONTROL Confirmación automática] se aplica a las transacciones y define cómo se procesa un escenario. Esta opción está activada de forma predeterminada en los nuevos escenarios.

* **Activado:** La fase de confirmación de cada módulo se inicia inmediatamente después de que se haya completado la fase de operación de ese módulo. Los datos se confirman de inmediato y no se pueden restaurar si se produce un error.
* **Desactivado:** No se realiza ninguna confirmación hasta que se complete la fase de operación para todos los módulos del escenario.

No todos los módulos admiten la transaccionalidad. Las transacciones sólo son compatibles con módulos marcados con la etiqueta &quot;ACID&quot;.

Desactive [!UICONTROL confirmación automática] cuando necesite que todos los módulos se realicen correctamente antes de confirmar los cambios. Por ejemplo, desactívelo cuando un error en un módulo posterior deba revertir los cambios realizados por módulos anteriores.

Para obtener información acerca de cómo afecta la configuración de confirmación a las ejecuciones con errores, vea [[!UICONTROL déclencheur de confirmación en último lugar]](#commit-trigger-last) y [[!UICONTROL Permitir el almacenamiento de ejecuciones incompletas]](#allow-storing-of-incomplete-executions).

### [!UICONTROL déclencheur de confirmación el último]

La configuración [!UICONTROL Confirmar déclencheur del último] controla cuándo se confirma el módulo de déclencheur. Esta opción está activada de forma predeterminada en los nuevos escenarios.

* **Activado:** El déclencheur se confirma solamente después de que el resto de la ejecución del escenario se realice correctamente. Si un módulo falla, el déclencheur no se confirma, por lo que el elemento con error se recoge de nuevo en la siguiente ejecución.
* **Desactivado:** El déclencheur se confirma antes de la ejecución. Un elemento que falla más adelante en la ejecución puede omitirse sin previo aviso.

Deje [!UICONTROL Confirmar déclencheur en último lugar] activado a menos que tenga un motivo específico para desactivarlo. Por ejemplo, desactívelo cuando el reprocesamiento de un elemento fallido pueda causar efectos secundarios duplicados.

### Número máximo de ciclos

>[!NOTE]
>
>Debe activar la casilla de verificación **Mostrar configuración avanzada** para ver esta opción.


La configuración de más ciclos puede resultar útil cuando desea evitar la interrupción de la conexión a un servicio de terceros y garantizar que todos los registros se procesen dentro de la ejecución de un escenario.

* Si el escenario comienza con un activador de sondeo, el ajuste define el número máximo de ciclos permitidos durante la ejecución del escenario.

  Para obtener más información sobre los déclencheur de sondeo, consulte [déclencheur de sondeo](/help/workfront-fusion/get-started-with-fusion/understand-fusion/module-overview.md#polling-triggers) en el artículo Información general del módulo.

* Si el escenario comienza con un activador instantáneo, el ajuste se ignora y todos los eventos pendientes se procesan durante una sola ejecución de escenario, un evento por ciclo.

  Para obtener más información sobre los déclencheur instantáneos, consulte [déclencheur instantáneos](/help/workfront-fusion/get-started-with-fusion/understand-fusion/module-overview.md#instant-triggers) en el artículo Información general del módulo.

* Si el escenario no comienza con un activador (instantáneo/sondeo), siempre se realiza el número máximo de ciclos especificado.

>[!BEGINSHADEBOX]

**Ejemplos:** Workfront > [!UICONTROL Observar registro] observa nuevos problemas que se producen y Workfront >[!UICONTROL Convertir objeto] convierte la nueva solicitud en un proyecto y le asigna la plantilla adecuada.

![Configuración de escenario](assets/new-scenario-settings-ex-1.png)

La configuración [!UICONTROL más ciclos] solo se aplica cuando se programa la ejecución del escenario. Al usar el botón [!UICONTROL Ejecutar una vez], se tiene en cuenta la configuración del ciclo.

#### El número máximo de ciclos se establece en 1 (predeterminado)

![Número máximo de ciclos](assets/new-max-number-cycles.png)

El número máximo de ciclos en el módulo Workfront > Ver registros está establecido en `10`.
Si se envían 100 solicitudes a Workfront y el campo Número máximo de ciclos se establece en 10, entonces se dejan 90 archivos sin procesar después de ejecutar un escenario. Los siguientes 10 archivos se procesan en la posterior ejecución de escenario programada.

#### El número máximo de ciclos se establece en 10

El número máximo de ciclos en el módulo Workfront > Ver registros está establecido en `10`.

Si se añaden 100 archivos a la carpeta Dropbox y la opción Número máximo de ciclos se define en 10, se procesarán 10 archivos durante el primer ciclo, los 10 archivos siguientes en el segundo, los 10 archivos siguientes en el tercer ciclo, etc., hasta que se procesen todos los archivos.

Todos los archivos se procesan en un escenario de ejecución.

Puede ver los ciclos ya ejecutados en el área Historial de la página Detalles del escenario.

Para obtener más información acerca de esta página, vea [Detalles del escenario](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/scenario-details.md).

>[!ENDSHADEBOX]

Para obtener información sobre el uso del número máximo de ciclos con procesamiento secuencial para controlar la rapidez con la que se ejecuta un escenario, consulte [Procesamiento por lotes secuencial](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#sequential-batching) en el artículo Acelerar los escenarios.

### Número de errores consecutivos

Define el número máximo de intentos de ejecución consecutivos antes de desactivar la ejecución de un escenario (excluyendo `DataError`, `DuplicateDataError`, `ModuleTimeoutError` y `ConnectionError`).

Para obtener más información sobre los errores, consulte [Tipos de error](/help/workfront-fusion/references/errors/error-processing.md).

>[!NOTE]
>
>Si un escenario comienza con un activador instantáneo, la configuración se ignora y el escenario se desactiva inmediatamente después de que se haya producido el primer error.

### Notificar al recibir una advertencia/Notificar al recibir un error/Notificar cuando un escenario esté deshabilitado

Para establecer una anulación a nivel de escenario para un tipo de notificación, marque o desmarque la casilla junto al tipo de notificación.

Para obtener información sobre la configuración de notificaciones, incluidas las invalidaciones en el nivel de escenario, consulte [Establecer opciones de notificación](/help/workfront-fusion/set-up-and-manage-workfront-fusion/set-up-and-manage-orgs-and-teams/set-up-orgs-teams-and-users/set-team-notification-options.md).

### Registros de depuración temporales

>[!NOTE]
>
>* Los registros de depuración temporales solo están disponibles en el nuevo diseñador de escenarios y únicamente si la característica está habilitada para su organización.
>* Para cambiar la configuración se requiere permiso para editar el escenario.

Los detalles de solicitud y respuesta no se conservan para cada ejecución programada o desencadenada, ya que ocupan mucho espacio de almacenamiento. Correr una vez siempre los mantiene.

Para recopilar detalles de solicitud y respuesta para las ejecuciones regulares del escenario, elija cuánto tiempo desea recopilarlos:

* Durante la siguiente 1 hora
* Para el día siguiente
* Para la siguiente ejecución
* Para las siguientes 10 ejecuciones

El cambio se aplica de inmediato. No es necesario que guarde el escenario.

Mientras que los registros de depuración temporales están activados, la configuración muestra cuándo permanecen activados hasta que se producen o cuántas ejecuciones quedan. Para dejar de recopilar los detalles de la solicitud y la respuesta antes de entonces, haz clic en **Desactivar**.

Los registros de depuración se desactivan automáticamente cuando se agota el tiempo o el número de ejecuciones. Cada ejecución cuenta, incluidas las ejecuciones programadas que no encuentran datos nuevos.

>[!NOTE]
>
>Los registros de depuración temporales solo están disponibles en la nueva experiencia y solo si la función está habilitada para su organización. Para cambiar esta configuración, debe tener permiso para editar el escenario.

<!-- BECKY CHECK ME: section added from the 10/23/26 release notes. Confirm the exact option labels, where the setting sits in the panel (I placed it before Worker pool), and the access requirement wording. Add a screenshot. -->

### Grupo de trabajo

>[!NOTE]
>
>Esta configuración solo es visible si se cumplen las dos condiciones siguientes:
>
>* Es administrador o propietario de una organización
>* Hay más de un grupo de trabajadores asociado a su organización

Esta configuración asigna el escenario a un grupo de trabajadores específico asociado a su organización, lo que le permite dedicar recursos a escenarios de alta prioridad.

<!--

>[!NOTE]
>
>Organizations can request provisioning of one additional worker pool (for a total of 2).

-->
