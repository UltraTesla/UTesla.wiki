**Ultra Tesla** utiliza servicios, que son básicamente mini-programas que se adhieren a la ejecución del servidor, siguiendo una sintaxis en HTTP como la siguiente: \<scheme\>://\<netloc\>/\<Service\>/\<Sub-Service\>/\<...\>

Donde *\<scheme\>* es '**http**' o '**https**' según la configuración del servidor; *\<netloc\>* es básicamente la dirección del servidor; *\<Service\>* es el nombre del servicio, que para este ejemplo será "**hello_world**" y los demás que son *\<Sub-Service\>* y *\<...\>* son básicamente otros mini-programas que se tendrán que usar anteponiendo el nombre del servicio anterior, por ejemplo, *\<Service\>/\<Sub-Service\>/\<Sub-Service 1\>/\<Sub-Service 2\>/\<...\>* y así según lo que el administrador haya propuesto.

```python
class Handler:
    async def get(self):
    	await self.write('Hello World!')
```

Un ejemplo real con el servicio nombrado como **complements/hello_world.py** en una URL se vería como lo siguiente (**suponiendo que la dirección del servidor sea localhost**): **http://localhost:17000/hello_world**