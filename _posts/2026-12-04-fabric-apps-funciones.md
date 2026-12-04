---
layout: post
title: "Fabric Apps - Funciones"
date: 2026-12-04
author: "Nelson López Centeno"
image: /assets/images/posts/2026-12-04-fabric-apps-funciones/dataXbi-fabric-app-hola-funciones-fabric-gestion.png
categories: 
  - "sin-categoria"
tags: 
  - "fabric-apps"
  - "fabric"
---
Esta es la séptima entrega de la serie sobre *Fabric Apps* y en ella te explico el uso de las funciones que se ejecutan en el servidor, en Fabric, a través de cuatro ejemplos: una función muy sencilla que te saluda, acceso a una API externa guardando la API key de manera segura, validar que hay presupuesto suficiente antes de aprobar una compra, y cómo la nueva manera de conectarse a los modelos semánticos utiliza una función.

<!--more-->

Acceso rápido a los cuatro ejemplos:

- [Hola Funciones](#hola-funciones)
- [Hola secretos](#hola-secretos)
- [Validar presupuesto](#validar-presupuesto)
- [Conexión a un modelo semántico](#conexión-a-un-modelo-semántico)

> Si aún no te has leído [las entradas anteriores de la serie](https://www.dataxbi.com/blog/tag/fabric-apps/?orden=asc), te animo a que lo hagas antes de continuar.

Cuando inicié esta serie comenté que con las *Fabric Apps* tenemos libertad total en el *frontend*, mientras que en el *backend*, en Fabric, sólo podemos hacer lo que nos permita *Rayfin* a través de su configuración. Pero con la incorporación de las funciones se abre bastante el espectro de lo que podemos en el *backend*.

## ¿Qué son las funciones en las *Fabric Apps*?

Las funciones son fragmentos de código que se ejecutan en Fabric, pero que se definen dentro del proyecto de la *Fabric App* utilizando el lenguaje TypeScript, y que se publican en Fabric con *Rayfin*.

Junto a las funciones, podemos guardar en Fabric secretos, que son una manera segura de almacenar cadenas de conexión, claves de API, etc., sin exponerlas en el *frontend* de la aplicación.

Esta es la documentación oficial: [https://learn.microsoft.com/es-es/fabric/apps/functions](https://learn.microsoft.com/es-es/fabric/apps/functions?wt.mc_id=MVP_367391)

Internamente las funciones utilizan las User Data Functions (UDF) de Fabric](https://learn.microsoft.com/es-es/fabric/data-engineering/user-data-functions/user-data-functions-overview?wt.mc_id=MVP_367391), no las UDF de DAX 😉, pero se desarrollan en TypeScript en lugar de Python y se gestionan dentro de la misma *Fabric App*. 

A partir del código TypeScript que se define en el proyecto, no solo se crean las UDFs en Fabric, sino que también se genera el código en el *frontend* para invocar a las UDFs, pasar parámetros y obtener los resultados que devuelven.

A continuación vamos a crear nuestra primera *Fabric App* que utiliza una función.

## Hola Funciones

Para poder usar las funciones hay un nuevo requisito, además de los que comenté en la [primera entrada de esta serie](https://www.dataxbi.com/blog/2026/06/11/fabric-apps-hola-mundo/). Hay que instalar las herramientas de desarrollo de Azure Functions (porque las UDFs de Fabric están implementadas con Azure Functions).

Podemos hacerlo en la línea de comandos: 

```
npm install --global azure-functions-core-tools@4
```

En la misma línea de comandos, vamos a crear una nueva *Fabric App* con el nombre **Hola Funciones** utilizando el comando que ya conocemos de las entradas anteriores: 

```
npm create @microsoft/rayfin@latest "Hola Funciones"
```

Muestro un pantallazo de las opciones que se presentan al ejecutar el comando, porque hay un ligera cambio con relación a la que que aparece en el inicio de esta serie.

![Creando una Fabric App desde la línea de comandos](/assets/images/posts/2026-12-04-fabric-apps-funciones/dataxbi-fabric-apps-funciones-rayfin-create.png)

La primera opción corresponde a la plantilla por defecto, que se llama **Universal App** y contiene casi todo lo necesario para construir cualquier tipo de *Fabric App*. 

Así que vamos a escoger esa primera opción y a esperar a que se descarguen todos los elementos. 

Al terminar, cambiamos a la carpeta de la aplicación: 

```
cd hola-funciones
```

Te invito a revisar lo que ha creado la plantilla, sobre todo las carpetas `.agents`, `packages` y `rayfin`. 

Encontrarás dos *skills* relacionadas con el tema de este post: 
- En la carpeta `.agents/skills/functions-capability` 
- En la carpeta `.agents/skills/rayfin-funtions`

Mediante estas *skills* un agente de IA debe ser capaz de identificar cuándo es necesario crear una función, de instalar los componentes necesarios y de crear la definición de la función.

Por lo que para continuar con la implementación de la Fabric App, voy a invocar a [GitHub Copilot CLI](https://github.com/github/copilot-cli), que es la herramienta de IA que he utilizado durante toda la serie. 

> **Disclaimer**: Microsoft me proporciona una licencia de GitHub Copilot Max como parte de los beneficios del programa Microsoft MVP.

Lo primero que le pido a la IA es que cree un repositorio GIT y que haga un primer *commit*.

Luego sigo el mismo proceso de toda la serie: **plan** - **especificación** - **implementación** - **testing** - **despliegue**, en varias iteraciones. Y voy haciendo *commits* en GIT.

En este caso he comenzado a elaborara el plan con este *prompt*:

```
Crea una Fabric App muy sencilla que pida el nombre y el apellido y te salude, pero que utilice una función para crear el texto del saludo. Que no use base de datos. Es para una demo. Y quita el resto de los componentes que no sean necesarios.
```

Después de un par de iteraciones con el agente de IA, llegamos a este plan:

- Crear el formulario y generar el saludo mediante una función de Fabric, sin base de datos.
- Retirar la pantalla de bienvenida innecesaria y conservar la autenticación protegida.
- Validar y publicar en Fabric_App; confirmar el destino y revisar la previsualización antes de modificar recursos.
- Comprobar la aplicación publicada y su función en el navegador.


En el vídeo siguiente se puede ver como funciona esta sencilla aplicación.

<video width="100%" autoplay loop muted playsinline>
  <source src="/assets\images\posts\2026-12-04-fabric-apps-funciones\dataXbi-fabric-app-hola-funciones.mp4" type="video/mp4">
</video>

### Código de la función

Si revisamos de nuevo el código de la *Fabric App*, encontraremos que en el fichero de configuración `rayfin.yml` se añadió un bloque para activar las funciones:

![Configuración de las funciones en rayfin.yaml](/assets/images/posts/2026-12-04-fabric-apps-funciones/dataXbi-fabric-app-hola-funciones-config.png)


El código de la UDF, que se ejecuta en Fabric, lo podemos encontrar en la carpeta `packages/functions/src`:

![El código de la función UDF](/assets/images/posts/2026-12-04-fabric-apps-funciones/dataXbi-fabric-app-hola-funciones-function_app.png)

Mientras que el código del *frontend* que invoca a la UDF, lo podemos encontrar en la carpeta `packages/frontend/src/services`:

![El código del frontend que invoca a la función.](/assets/images/posts/2026-12-04-fabric-apps-funciones/dataXbi-fabric-app-hola-funciones-frontend.png)


### La función en Fabric

Si en el portal de Fabric vamos al área de trabajo donde publicamos la *Fabric App*, veremos que aparece vinculada con un elemento del UDF (Funciones de datos de usuario):

![Cómo se ve la Fabric App en el área de trabajo](/assets/images/posts/2026-12-04-fabric-apps-funciones/dataXbi-fabric-app-hola-funciones-area-trabajo.png)


Si abrimos la *Fabric App* y entramos en Administración, encontraremos una sección para las funciones:

![En la administración de la Fabric App se pueden ver las UDFs](/assets/images/posts/2026-12-04-fabric-apps-funciones/dataXbi-fabric-app-hola-funciones-fabric-gestion.png)

El elemento UDF asociado a la *Fabric App* se puede abrir en el portal de Fabric, pero no se puede ver el código, ni probar las funciones, porque todo hay que hacerlo mediante Rayfin.

![El elemento UDF asociado a la Fabric App se pueden abrir en el portal de Fabric, pero no se puede hacer nada, porque todo hay que hacerlo mediante Rayfin.](/assets/images/posts/2026-12-04-fabric-apps-funciones/dataXbi-fabric-app-hola-funciones-fabric-udf.png)


## Hola secretos

La segunda *Fabric App* de ese post utiliza un secreto para guardar una API Key y poder acceder desde una función a la API de [Last.fm](https://www.last.fm/api), para mostrar las 10 canciones más populares en dicho servicio. 

<video width="100%" autoplay loop muted playsinline>
  <source src="/assets\images\posts\2026-12-04-fabric-apps-funciones\dataXbi-fabric-app-hola-secretos.mp4" type="video/mp4">
</video>

> Para implementar esta aplicación también he utilizado la IA con el mismo flujo descrito antes, pero voy a pasar directamente a mostrar fragmentos del código y el portal de Fabric.

Los secretos quedan definidos en el fichero de configuración rayfin.yml, como puedes ver en la imagen siguiente:

![Fragmento de rayfin.yml donde se ve la configuración de un secreto](/assets/images/posts/2026-12-04-fabric-apps-funciones/dataxbi-fabric-apps-funciones-config-secretos.png)

En esta otra imagen se ve el código de la UDF que utiliza dicho secreto para llamar a la API de Last.fm. Los detalles de la implementación llamada a la API están encapsulados en una librería definida en el fichero `lastfm.ts`.

![Fragmento de rayfin.yml donde se ve la configuración de un secreto](/assets/images/posts/2026-12-04-fabric-apps-funciones/dataxbi-fabric-apps-funciones-secreto-funcion.png)


Una vez que la *Fabric App* se despliega en su área de trabajo, debemos registrar los secretos en Fabric.

Una manera de hacerlo es con Rayfin:

```
npx rayfin secret set LASTFM_API_KEY
```

El comando se queda esperando a que entremos el valor del secreto, en este caso la API Key, como si fuera una contraseña.

Otra manera de registrar los secretos es en propio portal de Fabric, entrando a la Administración de la Fabric App, en la sección de Funciones hay una pestaña para gestionar los secretos, como se puede ver en la siguiente imagen.

![Lo secretos también se pueden gestionar en el portal de Fabric](/assets/images/posts/2026-12-04-fabric-apps-funciones/dataXbi-fabric-app-funciones-fabric-secretos.png)

## Validar presupuesto

El tercer ejemplo que traigo utiliza una base de datos con una tabla de presupuestos y otra tabla de solicitudes de compra. Mediante la *Fabric App* se pueden solicitar compras, siempre y cuando no supere el límite de gasto aprobado en el presupuesto.

<video width="100%" autoplay loop muted playsinline>
  <source src="/assets\images\posts\2026-12-04-fabric-apps-funciones\dataXbi-fabric-app-funciones-validar.mp4" type="video/mp4">
</video>

Para evitar conflictos entre usuarios que intenten hacer solicitudes de compra al mismo tiempo, hay que hacer una transacción en la base de datos que incluya la consulta de lectura del presupuesto y la consulta de escritura de la solicitud. 

Desafortunadamente, *Rayfin* todavía no permite implementar transacciones utilizando GraphQL, pero hemos encontrado la manera de hacerlo utilizando las funciones.

### Base de datos externa a la *Fabric App*

He creado una base de datos SQL de Fabric en la misma área de trabajo de la *Fabric App*, pero que no está vinculada a ella y no está gestionada por *Rayfin*.

![Un fragmento del área de trabajo donde se ven la Fabric App y la base de datos SQL.](/assets/images/posts/2026-12-04-fabric-apps-funciones/dataxbi-fabric-apps-funciones-bd-externa.png)

La base de datos tiene dos tablas:
- Presupuestos 
- SolicitudesCompra

También tiene dos vistas T-SQL:
- vw_PresupuestosResumen
- vw_SolicitudesCompraDetalle

Y tiene un procedimiento almacenado donde se implementa la inserción de la solicitud con validación y utilizando una transacción de T-SQL:
- AprobarSolicitudCompra

![La base de datos con sus tablas, vista y el procedimiento almacenado.](/assets/images/posts/2026-12-04-fabric-apps-funciones/dataxbi-fabric-apps-funciones-bd-externa-estructura.png)


### Función que se conecta a la base de datos externa

En la Fabric App se han creado 2 funciones:
- getBudgetDemoData: Ejecuta las dos vistas T-SQL para devolver los datos actuales de los presupuestos y las solicitudes de compras.
- approvePurchaseRequest: Ejecuta el procedimiento almacenado para inserta una solicitud de compra, con validación.

La imagen siguiente muestra ambas funciones en el portal de Fabric:

![Las dos UDFs se pueden ver el el portal de Fabric.](/assets/images/posts/2026-12-04-fabric-apps-funciones/dataxbi-fabric-apps-funciones-validacion-funciones-fabric.png)

Y a continuación incluyo el código completo de las funciones, que están el el fichero `packages/functions/src/function_app.ts`.

- El esquema de los datos está definido dentro de es este código, en lugar de estar en la configuración de datos de Rayfin. Recuerda que no he usado la forma nativa de gestionar los datos porque en este momento no soporta transacciones.
- La conexión a la base de datos externa también se hace aquí. Tampoco he usado las conexiones nativas de Rayfin. 
- El nombre del servidor de SQL y de la base de datos están definidos en el fichero `sql-config.js`, que se importa en este código.


<div class="scroll-code" markdown="0">
{% highlight typescript linenos %}
import {
  AudienceType,
  UserDataFunctions,
  type RayfinContext,
} from '@microsoft/fabric-user-data-functions';
import sql from 'mssql';
import { sqlConfig } from './sql-config.js';

const udf = new UserDataFunctions();

type AppSchema = Record<string, never>;

type BudgetRow = {
  projectId: number;
  period: string;
  projectName: string;
  budgetAmount: number;
  approvedAmount: number;
  availableAmount: number;
};

type PurchaseRequestRow = {
  requestId: number;
  code: string;
  projectId: number;
  period: string;
  projectName: string;
  description: string;
  amount: number;
  status: string;
};

type BudgetDemoData = {
  budgets: BudgetRow[];
  requests: PurchaseRequestRow[];
};

type ApprovalResult = {
  success: boolean;
  code: string;
  message: string;
  solicitudId: number;
  projectId: number | null;
  period: string | null;
  projectName: string | null;
  requestAmount: number | null;
  budgetAmount: number | null;
  approvedAmount: number | null;
  projectedAmount: number | null;
  remainingAfterApproval: number | null;
};

type SqlApprovalRow = ApprovalResult;

async function withSqlConnection<T>(
  accessToken: string,
  operation: (pool: sql.ConnectionPool) => Promise<T>
): Promise<T> {
  const pool = new sql.ConnectionPool({
    server: sqlConfig.server,
    port: 1433,
    database: sqlConfig.database,
    options: { encrypt: true, trustServerCertificate: false },
    authentication: {
      type: 'azure-active-directory-access-token',
      options: { token: accessToken },
    },
  });

  try {
    await pool.connect();
    return await operation(pool);
  } catch (error) {
    console.error(
      'Budget SQL operation failed',
      error instanceof Error ? error.name : 'UnknownError'
    );
    throw new Error('No se pudo completar la operación en la base de datos.');
  } finally {
    if (pool.connected) {
      try {
        await pool.close();
      } catch (error) {
        console.error(
          'Budget SQL connection cleanup failed',
          error instanceof Error ? error.name : 'UnknownError'
        );
        throw new Error('No se pudo cerrar la conexión con la base de datos.');
      }
    }
  }
}

udf.func(
  'getBudgetDemoData',
  async (ctx: RayfinContext<AppSchema, AudienceType.Sql>): Promise<BudgetDemoData> =>
    withSqlConnection(ctx.Tokens.Sql, async (pool) => {
      const budgets = await pool
        .request()
        .query<BudgetRow>(`
          SELECT
            projectId, period, projectName, budgetAmount,
            approvedAmount, availableAmount
          FROM dbo.vw_PresupuestosResumen
          ORDER BY period, projectId;
        `);

      const requests = await pool.request().query<PurchaseRequestRow>(`
        SELECT
          requestId, code, projectId, period, projectName,
          description, amount, status
        FROM dbo.vw_SolicitudesCompraDetalle
        ORDER BY period, projectId, requestId;
      `);

      return {
        budgets: budgets.recordset,
        requests: requests.recordset,
      };
    }),
  []
);

udf.func(
  'approvePurchaseRequest',
  async (
    requestId: number,
    ctx: RayfinContext<AppSchema, AudienceType.Sql>
  ): Promise<ApprovalResult> => {
    if (!Number.isSafeInteger(requestId) || requestId < 1) {
      return {
        success: false,
        code: 'invalid-request',
        message: 'Selecciona una solicitud válida.',
        solicitudId: requestId,
        projectId: null,
        period: null,
        projectName: null,
        requestAmount: null,
        budgetAmount: null,
        approvedAmount: null,
        projectedAmount: null,
        remainingAfterApproval: null,
      };
    }

    return withSqlConnection(ctx.Tokens.Sql, async (pool) => {
      const result = await pool
        .request()
        .input('SolicitudId', sql.Int, requestId)
        .execute<SqlApprovalRow>('dbo.AprobarSolicitudCompra');
      const decision = result.recordset[0];

      if (!decision) {
        throw new Error('The approval procedure returned no result.');
      }

      return decision;
    });
  },
  []
);
{% endhighlight %}
</div>

## Conexión a un modelo semántico

El ejemplo final es una *Fabric App* que se conecta a un un modelo semántico. Esto ya lo he hecho antes, pero hay cambios con las versiones recientes de *Rayfin*.

Ahora *Rayfin* registra un conector al modelo semántico, que utiliza internamente una función (UDF) que se despliega en Fabric, pero no tenemos acceso a su código. 

A través de esta función se realiza la autenticación y se ejecutan las consultas DAX. 

Y por tanto, una *Fabric App* que se conecte a modelos semánticos ya no necesita del portal de Fabric para la autenticación, por lo que se puede abrir de manera independiente. 

> Cuando hice el post [Hola DAX](https://www.dataxbi.com/blog/2026/06/20/fabric-apps-hola-dax/), no se podía abrir este tipo de *Fabric Apps* fuera del portal de Fabric.


<video width="100%" autoplay loop muted playsinline>
  <source src="/assets\images\posts\2026-12-04-fabric-apps-funciones\dataXbi-fabric-app-funciones-dax.mp4" type="video/mp4">
</video>


Aunque los agentes de IA se van a ocupar de crear el conector, creo que es bueno saber que hay un comando de *Rayfin* para hacerlo:

```
npx rayfin connector add --type fabric-semanticmodel --workspace-id <workspace-id> --item-id <semantic-model-id>
```

Hay otros conectores, pero el tema merece un post aparte.

Aquí muestro dos fragmentos del fichero `rayfin.yml` con la configuración del conector y donde también se aprecia que las funciones están desactivadas.

![Fragmentos de rayfin.yml donde se ve la configuración del conector al modelo semántico.](/assets/images/posts/2026-12-04-fabric-apps-funciones/dataxbi-fabric-apps-funciones-conector-config.png)

Sin embargo, si vamos al área de trabajo de Fabric donde se ha desplegado la aplicación, aparece un elemento UDF vinculada con ella.

![En el área de trabjo se ve la Fabric App y la UDF vinculada a ella.](/assets/images/posts/2026-12-04-fabric-apps-funciones/dataxbi-fabric-apps-funciones-dax-area-trabajo.png)

Pero si entramos a la Administración de la Fabric App y vamos a la sección de Funciones, no veremos ninguna función.

![En la sección de Funciones de la Administración de la Fabric App no hay ninguna función.](/assets/images/posts/2026-12-04-fabric-apps-funciones/dataxbi-fabric-apps-funciones-dax-admin.png)



## Continuará...

Gracias por llegar hasta aquí. 😊 La serie continuará.

