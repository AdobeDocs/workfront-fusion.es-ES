---
title: Analizador en módulos de Acrobat
description: En un escenario de Adobe Workfront Fusion, puede cargar documentos a Analyser en Acrobat, buscar documentos procesados y recuperar la información estructurada extraída de ellos.
author: Becky
feature: Workfront Fusion, Digital Content and Documents
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
source-git-commit: 9ac4e656c05bdb453f45bf1c3610d36e2fbbdeef
workflow-type: tm+mt
source-wordcount: '1340'
ht-degree: 33%
---
# Módulos de [!DNL Analyzer in Acrobat]

En un escenario de Adobe Workfront Fusion, puede cargar documentos en [!DNL Analyzer in Acrobat], buscar documentos procesados y recuperar la información estructurada extraída de ellos.

[!DNL Analyzer in Acrobat] procesa documentos (PDF, DOC y DOCX) y extrae de ellos información estructurada y auditable. Puede utilizar los valores extraídos para automatizar los flujos de trabajo. Por ejemplo, puede rellenar un formulario a partir de un contrato adjunto a una solicitud.

Para obtener instrucciones sobre cómo crear un escenario, consulte los artículos en [Crear escenarios: índice de artículos](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md).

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

Para usar módulos de [!DNL Analyzer in Acrobat], debe tener una cuenta técnica en Adobe Developer Console. Una cuenta técnica utiliza la autenticación de servidor a servidor OAuth, por lo que la conexión no depende del inicio de sesión de un usuario individual.

Para crear una cuenta técnica, debe tener acceso de desarrollador o ser administrador del sistema de su organización.

Para obtener instrucciones sobre cómo crear una cuenta técnica, consulte [Información general sobre la API de REST de Adobe Acrobat Analyzer](https://developer.adobe.com/acrobat-sign/docs/overview/developer_guide/analyzer) en la documentación para desarrolladores de Adobe Acrobat Sign.

Para cargar documentos, la conexión debe actuar en nombre de un usuario. Ese usuario debe estar en la misma cuenta que la cuenta técnica y debe estar incluido en la lista de permitidos para ella. Para obtener información sobre la inclusión en la lista de permitidos de un usuario, consulte &quot;Habilitar el acceso de X-On-Behalf-of&quot; en la [Información general sobre la API de REST de Adobe Acrobat Analyzer](https://developer.adobe.com/acrobat-sign/docs/overview/developer_guide/analyzer).

## Conexión de [!DNL Analyzer in Acrobat] a Workfront Fusion {#connect-analyzer-in-acrobat-to-workfront-fusion}

Para crear una conexión con [!DNL Analyzer in Acrobat], necesita el ID de cliente, el secreto de cliente y los ámbitos de la credencial de servidor a servidor de OAuth en su proyecto de Adobe Developer Console. Para obtener más información, consulte [Requisitos previos](#prerequisites).

1. En cualquier módulo de [!DNL Analyzer in Acrobat], haga clic en **[!UICONTROL Añadir]** junto al campo **[!UICONTROL Conexión]**.
1. Rellene los campos siguientes:

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Connection name]</td>
      <td>Introduzca un nombre para la conexión.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Environment]</td>
      <td>Seleccione si desea conectarse a un entorno de producción o de no producción.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Type]</td>
      <td>Seleccione si desea conectarse a una cuenta de servicio o a una personal.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Entorno de Adobe IMS] (avanzado)</td>
      <td>Select es el entorno de IMS de Adobe que emite el token de acceso para sus credenciales. El valor predeterminado es <b>[!UICONTROL Production]</b>.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Usuario en nombre]</td>
      <td>
       <p>Escriba el usuario del que actúa esta conexión en nombre, con el formato <code>email:{email}</code> o <code>userid:{userGuid}</code>.</p>
       <p>Este campo es necesario para cargar documentos. Es opcional para otras operaciones. El usuario debe estar en la misma cuenta que la cuenta técnica y debe estar incluido en la lista de permitidos. Si deja este campo vacío, el llamador se toma del token de acceso.</p>
      </td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client ID]</td>
      <td>Introduzca el ID de cliente desde su credencial de Adobe Developer Console.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client secret]</td>
      <td>Escriba el secreto de cliente de su credencial de Adobe Developer Console.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Scopes]</td>
      <td>Introduzca los ámbitos separados por comas desde la credencial de Adobe Developer Console. El valor predeterminado es <code>openid,AdobeID,additional_info.projectedProductContext</code>.</td>
     </tr>
    </tbody>
   </table>

1. Haga clic en **[!UICONTROL Continue]** para crear la conexión y volver al módulo.

## Módulos de [!DNL Analyzer in Acrobat] y sus campos

Al configurar módulos de [!DNL Analyzer in Acrobat], Workfront Fusion muestra los campos que se indican a continuación. Junto a estos, pueden aparecer campos de [!DNL Analyzer in Acrobat] adicionales, en función de factores como el nivel de acceso del que disponga en la aplicación o el servicio. El título en negrita en un módulo indica un campo obligatorio.

Si ve el botón Asignar encima de un campo o función, puede utilizarlo para establecer variables y funciones para ese campo. Para obtener más información, consulte [Asignar información de un módulo a otro](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Conmutador Asignar](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [Documentos](#documents)
* [Atributos](#attributes)
* [Otros](#other)

### Documentos

* [Buscar documentos](#find-documents)
* [Obtener valores extraídos](#get-extracted-values)
* [Cargar un documento](#upload-a-document)

#### [!UICONTROL Buscar documentos]

Este módulo busca documentos o recupera su estado de procesamiento.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de [!DNL Analyzer in Acrobat] a Workfront Fusion, consulte <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Conectar el analizador de Acrobat a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Expresión de filtro]</td>
   <td>Escriba o asigne una expresión de filtro como un objeto [!DNL Analyzer in Acrobat] <code>FilterExpression</code>. El objeto admite <code>andExpressions</code> o <code>filter</code> anidados.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Limit]</td>
   <td>Introduzca o asigne el número máximo de documentos que desea que devuelva el módulo durante cada ciclo de ejecución de escenario. El valor predeterminado es <code>10</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Id. de documento]</td>
   <td>Para cada documento que desee encontrar, haga clic en <b>Agregar elemento</b> y escriba o asigne el identificador del documento.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Collection ID]</td>
   <td>Escriba o asigne el identificador de la colección que contiene los documentos que desea buscar.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Identificador de conector]</td>
   <td>Introduzca o asigne el ID del conector del que proceden los documentos.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Id. de atributo]</td>
   <td>Para cada atributo por el que desee filtrar los documentos, haga clic en <b>Agregar elemento</b> y escriba o asigne el identificador del atributo.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Statuses]</td>
   <td>Para cada estado de procesamiento por el que desee filtrar los documentos, haga clic en <b>Agregar elemento</b> y seleccione el estado.</td> 
  </tr> 
 </tbody> 
</table>

#### [!UICONTROL Obtener valores extraídos]

Este módulo recupera los detalles del documento y los valores de atributos extraídos.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de [!DNL Analyzer in Acrobat] a Workfront Fusion, consulte <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Conectar el analizador de Acrobat a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Document ID]</td>
   <td>Introduzca o asigne el ID del documento para el que desea recuperar los detalles y los valores extraídos.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Collection ID]</td>
   <td>Introduzca o asigne el ID de la colección que contiene el documento.</td> 
  </tr> 
 </tbody> 
</table>

#### [!UICONTROL Cargar un documento]

Este módulo carga un documento a [!DNL Analyzer in Acrobat] para su procesamiento.

>[!NOTE]
>
>Para cargar documentos, se requiere el campo **[!UICONTROL Usuario en nombre]** en su conexión.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de [!DNL Analyzer in Acrobat] a Workfront Fusion, consulte <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Conectar el analizador de Acrobat a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Archivo de origen]</td>
   <td>Seleccione un archivo de origen de un módulo anterior o asigne el nombre y los datos del archivo de origen.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL ID de colección]</td>
   <td>Para cada colección a la que desee agregar el documento, haga clic en <b>Agregar elemento</b> y escriba o asigne el identificador de la colección.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: The screenshot shows the Source file options (a file from an earlier module, or Map) and the Collection IDs field, with no help text. The Source file description uses the standard wording from other connectors. Confirm the fields that appear when Map is selected, and confirm that Collection IDs are the collections that the uploaded document is added to. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

### Atributos

* [Buscar atributos relevantes](#find-relevant-attributes)

#### [!UICONTROL Buscar atributos relevantes]

Este módulo recupera los grupos de atributos disponibles para la búsqueda.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de [!DNL Analyzer in Acrobat] a Workfront Fusion, consulte <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Conectar el analizador de Acrobat a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Incluye]</td>
   <td>Para cada origen de atributo que desee incluir en la respuesta, haga clic en <b>Agregar elemento</b> y escriba o asigne el origen. Si no agrega ninguno, el valor predeterminado del módulo es <code>user</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Expand]</td>
   <td>Para cada campo adicional que desee incluir en la respuesta, haga clic en <b>Agregar elemento</b> y escriba o asigne el campo. Si no agrega ninguna, la respuesta no se expande.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Excluir]</td>
   <td>Para cada estado de atributo que desee excluir de la respuesta, haga clic en <b>Agregar elemento</b> e introduzca o asigne el estado. Si no añade ninguno, no se excluye ningún atributo.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Collection ID]</td>
   <td>Introduzca o asigne el ID (UUID) de una colección por la que filtrar los atributos.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm the values that can be added in the Includes, Expand, and Exclude fields, and add them to the descriptions above if users need them. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

### Otros

* [Realizar una llamada API personalizada](#make-a-custom-api-call)

#### [!UICONTROL Realizar una llamada API personalizada]

Este módulo realiza una llamada de API personalizada a la API [!DNL Analyzer in Acrobat] de su organización.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>Para obtener instrucciones sobre cómo conectar su cuenta de [!DNL Analyzer in Acrobat] a Workfront Fusion, consulte <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Conectar el analizador de Acrobat a Workfront Fusion</a> en este artículo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>[!UICONTROL URL]</p> </td> 
   <td> <p>Escriba una ruta relativa a la dirección URL base [!DNL Analyzer in Acrobat].</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>[!UICONTROL Method]</p> </td> 
   <td> <p>Seleccione el método de petición HTTP que necesita para configurar la llamada API. Para obtener más información, consulte <a href="/help/workfront-fusion/references/modules/http-request-methods.md" class="MCXref xref">Métodos de petición HTTP</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Headers]</td> 
   <td> <p>Añada los encabezados de la solicitud en forma de objeto JSON estándar.</p> <p>Por ejemplo: <code>{"Content-type":"application/json"}</code></p> <p> Workfront Fusion añade encabezados de autorización automáticamente.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Query String]</td> 
   <td> <p>Introduzca la cadena de consulta de la solicitud. Para cada par clave/valor, haga clic en <b>Agregar elemento</b> e introduzca la clave y el valor.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Body]</td> 
   <td> <p>Añada el contenido del cuerpo para la llamada API en forma de objeto JSON estándar.</p> <p>Nota:  <p>Cuando utilice afirmaciones condicionales como <code>if</code> en su JSON, coloque las comillas fuera de la afirmación condicional.</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td> 
  </tr> 
 </tbody> 
</table>

