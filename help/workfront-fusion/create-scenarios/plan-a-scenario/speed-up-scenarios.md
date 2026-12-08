---
title: Acelerar los escenarios
description: Descubra cómo los grupos de trabajo, la configuración de escenarios y el diseño de escenarios afectan a la rapidez con la que se ejecutan los escenarios y cómo acelerarlos, ralentizarlos o controlarlos.
author: Becky
feature: Workfront Fusion
exl-id: d0639d59-091d-42c1-8c9b-3bbc2ce9b7a1
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '2235'
ht-degree: 4%
---
# Acelerar los escenarios

Los escenarios comparten un grupo de trabajo. Cada configuración o patrón de este artículo mueve un escenario en una línea, de la más rápida a la más controlada. La velocidad viene de cuántos trabajadores puede usar un escenario a la vez y cuánto tiempo retiene cada carrera uno.

![Cinco maneras de procesar 20 mensajes, desde trabajadores paralelos hasta lotes programados](assets/speed-options-overview.gif)

## Requisitos de acceso

+++ Expanda para ver los requisitos de acceso para la funcionalidad en este artículo.

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">Paquete de Adobe Workfront</td>
   <td>
   <p>Cualquier paquete del flujo de trabajo de Adobe Workfront y cualquier paquete de integración y automatización de Adobe Workfront</p>
   <p>Workfront Ultimate</p>
   <p>Paquetes Workfront Prime y Select, con una compra adicional de Workfront Fusion.</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">Licencias de Adobe Workfront</td>
   <td>
   <p>Estándar</p>
   <p>Trabajo o superior</p>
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

+++

## Cómo comparten trabajadores los escenarios

Los escenarios se asignan a un grupo de trabajo y sus subenlaces Web colocan los mensajes en la única cola del grupo. La piscina tiene docenas de trabajadores, y cada trabajador libre toma el siguiente mensaje de inmediato. Los mensajes se ejecutan en paralelo, que es la forma más rápida de vaciar una cola.

![Tres escenarios colocan mensajes en una cola compartida mientras los trabajadores libres toman el siguiente mensaje](assets/speed-shared-queue-and-workers.gif)

Para obtener más información acerca de los grupos de trabajo, vea [Grupos de trabajo](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/worker-pools.md).

## Formas de ir más rápido

Puede acelerar un escenario de las siguientes maneras:

* **Usar trabajadores paralelos:** Este es el flujo normal, descrito en [Cómo los escenarios comparten trabajadores](#how-scenarios-share-workers). Cada trabajador libre toma el siguiente mensaje.
* **Dejar desactivado el procesamiento secuencial:** Un escenario puede utilizar tantos trabajadores como sea posible. Para obtener más información, consulte [Procesamiento secuencial](#sequential-processing).
* **Tome lotes más grandes:** Procese más mensajes por llamada o por ejecución. Para obtener más información, consulte [Lote en una programación](#batch-on-a-schedule).
* **Quitar o acortar el sueño:** En cada sueño se retiene a un trabajador sin hacer nada. Para obtener más información, consulte [Duermen](#sleeps).

Para obtener más información sobre cómo cambiar la configuración de escenarios, vea [Configurar opciones de escenarios](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md).

### Lote según una programación

Cuando una API acepta archivos en lotes de 5, un escenario programado cada minuto importa 5 archivos por ejecución. El rendimiento es el tamaño del lote por intervalo, por grande que sea la pila.

![Un escenario se ejecuta cada minuto e importa cinco archivos por ejecución](assets/speed-scheduled-batching.gif)

Para obtener más información sobre la programación, vea [Programar un escenario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md).

## Formas de ralentizar o controlar un escenario

### Procesamiento secuencial

Normalmente, los trabajadores libres toman mensajes en paralelo. Un escenario basado en ganchos web puede ejecutarse secuencialmente. Con [!UICONTROL Procesamiento secuencial] activado, el escenario se reserva como máximo a un trabajador, por lo que funciona en un mensaje a la vez, en orden, incluso cuando hay muchos trabajadores libres. Con 1.000 mensajes en cola, el último espera a los 999 por delante.

![Una cuadrícula de 1.000 puntos se rellena uno a uno para mostrar el procesamiento secuencial](assets/speed-sequential-processing.gif)

Para obtener información sobre la configuración, consulte [Procesamiento secuencial](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#sequential-processing) en el artículo Configurar opciones de escenario.

### Lotes secuenciales

Un escenario de gancho web paralelo puede ser demasiado rápido para el sistema de destino y uno secuencial demasiado lento. Mantenga [!UICONTROL Procesamiento secuencial] activado, pero permita que cada ejecución tome un lote de la cola estableciendo [!UICONTROL Número máximo de ciclos]. El escenario sigue reservando un trabajador y realiza una llamada a la vez, y el tamaño del lote establece la velocidad. El sistema de destino nunca ve más de una llamada a la vez.

En el ejemplo siguiente, 20 mensajes tardan 10 segundos cuando se procesan en paralelo con 4 llamadas a la vez, 16 segundos con agrupamiento secuencial de 5 y 40 segundos cuando se procesan secuencialmente.

![20 mensajes procesados en paralelo, uno a la vez y en lotes secuenciales de cinco](assets/speed-sequential-batching.gif)

Para obtener información sobre la configuración, consulte [Número máximo de ciclos](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#maximum-number-of-cycles) en el artículo Configurar opciones de escenarios.

### Ejecuciones programadas

Las ejecuciones programadas nunca se superponen. Si una ejecución todavía está en curso cuando llega la siguiente marca, esa marca se omite. No se inicia una nueva ejecución hasta que se completa la actual y la siguiente comienza con la siguiente marca de verificación. Un largo plazo cuesta intervalos enteros.

![Se retiene una marca de verificación de programación mientras se sigue ejecutando una ejecución prolongada](assets/speed-scheduled-runs.gif)

Para obtener más información sobre la programación, vea [Programar un escenario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md).

### Cola justa en un almacén de datos

Cuando el sistema de destino, como un DAM, acepta una escritura a la vez, el orden de las escrituras es la única manera de controlar la velocidad. Primero en entrar, primero en salir hace que un pequeño proyecto espere detrás de todos los activos de un gran proyecto que llegó primero. Con un orden justo, los dos proyectos se turnan.

En el ejemplo siguiente, el proyecto A tiene 1000 recursos y el proyecto B tiene 10, con 10 segundos por escritura. Con el primero en entrar, el primero en salir, el proyecto B espera unas 2,8 horas. Con un orden justo, el proyecto B espera 3 minutos y 20 segundos, y el proyecto A se retrasa 100 segundos.

![Dos barras muestran el orden de las escrituras de DAM, la primera en entrar en primer lugar en comparación con el orden correcto](assets/speed-fair-order.gif)

Para crear un orden justo, coloque el trabajo en un almacén de datos y deje que un escenario secuencial escriba el elemento con la clasificación más baja cada vez.

![Un escenario de admisión rellena un almacén de datos ordenado y un distribuidor escribe la clasificación más baja en el DAM](assets/speed-fair-queue-pattern.gif)

El patrón utiliza dos escenarios:

* **Escenario de admisión:** Un escenario rápido y secuencial que comienza con un webhook. Escribe un registro por recurso en el almacén de datos. No realiza llamadas DAM ni suspende la actividad.
* **Escenario de Dispatcher:** Un escenario programado secuencial y el único escenario que escribe en DAM. En cada ciclo, busca los registros pendientes ordenados por rango y luego por llegada, con un límite de 1. Marca el registro en curso, lo escribe y lo hace.

La ronda es la clasificación del registro que tomó el despachante en último lugar. Un nuevo proyecto comienza desde la ronda actual, por lo que se une a la rotación en lugar de saltar toda la línea o ir detrás de ella. Utilice la fórmula siguiente para calcular la clasificación de cada registro:

`rank = max(round, project's last rank) + 1`

Para obtener más información sobre cómo crear un almacén de datos, vea [Crear y administrar almacenes de datos](/help/workfront-fusion/create-scenarios/map-data/data-stores.md). Para obtener más información sobre cómo agregar, buscar y actualizar registros en un almacén de datos, vea [Módulos de almacén de datos](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/data-store-modules.md). Para obtener más información sobre cómo programar el escenario de Dispatcher, consulte [Programar un escenario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md).

### Duermen

Use el sueño sólo como último recurso. Un sueño se paga en cada mensaje y sostiene a un trabajador sin hacer nada.

En un escenario secuencial, solo hay un trabajador, por lo que cada suspensión retrasa toda la cola. En el ejemplo siguiente, cada mensaje tarda 2 segundos en trabajar y una suspensión agrega 3 segundos. Con 1 trabajador, 1.000 mensajes tardan 33 minutos sin dormir y 83 minutos con él.

![Un escenario secuencial con y sin módulo de suspensión](assets/speed-sleeps-sequential.gif)

Sin un procesamiento secuencial, los otros trabajadores siguen adelante. Con los mismos 4 trabajadores, la cola se borra 2,5 veces más lentamente, tardando 20 minutos 50 segundos en lugar de 8 minutos 20 segundos. Cada trabajador durmiente tampoco está disponible para todos los otros escenarios de la piscina.

![Un escenario que usa varios trabajadores con y sin un módulo de suspensión](assets/speed-sleeps-not-sequential.gif)

Para obtener información sobre el módulo Suspender, consulte [Suspender](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md#sleep) en el artículo Módulos de herramientas.

## Formas de dividir el trabajo o llamar a otros escenarios

### Llamar a un escenario secundario con HTTP

Un escenario principal puede llamar a un escenario secundario con un módulo [!UICONTROL HTTP]. El escenario secundario comienza con un webhook personalizado. El que el padre espere depende de si el hijo termina con un módulo [!UICONTROL Webhook response]:

* **El elemento secundario no tiene módulo de respuesta de webhook:** El webhook responde `200 Accepted` a la vez. El escenario principal continúa sin resultado mientras el escenario secundario se ejecuta solo.
* **El elemento secundario termina con un módulo de respuesta Webhook:** El módulo [!UICONTROL HTTP] del elemento primario espera y obtiene el resultado del elemento secundario. El padre espera hasta 5 minutos. Después de eso, normalmente debido a que ningún trabajador estaba libre, obtiene `200 Accepted` y ningún resultado.

La espera es la espera en cola del niño más el tiempo de ejecución del niño, hasta 5 minutos.

![Un escenario principal llama a un escenario secundario con y sin un módulo de respuesta de webhook](assets/speed-http-to-child-webhook.gif)

Para obtener más información sobre cómo crear un webhook personalizado y agregar un módulo de respuesta de webhook, consulte [Webhooks](/help/workfront-fusion/references/apps-and-modules/universal-connectors/webhooks-updated.md). Para obtener más información sobre cómo configurar el módulo HTTP, consulte [módulos HTTP](/help/workfront-fusion/references/apps-and-modules/universal-connectors/http-modules.md). Para obtener más información sobre el tiempo de espera de respuesta de 5 minutos para el gancho web, consulte [Protecciones de rendimiento de Fusion](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#webhooks).

### Cadena: espera o fuego y olvídate

El conector [!UICONTROL Chain] llama a un escenario secundario. De forma predeterminada, el escenario principal espera y obtiene el resultado del elemento secundario, y la espera no se cuenta para el tiempo de espera de 40 minutos del elemento principal. Con [!UICONTROL Activar y desactivar], el padre continúa a la vez, pero nunca aprende si el hijo se ha ejecutado, ha tenido éxito o ha fallado. [!UICONTROL Activar y olvidar] está desactivado de forma predeterminada.

El escenario secundario debe alcanzar el módulo [!UICONTROL Devolver respuesta al principal] en cada ruta. De lo contrario, el padre espera para siempre.

En el ejemplo siguiente, la ejecución principal tarda 30 segundos cuando espera al elemento secundario y devuelve el resultado, y 10 segundos con [!UICONTROL Activar y desactivar] y sin resultado.

![Un escenario principal que espera un escenario secundario en comparación con activarse y olvidarse](assets/speed-chain-connector.gif)

Para obtener más información sobre cómo funcionan los escenarios encadenados, vea [Encadenar varios escenarios](/help/workfront-fusion/create-scenarios/plan-a-scenario/chain-scenarios.md). Para obtener más información sobre cómo configurar los módulos de la cadena, consulte [Módulos de cadena](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md). Para obtener más información sobre los tiempos de espera de escenario, consulte [Protecciones de rendimiento de Fusion](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#scenarios).

### Iterador y agregador

Un iterador convierte una matriz en paquetes independientes. Los módulos posteriores se ejecutan una vez por paquete, uno tras otro, en la misma ejecución en el mismo trabajador. Un agregador reúne los paquetes en uno, por lo que 8 llamadas se convierten en 1 llamada masiva o 1 archivo.

En el ejemplo siguiente, 8 elementos tardan 16 segundos con una llamada por elemento y 5 segundos con una llamada masiva.

![Ocho elementos administrados con una llamada por elemento y con un agregador y una llamada masiva](assets/speed-iterator-and-aggregator.gif)

Para obtener más información, consulte [Módulo iterador](/help/workfront-fusion/references/modules/iterator-module.md) y [Módulo agregador](/help/workfront-fusion/references/modules/aggregator-module.md).

### Salida hacia escenarios secundarios

Un iterador por sí solo administra los elementos de uno en uno. En su lugar, envíe cada elemento a un escenario secundario, con [!UICONTROL Cadena] establecida en [!UICONTROL Activar y desactivar] o con una llamada HTTP a un webhook. Los trabajadores libres luego dirigen a los niños en paralelo. Esperar a cada hijo hace que el proceso sea secuencial de nuevo.

En el ejemplo siguiente, 20 elementos tardan 10 segundos cada uno. Un iterador en una ejecución tarda 3 minutos y 20 segundos. Fuego y olvido con 4 trabajadores libres toma 51 segundos. Esperar a cada niño toma 3 minutos y 25 segundos.

![20 elementos administrados por un iterador en una ejecución, distribuidos a escenarios secundarios y esperando a cada secundario](assets/speed-fan-out.gif)

Para obtener más información sobre cómo configurar los módulos Chain y HTTP, consulte [Módulos Chain](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md) y [módulos HTTP](/help/workfront-fusion/references/apps-and-modules/universal-connectors/http-modules.md).

### Prioridad de webhook

Todos los escenarios de un grupo comparten una cola. Cuando muchas automaciones compiten por los trabajadores, un mensaje importante puede esperar detrás de otros. Dé a su webhook mayor prioridad, y los trabajadores libres toman primero sus mensajes. Una ejecución en curso no se interrumpe. Usted establece la prioridad en la columna [!UICONTROL Prioridad] de la página [!UICONTROL Webhooks]. Los administradores de equipos, administradores de organizaciones y propietarios de organizaciones pueden cambiarlo.

En el siguiente ejemplo, un trabajador está libre y 6 mensajes del gancho web A se ponen en cola cuando llega un mensaje importante del gancho web B. Cada mensaje tarda 4 segundos. Con la misma prioridad, B espera 23 segundos. Con prioridad alta, B espera 3 segundos.

![Un trabajador toma mensajes de dos webhooks con la misma prioridad y con el webhook B en prioridad alta](assets/speed-webhook-priority.gif)

Para obtener más información sobre cómo establecer la prioridad de un webhook, consulte [Establecer la prioridad de un webhook](/help/workfront-fusion/manage-scenarios/edit-webhooks.md#set-a-webhooks-priority) en el artículo Editar webhooks.

## Resumen de lo que establece la velocidad

| Enfoque | Qué hace | Velocidad |
| --- | --- | --- |
| Trabajadores paralelos | Los escenarios comparten un grupo de trabajo y una cola, y cada trabajador libre recibe el siguiente mensaje. Una suspensión mantiene ocupado a un trabajador, por lo que cuenta como tiempo por mensaje. | Mensajes por segundo ≈ trabajadores libres ÷ tiempo por mensaje |
| Procesamiento secuencial | Reserva como máximo un trabajador, por lo que los mensajes se ejecutan de uno en uno, en orden. | Mensajes por segundo = 1 ÷ (trabajo + sueño) |
| Lotes secuenciales | Mantiene un trabajador y una llamada a la vez, pero toma un lote por ejecución. | Mensajes por segundo = tamaño del lote ÷ tiempo por ejecución |
| Programación por lotes | La pila puede ser de cualquier tamaño. La velocidad se establece según la cantidad de elementos que necesita una ejecución y la frecuencia con la que comienza. | Elementos por minuto = tamaño del lote ÷ intervalo |
| Ejecuciones programadas | Las ejecuciones nunca se superponen. Se omite una marca de verificación que llega durante una ejecución. | Sólo una ejecución a la vez |
| Destino de un solo subproceso | El orden es la única palanca. Un almacén de datos y un despachante secuencial ocupan el primer lugar en la clasificación más baja. | clasificación = max(round, última clasificación del proyecto) + 1 |
| HTTP a un webhook secundario | El padre espera la respuesta del niño, hasta 5 minutos, solo si el niño tiene un módulo de respuesta Webhook. | Espera principal = espera de cola secundaria + tiempo de ejecución secundaria, hasta 5 minutos |
| Encadenar | Esperar devuelve el resultado del niño. Fuego y olvido libera al padre de una vez, pero oculta el resultado del niño. | Ejecución principal = trabajo propio + ejecución secundaria (espera) o trabajo propio (activar y olvidar) |
| Iterador y agregador | Un iterador ejecuta los siguientes módulos una vez por elemento. Un agregador convierte muchos paquetes en una llamada o archivo. | Llamadas = elementos (iterador) o 1 (con agregador) |
| Visita en orden previsto | Entrega cada elemento a un escenario secundario sin esperar. | Tiempo ≈ elementos × tiempo por elemento ÷ trabajadores libres |
| Prioridad de webhook | Los webhooks de mayor prioridad se gestionan primero. | Prioridad más alta, tomada primero |
| Duermen | Pagado en cada mensaje, y el trabajador no hace nada. | Tiempo por mensaje = trabajo + suspensión |
