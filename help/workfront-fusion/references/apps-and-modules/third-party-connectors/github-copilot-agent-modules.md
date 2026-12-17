---
title: Módulos del agente de copiloto de GitHub
description: En un escenario de Adobe Workfront Fusion, puede enviar un mensaje de texto a GitHub Copilot y utilizar su respuesta en dicho escenario, así como conectarlo a varias aplicaciones y servicios de terceros.
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: f028260039043815e90f42a0ace4a3ba2b5a844f
workflow-type: tm+mt
source-wordcount: '2444'
ht-degree: 11%
---
# Módulos de [!DNL GitHub Copilot Agent]

Use [!DNL GitHub Copilot Agent] en Adobe Workfront Fusion para enviar un mensaje de texto a [!DNL GitHub Copilot] y usar su respuesta en su escenario. La aplicación se conecta a través de su cuenta de [!DNL GitHub], y los modelos y el acceso disponibles dependen de los requisitos de la cuenta de [!DNL Copilot] y de las directivas de [!DNL GitHub].

Para obtener instrucciones sobre cómo crear un escenario, consulte los artículos en [Crear escenarios: índice de artículos](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md).

Para obtener información acerca de los módulos, consulte los artículos en [Módulos: índice de artículos](/help/workfront-fusion/references/modules/modules-toc.md).

>[!NOTE]
>
>El conector [!DNL GitHub Copilot Agent] se encuentra en la versión beta.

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
   <td role="rowheader">Licencia de Adobe Workfront Fusion</td> 
   <td>
   <p>Basado en operaciones: disponible para organizaciones con licencias basadas en operaciones</p>
   <p>Basado en conector (heredado): Workfront Fusion for Work Automation and Integration </p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Producto</td> 
   <td>
   <p>Si su organización tiene un paquete de Workfront Select o Prime que no incluye la automatización y la integración de Workfront, su organización debe adquirir Adobe Workfront Fusion.</p>
   </td> 
  </tr>
 </tbody> 
</table>

Para obtener más información sobre el contenido de esta tabla, consulte [Requisitos de acceso en la documentación](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

Para obtener información sobre las licencias de Adobe Workfront Fusion, consulte [licencias de Adobe Workfront Fusion](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/license-automation-vs-integration.md).

+++

## Requisitos previos

* Debe tener acceso a Workfront Fusion y permiso para configurar el escenario y la conexión que desea utilizar.
* La cuenta de [!DNL GitHub] que usa la conexión debe tener acceso de [!DNL GitHub Copilot] que cumpla los requisitos.
* Para usar el modo de ejecución de **Start on GitHub**, la cuenta de [!DNL GitHub] también debe tener acceso al repositorio que seleccione y permiso para usar la ejecución del agente alojado en GitHub.
* [!DNL GitHub] reglas de organización o empresa, aprobación de aplicaciones, inicio de sesión único (SSO), permisos de token y límites de uso pueden afectar su acceso.
* El uso de [!DNL Copilot] puede conllevar cargos según el plan y las reglas de uso de [!DNL GitHub].

>[!NOTE]
>
>Una prueba de conexión correcta verifica su identidad [!DNL GitHub]. No comprueba que tiene el derecho o permiso para crear una tarea en la nube de [!DNL Copilot]. La lista de modelos disponibles para la conexión no prueba que todos los modos de ejecución estén autorizados para la cuenta.

## Conexión de [!DNL GitHub Copilot Agent] a Workfront Fusion {#connect-github-copilot-agent-to-workfront-fusion}

Puede conectar [!DNL GitHub Copilot Agent] a Workfront Fusion con una conexión OAuth de [!DNL GitHub] o con un token de grano fino de [!DNL GitHub].

* [Conectar el agente de copiloto de GitHub a Workfront Fusion mediante OAuth de GitHub](#connect-github-copilot-agent-to-workfront-fusion-using-github-oauth)
* [Conecte el agente de copiloto de GitHub a Workfront Fusion con un token preciso](#connect-github-copilot-agent-to-workfront-fusion-using-a-fine-grained-token)

### Conectar el agente de copiloto de GitHub a Workfront Fusion mediante OAuth de GitHub

1. Agregue un módulo [!DNL GitHub Copilot Agent] a su escenario.
1. En el campo **[!UICONTROL Autenticación]**, seleccione **[!UICONTROL OAuth de GitHub]**.
1. Haga clic en **[!UICONTROL Añadir]** junto al campo **[!UICONTROL conexión]**.
1. Rellene los campos siguientes según sea necesario:

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Connection name]</td>
      <td>Introduzca un nombre para la conexión.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Permitir acceso al repositorio privado]</td>
      <td>
       <p>Opcional. Esta opción está desactivada de forma predeterminada. Déjela desactivada si solo usa el modo de ejecución <b>Esperar en Fusion</b>.</p>
       <p>Para una aplicación OAuth [!DNL GitHub], al habilitar esta opción se solicita el ámbito <code>repo</code> amplio. No concede acceso únicamente al repositorio al que asigne un nombre en el módulo.</p>
       <p>Si cambia esta opción, vuelva a conectarse y apruebe el cambio en [!DNL GitHub] para que surta efecto. Al desactivar la opción, no se revoca una concesión existente. Para quitar la concesión, revoque la autorización de la aplicación en [!DNL GitHub].</p>
      </td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client ID]</td>
      <td>Campo avanzado opcional. Para usar un cliente OAuth [!DNL GitHub] personalizado, ingrese aquí su ID de cliente, junto con su secreto de cliente. Para utilizar el cliente OAuth de Workfront Fusion, deje este campo y el secreto del cliente en blanco.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client secret]</td>
      <td>Campo avanzado opcional. Si ha introducido un ID de cliente, introduzca el secreto de cliente para su cliente de OAuth [!DNL GitHub] personalizado. Nunca incluya un secreto de cliente en mensajes de solicitud, ejemplos, capturas de pantalla o mensajes de asistencia.</td>
     </tr>
    </tbody>
   </table>

1. Haga clic en **[!UICONTROL Continuar]**, inicie sesión en [!DNL GitHub] y autorice la aplicación.
1. Select la conexión que ha creado. El módulo carga los campos restantes.

De manera predeterminada, la conexión solicita <code>leer:user</code> , que no concede por sí solo acceso a repositorios privados. Si usa un token de usuario de aplicación [!DNL GitHub], configure los permisos del repositorio y el acceso a la instalación en [!DNL GitHub]. Al seleccionar un ámbito de OAuth, no se conceden esos permisos.

Workfront Fusion intenta actualizar una credencial de OAuth que caduca cuando [!DNL GitHub] ha emitido un token de actualización utilizable. Si falta la credencial de actualización, si ha caducado o está revocada, debe volver a conectarse.

### Conecte el agente de copiloto de GitHub a Workfront Fusion con un token preciso

1. En [!DNL GitHub], cree un token de acceso personal detallado con acceso al repositorio y permisos adecuados para la operación que desea realizar y que su organización permite.
1. Agregue un módulo [!DNL GitHub Copilot Agent] a su escenario.
1. En el campo **[!UICONTROL Autenticación]**, seleccione **[!UICONTROL token detallado de GitHub]**.
1. Haga clic en **[!UICONTROL Añadir]** junto al campo **[!UICONTROL conexión]**.
1. Escriba un nombre de conexión e ingrese su token en el campo **[!UICONTROL token detallado de GitHub]**.
1. Haga clic en **[!UICONTROL Continuar]** y, a continuación, seleccione la conexión que creó.

La conexión acepta tokens específicos (que comienzan por <code>github_path_</code>). Rechaza los tokens clásicos de acceso personal (que comienzan por <code>ghp_</code>).

Usted es responsable de reemplazar un token preciso cuando caduque. Workfront Fusion no actualiza los tokens que proporcione.

Es posible que un token detallado aceptado por la conexión aún no tenga permiso para realizar cada operación de [!DNL Copilot]. No conceda permisos más amplios únicamente para suprimir un error de autorización.

## Módulos de [!DNL GitHub Copilot Agent] y sus campos

Al configurar módulos de [!DNL GitHub Copilot Agent], Workfront Fusion muestra los campos que se indican a continuación. Además, es posible que aparezcan otros campos en función de factores como el nivel de acceso a la aplicación o al servicio. El título en negrita en un módulo indica un campo obligatorio.

Si ve el botón Asignar encima de un campo o función, puede utilizarlo para establecer variables y funciones para ese campo. Para obtener más información, consulte [Asignar información de un módulo a otro](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Conmutador Asignar](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [Procesamiento de una solicitud](#process-a-prompt)
* [Obtener estado de ejecución](#get-execution-status)

### Procesamiento de una solicitud

Este módulo envía una solicitud a [!DNL GitHub Copilot]. Según el modo de ejecución que seleccione, el módulo esperará una respuesta de texto o enviará una tarea a [!DNL GitHub].

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Authentication]</td>
   <td>Select especifica el tipo de conexión que desea utilizar: <b>[!UICONTROL GitHub OAuth]</b> (el valor predeterminado) o <b>[!UICONTROL GitHub token detallado]</b>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td>Select proporciona una conexión [!DNL GitHub] del tipo seleccionado. Para obtener instrucciones sobre cómo conectar [!DNL GitHub Copilot Agent] a Workfront Fusion, consulte <a href="#connect-github-copilot-agent-to-workfront-fusion" class="MCXref xref">Conectar el agente de copiloto de GitHub a Workfront Fusion</a> en este artículo.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Prompt]</td>
   <td>
    <p>Escriba o asigne el texto que desea enviar. El mensaje no puede estar en blanco y no puede tener más de 32 KiB de datos UTF-8. El límite se basa en bytes, no en caracteres.</p>
    <p>La solicitud se envió a [!DNL GitHub] y a [!DNL Copilot].</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Model]</td>
   <td>Select es un modelo. La lista de modelos depende de su cuenta de [!DNL GitHub]. El valor predeterminado es <b>[!UICONTROL Automatic]</b>. Si selecciona <b>[!UICONTROL Automatic]</b>, el módulo no informa de qué modelo se ha utilizado.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Modo de ejecución]</td>
   <td>
    <p>Select le muestra cómo desea que se ejecute el módulo:</p>
    <ul>
     <li><p><b>[!UICONTROL Wait in Fusion]</b> (valor predeterminado): el módulo espera una respuesta de texto y la pone a disposición de módulos posteriores.</p>
      <p>Para obtener más información, consulte <a href="#wait-in-fusion" class="MCXref xref">Esperar en Fusion</a>.</p></li>
     <li><p><b>[!UICONTROL Iniciar en GitHub]</b>: El módulo envía una tarea para un repositorio [!DNL GitHub] y vuelve después de que [!DNL GitHub] reconozca el mensaje. El módulo no espera a que finalice la tarea.</p>
      <p>Para obtener más información, consulte <a href="#start-on-github" class="MCXref xref">Iniciar en GitHub</a>.</p></li>
    </ul>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Repositorio de GitHub]</td>
   <td>Si ha seleccionado <b>[!UICONTROL Iniciar en GitHub]</b>, escriba el repositorio con el formato <code>owner/repository</code>. No introduzca una dirección URL ni un repositorio de GitLab.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Rama]</td>
   <td>Si ha seleccionado <b>[!UICONTROL Iniciar en GitHub]</b>, escriba el nombre de una rama [!DNL GitHub] que se asociará a la tarea. Si deja este campo en blanco, se utiliza la rama predeterminada. Este campo no crea una rama.</td>
  </tr>
 </tbody>
</table>

#### Esperar en Fusion

El módulo espera una respuesta de texto y la pone a disposición de módulos posteriores en su escenario.

* La respuesta es de solo texto. El módulo no puede acceder a los archivos del repositorio, ejecutar herramientas, crear ramas ni confirmar.
* Cada llamada es independiente. No puede reanudar una sesión de espera ni buscarla más tarde con el módulo **[!UICONTROL Obtener estado de ejecución]**.
* Un id. de ejecución que devuelva el módulo para este modo no significa que exista una tarea en la nube [!DNL GitHub].

Para ver un ejemplo del uso de este modo, vea [Ejemplo: Usar una respuesta de texto en un escenario](#example-use-a-text-response-in-a-scenario).

#### Iniciar en GitHub

El módulo envía una solicitud para el repositorio que seleccione y la devuelve cuando [!DNL GitHub] reconoce el envío.

* Se envió un resultado con el estado <code></code> no significa que la tarea se haya completado. Tampoco significa que se haya creado una rama, un compromiso o una solicitud de extracción.
* El agente remoto de [!DNL GitHub] puede usar herramientas y cambiar el repositorio, según sus permisos y directivas de [!DNL GitHub]. Los límites de solo texto de **[!UICONTROL Esperar en Fusion]** no se aplican a este modo.
* [!DNL GitHub] administra el tiempo de ejecución y la retención de la tarea después del envío. Al detener el escenario de Workfront Fusion no se cancela la tarea remota.
* No hay ningún módulo para cancelar una tarea remota. Workfront Fusion no vuelve a intentar automáticamente un envío de inicio.

>[!IMPORTANT]
>
>Si un envío falla de manera ambigua, es posible que ya exista una tarea [!DNL GitHub]. Antes de volver a intentarlo, compruebe el historial de tareas de [!DNL GitHub] y el identificador de ejecución o la dirección URL de tarea que el módulo devolvió. No configure los reintentos automáticos para este modo. No configure el tratamiento de errores de escenario para volver a enviar una operación de inicio sin comprobar primero.

Para ver la conversación y los resultados de la tarea, use [!DNL GitHub].

#### Salida

El módulo devuelve sus resultados en la colección **[!UICONTROL Data]**. Los campos que se devuelven dependen del modo de ejecución.

<table style="table-layout:auto">
 <col>
 <col>
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader"><b>Campo</b></td>
   <td><b>Esperar en Fusion</b></td>
   <td><b>Iniciar en GitHub</b></td>
   <td><b>Descripción</b></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL ID de ejecución]</td>
   <td>Sí</td>
   <td>Sí</td>
   <td>Para Esperar en Fusion, el ID de la sesión local. Para el inicio en GitHub, el ID de la tarea [!DNL GitHub] enviada.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Estado del conector]</td>
   <td><code>completed</code></td>
   <td><code>submitted</code></td>
   <td>El resultado del módulo. Este no es el estado final de una tarea [!DNL GitHub].</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Texto de respuesta (espera)]</td>
   <td>Sí</td>
   <td>No</td>
   <td>Texto que [!DNL Copilot] generó.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Modelo solicitado (espera)]</td>
   <td>Sí</td>
   <td>No</td>
   <td>El ID del modelo que se solicitó. Puede ser <code>auto</code>. No es necesariamente el modelo que [!DNL GitHub] utilizó.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Repositorio de GitHub]</td>
   <td>No</td>
   <td>Sí</td>
   <td>El repositorio que ha introducido.</td>
  </tr>
  <tr>
   <td role="rowheader">URL de tarea de [!UICONTROL GitHub (cuando se proporciona)]</td>
   <td>No</td>
   <td>A veces</td>
   <td>Dirección URL de la tarea, cuando [!DNL GitHub] proporcione una. No cree una URL de tarea a partir del ID de ejecución.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Iniciado en]</td>
   <td>Sí</td>
   <td>No</td>
   <td>Cuando se inició la operación.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL completado a las (espera)]</td>
   <td>Sí</td>
   <td>No</td>
   <td>Cuando se completó la respuesta.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Enviado el (Inicio)]</td>
   <td>No</td>
   <td>Sí</td>
   <td>Cuando se envió la tarea. No es la hora a la que se completó la tarea.</td>
  </tr>
 </tbody>
</table>

El resultado serializado, incluidos sus metadatos, no puede superar 1 MiB. Un resultado mayor provoca que el módulo falle. No se trunca.

### Obtener estado de ejecución

Este módulo lee el estado de una tarea que inició el [!DNL GitHub]. Es de solo lectura. Utilícelo para una tarea que **[!UICONTROL Start on GitHub]** haya enviado, no para una sesión de **[!UICONTROL Wait in Fusion]**.

El módulo lee el catálogo de sesiones remotas de [!DNL GitHub]. No reanuda la tarea, envía una solicitud, cancela la tarea ni devuelve el texto de respuesta de la tarea en la nube. Las tareas que el módulo puede ver dependen de la identidad [!DNL GitHub] de la conexión. No se limitan a tareas creadas por esta conexión.

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Authentication]</td>
   <td>Select especifica el tipo de conexión que desea utilizar: <b>[!UICONTROL GitHub OAuth]</b> o <b>[!UICONTROL GitHub token de grano fino]</b>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td>Select tiene una conexión [!DNL GitHub]. La identidad [!DNL GitHub] debe poder ver la tarea y el repositorio.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Repositorio de GitHub]</td>
   <td>Escriba el repositorio en el que se encuentra la tarea, con el formato <code>owner/repository</code>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL ID de ejecución]</td>
   <td>Escriba o asigne el Id. de ejecución que devolvió el módulo <b>[!UICONTROL Process a prompt]</b> cuando inició la tarea.</td>
  </tr>
 </tbody>
</table>

El módulo devuelve lo siguiente en la colección **[!UICONTROL Data]**:

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL ID de ejecución]</td>
   <td>El ID de ejecución que ha solicitado.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Repositorio de GitHub]</td>
   <td>El repositorio que ha seleccionado.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Estado del proveedor disponible]</td>
   <td><code>true</code> si [!DNL GitHub] proporcionó un estado de tarea. De lo contrario <code>false</code>.</td>
  </tr>
  <tr>
   <td role="rowheader">Estado de la tarea de [!UICONTROL GitHub]</td>
   <td>El estado de la tarea, exactamente como [!DNL GitHub] lo indica. Este campo no se devuelve si no hay ningún estado disponible. Un estado inactivo o ausente no significa que la tarea esté completa.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Iniciado en]</td>
   <td>Hora a la que [!DNL GitHub] informa de que se inició la tarea.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Actualizado el]</td>
   <td>Hora a la que [!DNL GitHub] notifica que la tarea se modificó por última vez.</td>
  </tr>
 </tbody>
</table>

Si la tarea no está visible, el módulo devolverá un <code>NOT_FOUND</code> error. Es posible que la tarea aún no esté indexada, que su conexión no pueda acceder o que ya no se pueda retener. El error no prueba que la tarea nunca existió. Para ver la conversación y los resultados, usa la dirección URL de la tarea que **[!UICONTROL Procesar un mensaje]** devolvió o el historial de tareas [!DNL GitHub].

## Ejemplo: Usar una respuesta de texto en un escenario

1. Agregue el módulo **[!UICONTROL Agente de copiloto de GitHub]** > **[!UICONTROL Procesar un mensaje]** a su escenario.
1. Select el tipo de autenticación y la conexión.
1. Deje **[!UICONTROL Modelo]** establecido en **[!UICONTROL Automático]** y seleccione **[!UICONTROL Esperar en Fusion]** en el campo **[!UICONTROL Modo de ejecución]**.
1. En el campo **[!UICONTROL Preguntar]**, escriba un mensaje que no contenga información confidencial. Por ejemplo, `Rewrite this update as two concise sentences: The connector setup is complete. Documentation review is next.`
1. Ejecute el módulo.
1. En el siguiente módulo, asigne **[!UICONTROL Datos]** > **[!UICONTROL Texto de respuesta (espera)]**.

La redacción de la respuesta varía. No use **[!UICONTROL Esperar en Fusion]** para solicitudes que necesiten inspeccionar un repositorio o crear una confirmación.

## Tiempos de espera

<!-- BECKY CHECK ME: The handoff says the 15-minute statement below is accurate only for a deployment whose administrator has set the module Common timeout to 900000 milliseconds. The QA value was confirmed, but the production value has not been verified. If the production timeout is absent, the code falls back to 20 seconds for Wait and Status, and 90 seconds for Start submission. Confirm the production value before publishing the statement. -->

El tiempo de espera de un módulo es de 15 minutos. El tiempo de espera incluye la validación y el inicio de la conexión. No limita cuánto tiempo se ejecuta una tarea [!DNL GitHub].

Al aumentar el tiempo de espera no se corrige un error de permisos y no se concede acceso a **[!UICONTROL Wait in Fusion]** a las herramientas del repositorio.

## Resolución de problemas

Los errores de estos módulos se denominan <code>CopilotAgentError</code>. Algunos errores incluyen la fase en la que se produjeron, como la creación de la sesión o el envío rápido. Utilice la fase para indicar un error de acceso de un tiempo de espera.

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">La conexión ha caducado o se produce un error de autenticación</td>
   <td>Vuelva a conectar su conexión de OAuth [!DNL GitHub] o reemplace un token detallado caducado. La actualización no puede restaurar el acceso revocado.</td>
  </tr>
  <tr>
   <td role="rowheader">Se produce un error prohibido, de directiva o de asignación de derechos</td>
   <td>Revise la idoneidad de [!DNL Copilot] de su cuenta, la aprobación de la aplicación, los permisos de token y repositorio, y las directivas de [!DNL GitHub]. Un error 403 por sí solo no identifica la causa.</td>
  </tr>
  <tr>
   <td role="rowheader">Se agota el tiempo de espera</td>
   <td>Pida al administrador que verifique el tiempo de espera del módulo. El tiempo de espera incluye el inicio y la validación. Si se agota el tiempo de espera de un envío de Comenzar en GitHub, compruebe el historial de tareas de [!DNL GitHub] antes de volver a enviarlo.</td>
  </tr>
  <tr>
   <td role="rowheader">La lista de modelos no se carga</td>
   <td>Compruebe su conexión y su acceso al servicio.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>NOT_FOUND</code> de Obtener estado de ejecución</td>
   <td>Compruebe el repositorio, el ID de ejecución y la visibilidad de [!DNL GitHub]. Es posible que la tarea aún no se haya indexado o que ya no se pueda retener.</td>
  </tr>
  <tr>
   <td role="rowheader">Se produce un error de límite de velocidad</td>
   <td>Compruebe su uso y cuota de [!DNL GitHub]. No vuelva a enviar automáticamente una tarea de Start on GitHub que sea ambigua.</td>
  </tr>
  <tr>
   <td role="rowheader">Se produce un error de red o TLS</td>
   <td>Pida al administrador que compruebe los certificados, DNS, conectividad y requisitos de proxy. No desactivar la verificación TLS.</td>
  </tr>
  <tr>
   <td role="rowheader">El mensaje o el resultado es demasiado grande</td>
   <td>Reduzca el contenido del mensaje o el tamaño de la respuesta que solicita. Los límites se basan en bytes, no en caracteres.</td>
  </tr>
 </tbody>
</table>

## Administración de datos

* Los indicadores se envían a [!DNL GitHub] y [!DNL Copilot], y los resultados pueden fluir a módulos posteriores en su escenario.
* Las tareas remotas pueden conservar el contexto del repositorio y el historial de tareas, según las directivas de [!DNL GitHub]. Al eliminar una sesión local no se elimina el historial remoto.
* Almacenar credenciales en conexiones de Workfront Fusion. Nunca los ponga en mensajes, código fuente, ejemplos de salida o capturas de pantalla.
