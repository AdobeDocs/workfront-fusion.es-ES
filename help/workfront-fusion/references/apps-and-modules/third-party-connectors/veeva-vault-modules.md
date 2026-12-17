---
title: Módulos de Veeva Vault
description: En un escenario de Adobe Workfront Fusion, puede automatizar los flujos de trabajo que utilizan Veeva Vault, así como conectarlo a varias aplicaciones y servicios de terceros.
author: Becky
feature: Workfront Fusion
exl-id: 2ef967b6-0a69-4801-8574-5f17c9ce991d
TQID: 'https://experienceleague.adobe.com/pZThAMSHKt13YUQ3F3MABQiBmxH374XDZBRHElGj05s'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 76135cf3f4591ad9462c59ba780abd5fd492f8cf
workflow-type: tm+mt
source-wordcount: '4415'
ht-degree: 14%
---
# Módulos de Veeva Vault

En un escenario de Adobe Workfront Fusion, puede automatizar los flujos de trabajo que utilizan Veeva Vault, así como conectarlo a varias aplicaciones y servicios de terceros.

Para obtener instrucciones sobre cómo crear un escenario, consulte los artículos en [Crear escenarios: índice de artículos](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md).

Para obtener información acerca de los módulos, consulte los artículos en [Módulos: índice de artículos](/help/workfront-fusion/references/modules/modules-toc.md).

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
   <p>Si su organización tiene un paquete de Workfront Select o Prime que no incluye la automatización y la integración de Workfront, su organización debe adquirir Adobe Workfront Fusion.</li></ul>
   </td> 
  </tr>
 </tbody> 
</table>

Para obtener más información sobre el contenido de esta tabla, consulte [Requisitos de acceso en la documentación](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

Para obtener información sobre las licencias de Adobe Workfront Fusion, consulte [licencias de Adobe Workfront Fusion](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/license-automation-vs-integration.md).

+++

## Requisitos previos

Para utilizar los módulos Veeva Vault, debe tener una cuenta Veeva Vault.

## Conexión de Veeva Vault a Workfront Fusion

Puede crear una conexión a su cuenta de Veeva Vault directamente desde un módulo de Veeva Vault.

Al crear una conexión, puede seleccionar si desea utilizar una contraseña o la autenticación OAuth2. Existen dos tipos de conexión OAuth2. Una utiliza el tipo de concesión de credenciales de cliente y la otra utiliza el tipo de concesión de código de autorización.

### Conectarse a Veeva Vault usando un nombre de usuario y una contraseña

1. En cualquier módulo de Veeva Vault, haga clic en **Agregar** junto al campo Conexión.
1. En el campo **Tipo de conexión**, seleccione `Veeva Username Password`.
1. Cumplimente los campos siguientes.

   <table style="table-layout:auto"> 
     <col> 
     <col> 
     <tbody> 
      <tr> 
       <td role="rowheader">Nombre de la conexión</td> 
       <td> <p>Introduzca un nombre para la conexión.</p> </td> 
      </tr> 
      <tr>
        <td role="rowheader">Nombre de usuario</td>
        <td>
          <p>Introduzca el nombre de usuario para la cuenta de Veeva Vault.</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">Contraseña</td>
        <td>
          <p>Introduzca la contraseña de la cuenta de Veeva Vault.</p>
        </td>
      </tr>
      <tr> 
       <td role="rowheader">DNS de Vault</td> 
       <td>Introduzca su Veeva Vault DNS (nombre de dominio).</p><p>Para localizar el DNS de Veeva Vault, examine la URL que utiliza para acceder a Veeva Vault.</p>Por ejemplo, en la dirección URL <code>https://my-dns.veevavault.com</code>, el DNS es <code>my-dns</code>. No es necesario que introduzca la dirección URL completa.</td> 
      </tr> 
     </tbody> 
    </table>

1. Haga clic en **[!UICONTROL Continuar]** para crear la conexión y volver al módulo.

### Conectarse a Veeva Vault mediante la autenticación OAuth2

Hay dos tipos de conexión OAuth2 para Veeva Vault. Select el tipo de conexión que coincide con sus requisitos de autenticación:

* `Veeva Oauth 2`: utiliza el tipo de concesión de credenciales de cliente.
* `Veeva Oauth 2 (authorization code)`: utiliza el tipo de concesión Código de autorización.

Los campos son los mismos para ambos tipos de conexión.

1. En cualquier módulo de Veeva Vault, haga clic en **Agregar** junto al campo Conexión.
1. En el campo **Tipo de conexión**, seleccione `Veeva Oauth 2` o `Veeva Oauth 2 (authorization code)`.
1. Cumplimente los campos siguientes.

   <table style="table-layout:auto"> 
     <col> 
     <col> 
     <tbody> 
      <tr> 
       <td role="rowheader">Nombre de la conexión</td> 
       <td> <p>Introduzca un nombre para la conexión.</p> </td> 
      </tr> 
      <tr> 
       <td role="rowheader">Proveedor del servidor de autorización</td> 
       <td> <p>Select es el proveedor que desea utilizar para esta autenticación.</p> 
       <p><b>NOTA:</b> Veeva Vault usa las credenciales del cliente de Azure AD cuando Azure está seleccionado como el proveedor del servidor de autorización.</p>
       </td> 
      </tr> 
      <tr> 
       <td role="rowheader">Host de ping</td> 
       <td> <p>Si utiliza PingFederate, introduzca el host de ping.</p> </td> 
      </tr> 
      <tr>
        <td role="rowheader">Ámbito</td>
        <td>
          <p>Introduzca el ámbito de esta conexión. El ámbito debe tener el formato <code>{Application ID URI}/.default</code>. El URI del ID de aplicación debe pertenecer al recurso o la aplicación que expone los permisos.</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">ID de inquilino</td>
        <td>
          <p>Si usa el Azure AD/Microsoft Entra ID para el proveedor del servidor de autorización, escriba el identificador de inquilino para esta conexión.</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">ID de cliente</td>
        <td>
          <p>Introduzca el ID de cliente para la aplicación Veeva Vault que utilizará esta conexión.</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">Secreto de cliente</td>
        <td>
          <p>Introduzca el Secreto del cliente para la aplicación Veeva Vault que utilizará esta conexión.</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">ID de perfil</td>
        <td>
          <p>Introduzca el ID del perfil de OAuth2 / Open ID Connect.</p>
        </td>
      </tr>
      <tr> 
       <td role="rowheader">DNS de Vault</td> 
       <td>Introduzca su Veeva Vault DNS (nombre de dominio).</p><p>Para localizar el DNS de Veeva Vault, examine la URL que utiliza para acceder a Veeva Vault.</p>Por ejemplo, en la dirección URL <code>https://my-dns.veevavault.com</code>, el DNS es <code>my-dns.veevavault.com</code>. </td> 
      </tr> 
      <tr>
        <td role="rowheader">El tiempo de caducidad de su sesión en minutos</td>
        <td>
          <p>Introduzca la hora de caducidad de la sesión, en minutos.</p>
        </td>
      </tr>
     </tbody> 
    </table>

1. Haga clic en **[!UICONTROL Continuar]** para crear la conexión y volver al módulo.


## Módulos Veeva Vault y sus campos

Al configurar los módulos de Veeva Vault, Workfront Fusion muestra los campos que se indican a continuación. Junto con estos, pueden mostrarse campos adicionales de Veeva Vault, según factores como el nivel de acceso en la aplicación o el servicio. El título en negrita en un módulo indica un campo obligatorio.

Si ve el botón Asignar encima de un campo o función, puede utilizarlo para establecer variables y funciones para ese campo. Para obtener más información, consulte [Asignar información de un módulo a otro](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Conmutador Asignar](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [Documento](#document)
* [Objeto](#object)
* [Extracción de varios archivos](#multi-file-extract)
* [Carga de varios archivos](#multi-file-load)
* [Ensayo de archivos](#file-staging)
* [Otros](#other)

### Documento

* [Crear un solo documento](#create-a-single-document)
* [Crear una sola relación de documento](#create-a-single-document-relationship)
* [Creación de varias anotaciones](#create-multiple-annotations)
* [Crear varios documentos](#create-multiple-documents)
* [Crear varias relaciones de documento](#create-multiple-document-relationships)
* [Eliminar un solo documento](#delete-a-single-document)
* [Eliminar una sola relación de documento](#delete-a-single-document-relationship)
* [Eliminar varias anotaciones](#delete-multiple-annotations)
* [Eliminar varias relaciones de documento](#delete-multiple-document-relationships)
* [Descargar un archivo](#download-file)
* [Exportar documentos](#export-documents)
* [Obtener un solo documento](#get-a-single-document)
* [Obtener anotaciones de documento](#get-document-annotations)
* [Obtener relaciones del documento](#get-document-relationships)
* [Iniciar acción de usuario](#initiate-user-action)
* [Enumerar documentos](#list-documents)
* [Recuperar resultados de exportación del documento](#retrieve-document-export-results)
* [Actualizar un solo documento](#update-a-single-document)
* [Actualizar varias anotaciones](#update-multiple-annotations)
* [Actualizar varios documentos](#update-multiple-documents)

#### Crear un solo documento

Este módulo crea un solo documento, enlace o plantilla.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select indica si desea crear un documento, un enlace o una plantilla.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">  <p>Campos de Select</p> </td> 
   <td> <p>Select especifica los campos para los que desea introducir datos y, a continuación, introduzca los datos en esos campos.</td> 
  </tr> 
 </tbody> 
</table>

#### Crear una sola relación de documento

Este módulo de acción crea una relación entre dos documentos

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Identificador del documento</p> </td> 
   <td> <p>Introduzca o asigne el ID del documento en el que desea que se origine la relación.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Versión</p> </td> 
   <td> <p>Select o asigne el ID de la versión para la que desea crear una relación.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Identificador de documento de destino</p> </td> 
   <td> <p>Introduzca el ID del documento al que apunta la relación.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Versión principal de Target</p> </td> 
   <td> <p>Introduzca la versión principal del documento de destino. Este es el número antes del punto.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Versión menor de destino</p> </td> 
   <td> <p>Introduzca la versión principal del documento de destino. Este es el número después del punto.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Tipo de relación</p> </td> 
   <td> <p>Escriba o asigne el tipo de relación que desea crear.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### Creación de varias anotaciones

Este módulo de acción le permite crear hasta 500 anotaciones.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Anotaciones</p> </td> 
   <td> <p>Para cada anotación que desee agregar, haga clic en <b>Agregar elemento</b> y rellene los datos descritos en <a href="#annotation-fields" class="MCXref xref">Campos de anotación</a> en este artículo.</p> </td> 
  </tr> 
 </tbody> 
</table>

##### Campos de anotación

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Tipo de anotación </td> 
   <td> <p>Select es el tipo de anotación que desea crear.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Introduzca o asigne el tipo de marca de posición que desea utilizar para esta anotación.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Número de página</p> </td> 
   <td> <p>Introduzca o asigne el número de página donde desea que aparezca esta anotación.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Coordenada X</p> </td> 
   <td> <p>Introduzca o asigne la coordenada X de la marca de posición.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Coordenada Y</p> </td> 
   <td> <p>Introduzca o asigne la coordenada Y de la marca de posición.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Ancho</p> </td> 
   <td> <p>Introduzca o asigne el ancho de la marca de posición.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Altura</p> </td> 
   <td> <p>Introduzca o asigne el alto de la marca de posición.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Estilo</p> </td> 
   <td> <p>Introduzca o asigne el estilo de la marca de posición.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Referencia</p> </td> 
   <td> <p>Una referencia permite que la anotación haga referencia a un origen externo. Para cada referencia que desee agregar a la anotación, haga clic en <b>Agregar elemento</b> e introduzca el tipo, el identificador de versión del documento y una anotación de la referencia.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Campos de Select</p> </td> 
   <td> <p>Select especifica los campos para los que desea proporcionar valores y, a continuación, introduzca los valores en cada campo. Los campos disponibles dependen del tipo de anotación.</p> </td> 
  </tr> 
 </tbody> 
</table>


#### Crear varios documentos

Este módulo crea varios documentos o plantillas utilizando un archivo CSV.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select si desea crear plantillas o documentos.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">  <p>Datos de archivo</p> </td> 
   <td> <p>Asigne el archivo CSV que se utilizará para crear los documentos.</td> 
  </tr> 
 </tbody> 
</table>

#### Crear varias relaciones de documento

Este módulo de acción configura varias relaciones de documento.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo de entrada</p> </td> 
   <td> <p>Select especifica el tipo de entrada que proporciona para crear estas relaciones.</p> <ul><li>CSV</li><li>JSON</li></ul></td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Datos de archivo</p> </td> 
   <td> <p>Si utiliza un archivo CSV, introduzca o asigne los datos del archivo CSV.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Datos de relaciones</p> </td> 
   <td> <p>Si usa JSON, para cada relación que desee agregar, haga clic en <b>Agregar elemento</b> y rellene los datos descritos en <a href="#relationship-fields" class="MCXref xref">Campos de relación</a> en este artículo.</p> </td> 
  </tr> 
 </tbody> 
</table>

##### Campos de relación

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">ID de documento de Source </td> 
   <td> <p>Introduzca o asigne el ID del documento en el que desea que se origine la relación.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Versión principal de Source</p> </td> 
   <td> <p>Introduzca la versión principal del documento de origen. Este es el número antes del punto.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Versión menor de Source</p> </td> 
   <td> <p>Introduzca la versión principal del documento de origen. Este es el número después del punto.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Identificador de documento de destino</p> </td> 
   <td> <p>Introduzca el ID del documento al que apunta la relación.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Versión principal de Target</p> </td> 
   <td> <p>Introduzca la versión principal del documento de destino. Este es el número antes del punto.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Versión menor de destino</p> </td> 
   <td> <p>Introduzca la versión principal del documento de destino. Este es el número después del punto.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Tipo de relación</p> </td> 
   <td> <p>Escriba o asigne el tipo de relación que desea crear.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### Eliminar un solo documento

Este módulo elimina un solo documento, enlace o plantilla.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select indica si desea eliminar un documento, un enlace o una plantilla.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>ID de documento/ID de cuaderno/nombre de plantilla</p> </td> 
   <td> <p>Select el elemento que desea eliminar.</td> 
  </tr> 
 </tbody> 
</table>

#### Eliminar una sola relación de documento

Este módulo de acción elimina una relación de un documento

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Identificador del documento</p> </td> 
   <td> <p>Introduzca o asigne el ID del documento de origen de la relación que desea eliminar.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Versión</p> </td> 
   <td> <p>Select o asigne el ID de la versión para la que desea eliminar una relación.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>ID de relación</p> </td> 
   <td> <p>Introduzca o asigne el ID de la relación que desea eliminar.</td> 
  </tr> 
 </tbody> 
</table>

#### Eliminar varias anotaciones

Este módulo de acción elimina las anotaciones. El usuario debe tener permisos para eliminar anotaciones en Veeva Vault. Puede eliminar hasta 500 anotaciones.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Anotaciones</p> </td> 
   <td> <p>Para cada anotación que desee eliminar, haga clic en <b>Agregar elemento</b> e introduzca los campos siguientes.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Identidad</p> </td> 
   <td> <p>Introduzca o asigne el ID de la anotación que desea eliminar.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>ID de versión de documento</p> </td> 
   <td> <p>Introduzca o asigne el número de versión del documento que contiene la anotación que desea eliminar.</td> 
  </tr> 
 </tbody> 
</table>

#### Eliminar varias relaciones de documento

Este módulo de acción elimina las relaciones de varios documentos

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo de entrada</p> </td> 
   <td> <p>Select especifica el tipo de entrada que proporciona para eliminar estas relaciones.</p> <ul><li>CSV</li><li>JSON</li></ul></td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Datos de archivo</p> </td> 
   <td> <p>Si utiliza un archivo CSV, introduzca o asigne los datos del archivo CSV.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Datos de relaciones</p> </td> 
   <td> <p>Si usa JSON, para cada relación que desee agregar, haga clic en <b>Agregar elemento</b> e introduzca el identificador de la relación.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### Descargar archivo

Este módulo descarga un documento, una versión de documento o una plantilla de Veeva Vault.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select si desea descargar un documento o una plantilla.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo de descarga</p> </td> 
   <td> <p>Select si desea descargar un documento o una versión de documento.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>ID de documento/nombre de plantilla</p> </td> 
   <td> <p>Introduzca o asigne el ID del documento o el nombre de la plantilla que desea descargar.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Extraer documento</p> </td> 
   <td> <p>Si está descargando un documento, active esta opción para retirar el documento antes de descargarlo.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Versión</p> </td> 
   <td> <p>Si está descargando una versión de documento, seleccione la versión que desea descargar.</td> 
  </tr> 
 </tbody> 
</table>

#### Exportar documentos

Este módulo exporta los documentos especificados, incluidos los orígenes, las representaciones y el texto.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select indica si desea eliminar un documento, un enlace o una plantilla.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Fuente</p> </td> 
   <td> <p>Active esta opción para incluir archivos de origen en la exportación.</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Representaciones</p> </td> 
   <td> <p>Active esta opción para incluir archivos de representaciones en la exportación.</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Todas las versiones</p> </td> 
   <td> <p>Active esta opción para incluir todas las versiones de los archivos de documento en la exportación.</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Texto</p> </td> 
   <td> <p>Active esta opción para incluir el texto del documento de origen en la exportación.</p></td> 
  </tr> 
 </tbody> 
</table>

#### Obtener un solo documento

Este módulo recupera los metadatos de un solo documento, enlace o plantilla.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select indica si desea recuperar datos de un documento, un enlace o una plantilla.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>ID de documento/ID de cuaderno/nombre de plantilla</p> </td> 
   <td> <p>Select muestra los campos para los que desea recuperar datos.</td> 
  </tr> 
 </tbody> 
</table>

#### Obtener anotaciones de documento

Este módulo recupera anotaciones de una versión específica del documento. Puede recuperar todas las anotaciones o elegir recuperar solo ciertos tipos de anotaciones.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Identificador del documento</p> </td> 
   <td> <p>Select o asigne el documento para el que desea recuperar anotaciones. </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Versión</p> </td> 
   <td> <p>Select o asigne el ID de la versión para la que desea recuperar anotaciones.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Número máximo de anotaciones devueltas</td> 
   <td>Introduzca o asigne el número máximo de anotaciones que desea que el módulo devuelva durante cada ciclo de ejecución de escenario.</td> 
  </tr> 
 </tbody> 
</table>

#### Obtener relaciones del documento

Este módulo recupera todas las relaciones de un documento.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Identificador del documento</p> </td> 
   <td> <p>Select o asigne el documento para el que desea recuperar relaciones. </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Versión</p> </td> 
   <td> <p>Select o asigne el ID de la versión para la que desea recuperar las relaciones.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Número máximo de relaciones devueltas</td> 
   <td>Introduzca o asigne el número máximo de relaciones que desea que devuelva el módulo durante cada ciclo de ejecución de escenario.</td> 
  </tr> 
 </tbody> 
</table>

#### Iniciar acción de usuario

Este módulo inicia acciones en documentos y carpetas, como enviar un documento para su revisión o cambiar su estado.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select indica si desea realizar una acción en un documento o en un enlace.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Documento / Cuaderno</p> </td> 
   <td> <p>Select el documento o el enlace en el que desea realizar la acción.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Versión del documento/ Versión del cuaderno</p> </td> 
   <td> <p>Select el documento o el enlace en el que desea realizar la acción.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Acción</p> </td> 
   <td> <p>Select la acción que se va a realizar en el documento o en el enlace.</td> 
  </tr> 
 </tbody> 
</table>

#### Enumerar documentos

Este módulo enumera todos los documentos del tipo seleccionado.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select si desea enumerar documentos, carpetas o plantillas.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Número máximo de resultados devueltos</td> 
   <td>Introduzca o asigne el número máximo de registros que desea que el módulo devuelva durante cada ciclo de ejecución de escenario.</td> 
  </tr> 
 </tbody> 
</table>

#### Recuperar resultados de exportación del documento

Este módulo devuelve los resultados de una exportación de documento solicitada anteriormente.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>ID de trabajo</p> </td> 
   <td> <p>Introduzca o asigne el ID del trabajo para el que desea obtener resultados. </p> </td> 
  </tr> 
  </tbody> 
</table>

#### Actualizar varias anotaciones

Este módulo de acción actualiza hasta 500 anotaciones.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Anotaciones</p> </td> 
   <td> <p>Para cada anotación que desee actualizar, haga clic en <b>Agregar elemento</b> y rellene los datos descritos en <a href="#annotation-fields" class="MCXref xref">Campos de anotación</a> en este artículo.</p> </td> 
  </tr> 
  </tbody> 
</table>

#### Actualizar varios documentos

Este módulo actualiza varios documentos o plantillas mediante un archivo CSV.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select si desea crear plantillas o documentos</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">  <p>Datos de archivo</p> </td> 
   <td> <p>Asigne el archivo CSV que se utilizará para crear los documentos.</td> 
  </tr> 
 </tbody> 
</table>

#### Actualizar un solo documento

Este módulo actualiza un solo documento, enlace o plantilla.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select si desea crear un documento, una versión de documento, un enlace o una plantilla.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>ID/nombre</p> </td> 
   <td> <p>Si va a actualizar una plantilla, escriba un nombre nuevo para ella.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Nuevo nombre de plantilla</p> </td> 
   <td> <p>Introduzca o asigne el ID o el nombre del objeto que desea actualizar.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader">  <p>Campos de Select</p> </td> 
   <td> <p>Select especifica los campos para los que desea introducir datos y, a continuación, introduzca los datos en esos campos.</td> 
  </tr> 
 </tbody> 
</table>

### Objeto

* [Crear un único registro de objeto](#create-a-single-object-record)
* [Eliminar un único registro de objeto](#delete-a-single-object-record)
* [Obtener un solo objeto](#get-a-single-object)
* [Enumerar registros de objetos](#list-objects-records)
* [Actualizar un único registro de objeto](#update-a-single-object-record)

#### Crear un único registro de objeto

Este módulo crea, copia o copia profunda un único registro de objeto.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select especifica si se debe crear o copiar un registro, o si se debe copiar un registro en profundidad.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Modo de migración</td> 
   <td>Si crea o copia un registro, habilite esta opción para crear o actualizar registros de objeto en un estado no inicial y con una validación mínima, crear registros inactivos y establecer campos estándar y administrados por el sistema como <code>createdby_v</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Sin déclencheur</td> 
   <td>Si se establece en true y el modo de migración está habilitado, el módulo omite todos los Déclencheur de sistema, estándar, déclencheur de SDK personalizados y  de acción.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nombre de objeto</td> 
   <td>Escriba o asigne el valor del campo name__v del objeto, como <code>product__v</code>, <code>country__v</code> o <code>custom_object__c</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID de registro</td> 
   <td>Si va a realizar una copia profunda de un registro, seleccione el registro que desea copiar.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Campos de registro</td> 
   <td>Si está realizando una copia profunda de un registro, seleccione los campos para los que desea proporcionar valores y, a continuación, proporcione esos valores.</td> 
  </tr> 
 </tbody> 
</table>

#### Eliminar un único registro de objeto

Este módulo elimina o elimina en cascada un único registro de objeto. Al eliminar un registro en cascada, se eliminan el registro y todos sus objetos secundarios.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select indica si se elimina un registro o si se elimina en cascada un registro.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nombre de objeto</td> 
   <td>Select el objeto que desea eliminar.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID de registro</td> 
   <td>Select devuelve el identificador del registro que desea eliminar.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID externo</td> 
   <td>En lugar del ID de registro, puede utilizar este ID externo de documento definido por el usuario.</td> 
  </tr> 
 </tbody> 
</table>

#### Obtener un solo objeto

Este módulo recupera metadatos configurados en un registro de objeto específico de su almacén.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nombre de objeto</td> 
   <td>Select el objeto para el que desea recuperar los metadatos.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID de registro</td> 
   <td>Select devuelve el ID del registro para el que desea recuperar los metadatos.</td> 
  </tr> 
 </tbody> 
</table>

#### Enumerar registros de objetos

Este módulo recupera todos los objetos Vault en el Vault autenticado.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Recuperación de etiquetas localizadas</p> </td> 
   <td> <p>Select Sí para recuperar cadenas localizadas (traducidas) para los campos de objeto label y label_plural.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Número máximo de resultados devueltos</td> 
   <td>Introduzca o asigne el número máximo de registros que desea que el módulo devuelva durante cada ciclo de ejecución de escenario.</td> 
  </tr> 
 </tbody> 
</table>

<!--#### Update a single object record-->

Este módulo actualiza los campos de un registro de objeto existente.

Este módulo crea, copia o copia profunda un único registro de objeto.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select especifica si se debe crear o copiar un registro, o si se debe copiar un registro en profundidad.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Modo de migración</td> 
   <td>Habilite esta opción para crear o actualizar registros de objeto en un estado no inicial y con una validación mínima, crear registros inactivos y establecer campos estándar y administrados por el sistema como <code>createdby_v</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Sin déclencheur</td> 
   <td>Si el modo de migración está habilitado, puede habilitar esta opción para omitir todos los Déclencheur del sistema, estándar, personalizados, de SDK y de acción.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nombre de objeto</td> 
   <td>Escriba o asigne el valor del campo name__v del objeto, como <code>product__v</code>, <code>country__v</code> o <code>custom_object__c</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID de registro</td> 
   <td>Select devuelve el ID del registro que se va a actualizar.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Estado</td> 
   <td>Especifique el estado del ciclo de vida del registro cuando <code>X-VaultAPI-MigrationMode</code> esté establecido en verdadero.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Etiqueta de estado</td> 
   <td>Especifique el tipo de estado de ciclo de vida del registro cuando <code>X-VaultAPI-MigrationMode</code> se establezca en verdadero. Utilice el formato <code>base:object_lifecycle:</code> seguido del tipo de estado de objeto.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Campos de registro</td> 
   <td>Si está realizando una copia profunda de un registro, seleccione los campos para los que desea proporcionar valores y, a continuación, proporcione esos valores.</td> 
  </tr> 
 </tbody> 
</table>

### Extracción de varios archivos

* [Extraer varios archivos](#extract-multiple-files)
* [Recuperar resultados de extracción](#retrieve-extract-results)

#### Extraer varios archivos

Este módulo de acción crea un trabajo de carga para extraer uno o más archivos de datos.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Archivos de datos</td> 
   <td>Para cada archivo que desee extraer, haga clic en <b>Agregar elemento</b> e introduzca lo siguiente:
   <ul>
   <li>Tipo de objeto</li>
   <li>Criterios de VQL (opcional): para filtrar el conjunto de datos para incluir solo archivos que cumplan criterios específicos, introduzca los criterios en Lenguaje de consulta de Vault (VQL).</li>
   </ul>
    </td> 
  </tr> 
 </tbody> 
</table>

#### Recuperar resultados de extracción

Este módulo de acción recupera los resultados de una solicitud de extracción especificada.



<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>ID de trabajo</p> </td> 
   <td> <p>Introduzca o asigne el trabajo para el que desea recuperar los resultados. Puede asignarlo desde el módulo Extraer archivos de datos.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Identificador de tarea</td> 
   <td> <p>Introduzca o asigne la tarea para la que desea recuperar los resultados. Puede asignarlo desde el módulo Extraer archivos de datos.</p> </td> 
  </tr> 
 </tbody> 
</table>

### Carga de varios archivos

* [Cargar varios archivos](#load-multiple-files)
* [Recuperar resultados de registro](#retrieve-log-results)

#### Cargar varios archivos

Este módulo crea un trabajo de carga y carga un conjunto de archivos de datos.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Archivo</td> 
   <td>Introduzca o asigne la ruta de archivo al archivo CSV que utilizará este trabajo.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Pedido</td> 
   <td>Introduzca o asigne el orden de la lista de archivos.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Sin déclencheur</td> 
   <td>Select Sí para omitir déclencheur de registro o documento.</td> 
  </tr> 
 </tbody> 
</table>

#### Recuperar resultados de registro

Este módulo de acción recupera un registro de los resultados del trabajo del cargador.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>ID de trabajo</p> </td> 
   <td> <p>Introduzca o asigne el trabajo para el que desea recuperar los resultados. Puede asignar esto desde el módulo Cargar archivos de datos.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Identificador de tarea</td> 
   <td> <p>Introduzca o asigne la tarea para la que desea recuperar los resultados. Puede asignar esto desde el módulo Cargar archivos de datos.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Tipo</td> 
   <td> <p>Select indica si desea recuperar los trabajos correctos o fallidos.</p> </td> 
  </tr> 
 </tbody> 
</table>

### Ensayo de archivos

#### Lista de elementos en ruta

Este módulo devuelve una lista de archivos y carpetas para la ruta de acceso especificada.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Elija su directorio de inicio</td> 
   <td>Select el directorio principal desde el que desea enumerar los elementos.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Pedido</td> 
   <td>Introduzca o asigne el orden de la lista de archivos.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Sin déclencheur</td> 
   <td>Select Sí para omitir déclencheur de registro o documento.</td> 
  </tr> 
 </tbody> 
</table>

### Otros

* [Realizar una llamada API personalizada](#make-a-custom-api-call)
* [Realizar una llamada de API personalizada (heredada)](#make-a-custom-api-call-legacy)
* [Realización de una consulta VQL](#make-a-vql-query)
* [Leer registros](#read-logs)

#### Realizar una llamada API personalizada

Este módulo de acción realiza una llamada personalizada a la API de Veeva Vault. Admite varios tipos de cuerpo de solicitud.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión</td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">URL</td> 
   <td>Escriba una ruta relativa a <code>baseurl/api/v</code>.  Por ejemplo, <code>/objects/documents</code> No incluya <code>baseurl/api/v/</code>, ya que ya está incluido.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Método</td> 
   <td> <p>Seleccione el método de petición HTTP que necesita para configurar la llamada API. Para obtener más información, consulte <a href="/help/workfront-fusion/references/modules/http-request-methods.md" class="MCXref xref">Métodos de petición HTTP</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Encabezados</td> 
   <td> <p>Añada los encabezados de la solicitud en forma de objeto JSON estándar.</p> <p>Por ejemplo: <code>{"Content-type":"application/json"}</code></p> <p>Workfront Fusion añade los encabezados de autorización para usted.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Cadena de consulta</td> 
   <td> <p>Añada la consulta para la llamada API en forma de objeto JSON estándar.</p> <p>Por ejemplo: <code>{"name":"something-urgent"}</code></p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Tipo de cuerpo</td> 
   <td> <p>Select el tipo de cuerpo que desea enviar con la solicitud:</p>
     <ul>
       <li><code>urlencoded</code></li>
       <li><code>multipart_form_data</code></li>
       <li><code>raw</code></li>
       <li><code>binary</code></li>
     </ul>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Solicitar contenido</td> 
   <td> <p>Si utiliza un tipo de cuerpo sin procesar o binario, introduzca o asigne el contenido del cuerpo para la llamada de API.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Campos</td> 
   <td> <p>Si usa un tipo de cuerpo de datos de formulario multiparte o con codificación de dirección URL, o un tipo de cuerpo binario, para cada campo para el que desee agregar datos, haga clic en <b>Agregar elemento</b> e introduzca la clave y el valor del campo.</p> </td> 
  </tr> 
 </tbody> 
</table>


#### Realizar una llamada de API personalizada (heredada)

Este módulo de acción realiza una llamada personalizada a la API de Veeva Vault. Este módulo solamente admite el tipo de cuerpo `raw`. Para usar otros tipos de cuerpo, usa el módulo [Realizar una llamada de API personalizada](#make-a-custom-api-call).

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión</td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">URL</td> 
   <td>Escriba una ruta relativa a <code>baseurl/api/v</code>.  Por ejemplo, <code>/objects/documents</code> No incluya <code>baseurl/api/v/</code>, ya que ya está incluido.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Método</td> 
   <td> <p>Seleccione el método de petición HTTP que necesita para configurar la llamada API. Para obtener más información, consulte <a href="/help/workfront-fusion/references/modules/http-request-methods.md" class="MCXref xref">Métodos de petición HTTP</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Encabezados</td> 
   <td> <p>Añada los encabezados de la solicitud en forma de objeto JSON estándar.</p> <p>Por ejemplo: <code>{"Content-type":"application/json"}</code></p> <p>Workfront Fusion añade los encabezados de autorización para usted.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Cadena de consulta</td> 
   <td> <p>Añada la consulta para la llamada API en forma de objeto JSON estándar.</p> <p>Por ejemplo: <code>{"name":"something-urgent"}</code></p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Cuerpo</td> 
   <td> <p>Añada el contenido del cuerpo para la llamada API en forma de objeto JSON estándar.</p> <p>Nota:  <p>Cuando utilice afirmaciones condicionales como <code>if</code> en su JSON, coloque las comillas fuera de la afirmación condicional.</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td> 
  </tr> 
 </tbody> 
</table>

#### Realización de una consulta VQL

Este módulo realiza una consulta utilizando el lenguaje de consulta Vault (VQL).

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select si desea crear plantillas o documentos</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">  <p>Datos de archivo</p> </td> 
   <td> <p>Asigne el archivo CSV que se utilizará para crear los documentos.</td> 
  </tr> 
 </tbody> 
</table>

#### Leer registros

Este módulo devuelve datos de las pistas de auditoría

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Conexión </td> 
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de Veeva Vault a Workfront Fusion, consulte <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Conectar Veeva Vault a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo de auditoría</p> </td> 
   <td> <p>Select es el tipo de auditoría para el que desea recuperar datos.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Fecha de inicio</p> </td> 
   <td> <p>Introduzca o asigne la fecha de inicio de las auditorías que desee recuperar.</p><p>Para obtener una lista de los formatos de fecha y hora compatibles, consulte <a href="/help/workfront-fusion/references/mapping-panel/data-types/type-coercion.md" class="MCXref xref">Coerción de tipos</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Fecha de finalización</p> </td> 
   <td> <p>Introduzca o asigne la fecha de finalización de las auditorías que desee recuperar.</p><p>Para obtener una lista de los formatos de fecha y hora compatibles, consulte <a href="/help/workfront-fusion/references/mapping-panel/data-types/type-coercion.md" class="MCXref xref">Coerción de tipos</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>URL de resultado </p> </td> 
   <td> <p>CSV de Select si desea obtener la dirección URL para descargar un CSV con el resultado.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Número máximo de resultados devueltos</td> 
   <td>Introduzca o asigne el número máximo de registros que desea que el módulo devuelva durante cada ciclo de ejecución de escenario.</td> 
  </tr> 
 </tbody> 
</table>
