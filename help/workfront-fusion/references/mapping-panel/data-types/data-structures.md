---
title: Estructuras de datos
description: Una estructura de datos es un documento que describe en detalle el formato de los datos que se transfieren a Adobe Workfront Fusion. En función de este documento, el editor de escenarios es capaz de averiguar qué módulo devuelve o recibe qué tipo de datos. Los documentos de estructura de datos suelen utilizarse para serializar o analizar formatos de datos como JSON, XML, CSV y otros.
author: Becky
feature: Workfront Fusion
exl-id: 93abf8a5-a3a1-448e-834b-1cc81b88036b
TQID: 'https://experienceleague.adobe.com/e8cGFEEP3-wxExVZNNRG8bf-6CbpN56xGTGbHSV6MVg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 0af92f493d112c77e38ceab1cf131405def57c68
workflow-type: tm+mt
source-wordcount: '672'
ht-degree: 29%
---
# Estructuras de datos

Una estructura de datos es un documento o patrón que describe en detalle el formato de los datos que se procesan en Adobe Workfront Fusion. En función de este documento, el editor de escenarios es capaz de averiguar qué módulo devuelve o recibe qué tipo de datos. Los documentos de estructura de datos suelen utilizarse para serializar o analizar formatos de datos como JSON, XML, CSV y otros.

Puede crear una estructura de datos desde la página Estructuras de datos o en la configuración del módulo que requiera la especificación de la estructura de datos.

Los tipos de datos admitidos se describen en el artículo [Tipos de datos](/help/workfront-fusion/references/mapping-panel/data-types/item-data-types.md).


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
   <p>Si su organización tiene un paquete de Workfront Select o Prime que no incluye la automatización y la integración de Workfront, su organización debe adquirir Adobe Workfront Fusion.</p>
   </td> 
  </tr>
 </tbody> 
</table>

Para obtener más información sobre el contenido de esta tabla, consulte [Requisitos de acceso en la documentación](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

+++

## Visualización y administración de estructuras de datos

La página Estructuras de datos enumera las estructuras de datos que posee su equipo. Para cada estructura, la lista muestra el nombre de la estructura, su ID y si el modo Estricto está activado.

Para ver y administrar estructuras de datos:

1. Haga clic en **[!UICONTROL Estructuras de datos]** en el panel izquierdo.
1. (Opcional) Para crear una estructura de datos, haga clic en **Crear estructura de datos**.

   Para obtener instrucciones sobre cómo crear una estructura de datos, consulte [Configurar la estructura de datos](/help/workfront-fusion/create-scenarios/map-data/data-stores.md#set-up-the-data-structure) en el artículo Crear y administrar almacenes de datos.
1. (Opcional) Para localizar una estructura de datos en la lista, escriba su nombre o ID en el campo **[!UICONTROL Buscar]**.
1. (Opcional) Para mostrar solo las estructuras que tienen el modo Estricto habilitado o deshabilitado, filtre la lista haciendo clic en el menú desplegable del encabezado de la columna **Estricto** y, a continuación, seleccionando el estado Estricto por el que desea filtrar.
1. (Opcional) Para ver los campos y el contenido anidado de una estructura, haga clic en **[!UICONTROL Ver estructura]** para esa estructura.
1. (Opcional) Para ver dónde se utiliza una estructura, haga clic en **[!UICONTROL Ver dependientes]** para esa estructura.

   Se enumeran los almacenes de datos y los escenarios que hacen referencia a la estructura. Haga clic en un almacén de datos o escenario para abrirlo.

1. (Opcional) Para cambiar los campos de una estructura o la configuración Estricta, haga clic en la marca de verificación situada junto a esa estructura de datos y, a continuación, haga clic en **Editar** en la barra de la parte inferior de la pantalla.

   Si los almacenes de datos o escenarios existentes pueden verse afectados por el cambio, aparece una advertencia antes de guardarlo.

1. (Opcional) Para eliminar una estructura, haga clic en la marca de verificación que hay junto a esa estructura de datos y, a continuación, haga clic en **Eliminar** en la barra de la parte inferior de la pantalla.

   * No se puede eliminar una estructura que utilice un almacén de datos.
   * Si los escenarios utilizan la estructura, aparece una advertencia. Para continuar, selecciona **[!UICONTROL Eliminar de todos modos]**.
   * Si Fusion no puede comprobar si la estructura está en uso, no la elimina.

1. (Opcional) Para eliminar varias estructuras a la vez, haga clic en la marca de verificación situada junto a las estructuras de datos que desee eliminar y, a continuación, haga clic en **Eliminar** en la barra situada en la parte inferior de la pantalla.

   Fusion omite las estructuras que no se pueden eliminar. Cuando termina, un resumen enumera lo que se eliminó, lo que se omitió y lo que falló.

## Generador de estructuras de datos

No siempre es necesario crear estructuras de datos. Workfront Fusion puede generar estructuras de datos a partir de datos existentes. Se proporciona una muestra de datos y, a continuación, el generador crea automáticamente una estructura de datos basada en esa muestra de datos. A continuación, puede modificar manualmente la estructura de datos creada si es necesario.

Para generar una estructura de datos, vea [Configurar la estructura de datos](/help/workfront-fusion/create-scenarios/map-data/data-stores.md#set-up-the-data-structure) en el artículo Almacenes de datos.

![Generador de estructura de datos](assets/data-structure-generator-350x341.jpg)
