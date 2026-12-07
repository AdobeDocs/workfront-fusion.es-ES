---
title: Módulos de cadena
description: Con estos módulos, puede encadenar escenarios juntos, realizando una llamada a la otra.
author: Becky
feature: Workfront Fusion
exl-id: 21429f94-fe4c-4ccc-a8c0-d7573657fecc
TQID: 'https://experienceleague.adobe.com/AlHUrliXikCc3OVHiBTjLNQFndCf5qLzOLuBvnDTUfA'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '930'
ht-degree: 10%
---
# Módulos de cadena

>[!IMPORTANT]
>
>Esta función se encuentra en Beta y no se recomienda para flujos de trabajo de producción esenciales. Como función de Beta, el comportamiento puede cambiar y es posible que los casos extremos no se gestionen completamente.
>
>Para integraciones estables, considere la posibilidad de activar un segundo escenario a través de un gancho web utilizando un módulo de solicitud HTTP: este patrón utiliza primitivas totalmente compatibles y proporciona a cada escenario un control de ejecución independiente.
>
>Si decide usar escenarios encadenados, revise [Encadenar varios escenarios](/help/workfront-fusion/create-scenarios/plan-a-scenario/chain-scenarios.md) para obtener instrucciones de diseño.

Con los módulos Cadena, puede conectar un escenario a otro.

<!--This article will be about the specific module configuration-->

Para obtener instrucciones sobre cómo planear escenarios encadenados, vea [Encadenar varios escenarios](/help/workfront-fusion/create-scenarios/plan-a-scenario/chain-scenarios.md).

>[!NOTE]
>
>En lugar de configurar estos módulos manualmente, puede seleccionar los módulos existentes en un escenario y moverlos a un nuevo escenario secundario. Para obtener instrucciones, vea [Mover módulos a una cadena](/help/workfront-fusion/manage-scenarios/move-modules-to-a-chain.md).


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



## Módulos de cadena y sus campos

### Activadores

#### Recibir datos del elemento principal

Este módulo es el módulo de déclencheur en el escenario secundario y se activa mediante el módulo Invocar a un escenario secundario en el escenario principal. Recibe datos del escenario principal, que se pueden procesar en el escenario secundario.

Para configurar el módulo principal Recibir datos de:

1. Para utilizar una estructura de datos existente, en el campo Data structure, seleccione la estructura de datos que se utilizará para los datos de entrada del escenario.

   O

   Para crear una nueva estructura de datos para usarla como datos de entrada del escenario, haga clic en **Agregar** junto al campo Estructura de datos y cree la estructura de datos.

   Para obtener instrucciones sobre cómo crear una estructura de datos, vea [Estructuras de datos](/help/workfront-fusion/references/mapping-panel/data-types/data-structures.md).

1. Haga clic en **Aceptar** para guardar el módulo.

### Acciones

#### Llamar a un escenario secundario

Este módulo se encuentra en el escenario principal. Los campos reflejan la estructura de datos establecida en el módulo Recibir datos del principal en el escenario secundario.

>[!IMPORTANT]
>
> Revise lo siguiente antes de configurar este módulo en un escenario de producción:
>
> * **No habilitar el déclencheur de confirmación el último** en este escenario cuando Fire and Olvidar esté deshabilitado. El último déclencheur de confirmación volverá a intentar el escenario cuando suspenda la espera de una respuesta secundaria, lo que crea un bucle de reintento ilimitado.
> * **Tenga cuidado al colocar este módulo dentro de un iterador.** La distribución de un escenario secundario para cada elemento en un iterador grande crea una carga de plataforma significativa. Considere la posibilidad de integrar la lógica del escenario secundario o precalcular búsquedas compartidas fuera del iterador.
> * **Despedir y olvidar** significa que el padre no tiene visibilidad sobre si el hijo se ejecutó o tuvo éxito. Utilícelo únicamente cuando los errores secundarios se supervisen de forma independiente.
>
> Para obtener instrucciones de diseño completas, vea [Encadenar varios escenarios](https://experienceleague.adobe.com/en/docs/workfront-fusion/using/create-scenarios/plan-a-scenario/chain-scenarios).

>[!NOTE]
>
>* Puede seleccionar un escenario secundario existente o crear uno nuevo mediante este módulo.
>* Puede crear la estructura de datos al crear un escenario secundario.

Para configurar el módulo Llamar a un escenario secundario

1. Agregue el módulo Llamar a un escenario secundario a su escenario.
1. Para utilizar un escenario secundario existente, en el campo Cadena, seleccione el escenario secundario al que desee llamar.

   O

   Para crear un nuevo escenario secundario, haga clic en Agregar junto al campo Cadena. El escenario secundario aparece en una ventana independiente, con los módulos principal Recibir datos del principal y Devolver respuesta del principal.

   Los campos configurados en el módulo déclencheur del escenario secundario aparecen en el módulo Llamar a un escenario secundario.

1. Escriba o asigne la información que se va a pasar al escenario secundario en el módulo Llamar a un escenario secundario.
1. (Condicional) Si desea que el escenario principal continúe su ejecución sin esperar una respuesta del escenario secundario, habilite la opción **Fire and Olvidar**.

   Para obtener más información, vea [Cadena: esperar o activar y olvidar](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#chain-wait-or-fire-and-forget) en el artículo Acelerar escenarios.
1. Haga clic en **Aceptar** para guardar el módulo.

>[!NOTE]
>
>Si crea un nuevo escenario secundario para este módulo, el escenario secundario se abre en una ventana independiente del explorador, lo que permite ver y configurar los escenarios principal y secundario al mismo tiempo.

#### Devolver respuesta al elemento principal

Se encuentra en el escenario secundario y envía los datos de la estructura seleccionada al escenario principal. Puede asignar estos datos en módulos posteriores en el escenario principal.

>[!IMPORTANT]
>
> Si el escenario secundario tiene varias rutas, **debe** asegurarse de que se pueda obtener acceso a la respuesta de retorno al módulo principal desde cada ruta de ejecución. Si el módulo de respuesta de retorno se encuentra en una ruta que se omite o no se ejecuta, el escenario principal esperará indefinidamente una respuesta que nunca llegue.
>
> Agregue la respuesta Devolver al módulo principal después del enrutador, en una ruta que siempre se ejecute independientemente del resultado del enrutador, o agregue el control de errores para garantizar que siempre se devuelva una respuesta aunque se produzca un error.

Para configurar el módulo Agregar Respondedor:

1. Para utilizar una estructura de datos existente, en el campo Estructura de datos, seleccione la estructura de datos que se utilizará para los datos que el escenario secundario devuelve al escenario principal.

   O

   Para crear una nueva estructura de datos para los datos, haga clic en **Agregar** junto al campo Estructura de datos y cree la estructura de datos.

   Para obtener instrucciones sobre cómo crear una estructura de datos, vea [Estructuras de datos](/help/workfront-fusion/references/mapping-panel/data-types/data-structures.md).

1. Haga clic en **Aceptar** para guardar el módulo.
