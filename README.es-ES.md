

# Pool de Procesos OTP

### Cambios recientes

#### 11/23/2011
* Arquitectura simplificada y ahora se permite pasar el archivo de configuración a pooly_sup para que otras aplicaciones OTP supervisen pooly. Para hacerlo, supervise pooly_sup y pásale el nombre del archivo de configuración de pooly.
* Se modificó la aplicación para que busque una variable de entorno que le indique dónde se encuentra el archivo pooly.conf. Esto debería mejorar la portabilidad cuando se incluye en otras aplicaciones.

#### 8/14/2011
* Añadido soporte para múltiples pools
* Añadido soporte para parámetros de configuración por defecto, pero permitiendo a un pool sobrescribir un parámetro
* Añadido soporte para pools genéricos compatibles con OTP

## Inicio rápido

1.  Cree un archivo de configuración pooly.conf en el directorio priv
2.  Configure uno o más pools en el archivo de configuración
3.  Cree un archivo de configuración para su aplicación que incluya:

```
    [{pooly, [{config_file, LocationOfFile}]}].

    e.g. [{pooly, [{config_file, "priv/pooly.conf"}]}].
    This will allow pooly to use your application's priv directory as opposed to its own.
```

4.  Inicie Erlang utilizando la directiva -config y pasando el nombre de su archivo de configuración. Por ejemplo, si su archivo de configuración se llama myApp.config, escribiría: erl -config myApp

```
> application:start(pooly).
> {ok, Pid} = pooly:check_out(poolName).
> pooly:check_in(poolName, Pid).
```

## Configuración

### Parámetros de ajuste global del pool
Todos los parámetros son opcionales. Si falta un parámetro, se utilizará el valor predeterminado.

+ **acquire_increment** - *Predeterminado: 3* - Determina la cantidad de miembros a adquirir a la vez cuando el pool requiere más procesos para llenarse
+ **initial_pool_size** - *Predeterminado: 5* - Determina la cantidad de miembros a adquirir al inicio
+ **max_pool_size** - *Predeterminado: infinity* - Determina el número máximo de miembros que contendrá el pool. Cualquier solicitud por encima de este límite generará un error.
+ **min_pool_size** - *Predeterminado: 3* - Determina el número mínimo de miembros que contendrá el pool. El pool siempre tendrá esta cantidad de miembros en cualquier momento.
+ **idle_timeout** - *Predeterminado: 7200000 (2 horas, especificado en milisegundos o átomo infinity)* - Determina el tiempo máximo que un miembro permanecerá inactivo. Si un miembro supera este tiempo, no necesariamente significa que será eliminado. El pool decidirá automáticamente si desea eliminar el proceso inactivo dependiendo del tamaño máximo y mínimo del pool.
+ **max_age** - *Predeterminado: infinity (especificado en milisegundos o átomo infinity)* - Determina el tiempo máximo que un miembro existirá. A veces desea que el pool caduque los procesos obsoletos, por lo que ajustará este parámetro de configuración según la frecuencia con la que desee eliminar los procesos que su aplicación considere obsoletos. Si el proceso está en uso y es obsoleto, será eliminado al devolverlo.

### Configuración del Worker del Pool
Cualquiera de los parámetros de ajuste global anteriores puede ser sobrescrito para un pool específico. El pool solo llamará a start_link en el módulo especificado.

* module - El nombre del módulo worker
* args - Cualquier argumento que se le debe pasar al módulo worker

Consulte pooly.conf.sample para ver un archivo de configuración de ejemplo.

## API
Hasta que documente el código, consulte aquí sobre cómo usar Pooly.

#### Solicitar un proceso del pool:
```
pooly:check_out(PoolName)
-> {ok, Pid}
-> {error, pool_exhausted} - The pool has reached maximum capacity as determined by the max_pool_size
```

#### Devolver un proceso al pool:
```
pooly:check_in(PoolName, Pid) -> ok
```

#### Obtener la cantidad de procesos disponibles:
```
pooly:idle_count(PoolName) -> {ok, integer()}
```

#### Obtener la cantidad de procesos ocupados:
```
pooly:busy_count(PoolName) -> {ok, integer()}
```

#### Devuelve el número total de workers que el pool está gestionando (ocupados + disponibles):
```
pooly:total_count(PoolName) -> {ok, integer()}
```

## Licencia y Derechos de Autor

Copyright &copy;2011 Andrew Berman

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software distributed under
the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND,
either express or implied. See the License for the specific language governing permissions and
limitations under the License.
