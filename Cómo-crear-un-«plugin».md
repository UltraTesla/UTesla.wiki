El proyecto Ultra Tesla cuenta con una herramienta llamada UTeslaCLI que está pensada para aumentar la eficiencia tanto en el mantenimiento como en la creación de la infraestructura de la red. Al igual que UTesla con los servicios, UTeslaCLI cuenta con «*plugins*» que permiten ampliarlo.

## Plugin básico

El siguiente «*plugin*» es una prueba para demostrar lo fácil que puede ser crearlos.

**modules/Cmd/hello_world/hello_world-config.py**
```python
information = {
    "description" : "Mostrar texto por pantalla",
    "commands"    : [
        {
            "positionals" : [
                {
                    "args"    : ("text",),
                    "help"    : "El texto a mostrar"
                    
                }
                
            ]

        }
        
    ],
    "version"     : "1.0.0"
        
}
```

**modules/Cmd/hello_world/hello_world.py**
```python
def MainParser(args):
    print("Texto:", args.text)
```

**Ejecución:**
```bash
python3.8 ./UTeslaCLI hello_world 'Hello World!'
Texto: Hello World!
```

## Creación:
Antes de hacer nada es necesario crear una carpeta con el nombre del «*plugin*» en la carpeta raíz donde residan los «*plugins*» (**modules/Cmd**, por defecto, según **config/UTesla.ini**).

```bash
mkdir 'modules/Cmd/<Nombre del plugin>'
```

**Ejemplo**:

```bash
mkdir modules/Cmd/hello_world
```

Ahora se deben crear dos archivos de Python dentro de esa carpeta con el mismo nombre de ella.

```bash
touch 'modules/Cmd/<Nombre del plugin>/<Nombre del plugin>-config.py'
touch 'modules/Cmd/<Nombre del plugin>/<Nombre del plugin>.py'
```

El primero, es un archivo de configuración que indica los parámetros y opciones generales; el segundo, es el «plugin» en sí.

La razón por la que se crean archivos separados es:

1. Como se hacen cosas diferentes, se separan.
2. Disminuye el uso de memoria y se usa el requerido, además que la carga es muy eficiente de esa manera, ya que al principio se carga sólo el archivo de configuración y cuando en verdad se requiere, el código del «*plugin*».

Pero aún no ha concluido con la operación.

Vamos a escribir primero el archivo de configuración:

**modules/Cmd/<Nombre del plugin>/<Nombre del plugin>-config.py**
```python
information = {}
```

En realidad esa es la única información que se necesita para que UTeslaCLI lo pueda aceptar con un «*plugin*» válido, pero si queremos interacción con el usuario necesitamos definir un poco más de información como una descripcion, las opciones aceptadas y opcionalmente el número de la versión del «plugin» y si se requiere, alguna que otra opción que UTeslaCLI procese.

```python
information = {
    "Description" : "<Descripción de lo que hace el plugin>",
    "commands"    : [
        {
            "Nombre del grupo" : [
                {
                    # Parámetros de argparse
                    
                }
                
            ]
            
        }
        
    ],
    "version"     : "Versión del plugin"
        
}
```

Internamente en UTeslaCLI se usa argparse para procesar todas las opciones en la clave ***commands*** por lo que es recomendable leer la documentación de él para explotar todo el potencial: https://docs.python.org/3/library/argparse.html


Ahora necesitaremos el código del mismísimo «*plugin*».

```python
def MainParser(args):
    pass
```

Debe contener una función llamada **MainParser** y debe recibir un argumento; el valor del argumento serán los argumentos según la configuración y según lo que el usuario haya enviado, además de las opciones generales de UTeslaCLI.

## Opciones interesantes

Otras opciones que tal vez puedan sonar interesantes o puedan necesitarse en determinadas situaciones pueden ser las siguientes:

* **persist**: Acepta un booleano o un número entre 0 y 1. Le indica a UTeslaCLI si debería ejecutar un bucle de eventos hasta que se presione CTRL-C; útil cuando se usan aplicativos que requieren de un uso extendido como el «*plugin*» **shareKeys** que ejecuta un servidor HTTP.
* **workspaces**: Acepta una lista. Le indica a UTeslaCLI los espacios de trabajos a usar durante la ejecución del plugin.

## Espacios de trabajos:

Si sé es observador se podrá notar que la mayoría de veces hemos separado muchas partes para trabajar de forma independiente, los espacios de trabajo son otra manera de separar el código, en este caso, módulos.

Aquí se hace referencia a cualquier módulo o librería de Python que se pueda importar de la siguiente manera:

```python
import <Módulo o librería>
```

Simplemente con una importación debería bastar, pero para que eso funcione debemos indicarle a UTeslaCLI qué carpetas usar como espacios de trabajos. Hay tres maneras de hacerlo y cada una de ellas tendrá su prioridad:

* Creando una carpeta con sufijo "**-workspace**": En la creación del «*plugin*» tenemos la opción de agregar dentro de la carpeta en donde se encuentra una carpeta llamada igual al «*plugin*» mas un sufijo con el nombre "**-workspace**". P. ej: **modules/Cmd/hello_world-workspace**.
* Indicando en la configuración del «*plugin*»: Colocando cuantas rutas deseemos en la clave **workspaces** podemos indicarle a UTeslaCLI los espacios de trabajos
* Usando la opción **--path** en UTeslaCLI: Ajustando tantas veces la opción **--path** podemos indicarle a UTeslaCLI los espacios de trabajo que deseamos que se incluyan en el PATH de Python.

## Prioridad en los espacios de trabajo

### TODO