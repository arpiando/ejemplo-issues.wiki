## HU07: Consultar el listado de películas

| Elemento           | Descripción                    | 
|-------------------------|--------------------------------| 
| Nombre                  | Crear apuesta                   | 
| Descripción             | Como usuario administrador quiero crear una nueva apuesta para asociarla a un competidor y carrera existente              | 
| Criterios de aceptación | * El campo _Valor_ no debe estar vacío. | 
|  | * La apuesta debe quedar asociada a un competidor existente en el sistema | 
|  | * La apuesta debe quedar asociada a un apostador existente en el sistema | 
|  | * Al seleccionar la opción _Añadir Apuesta_ en la pantalla de _Apuestas_ se debe abrir una ventana para digitar el valor de la apuesta, seleccionar el competidor existente en el sistema y seleccionar el apostador existente en el sistema | 
|  | Corrección: * El valor ingresado no de debe ser negativo |
|  | Corrección: * El valor ingresado debe ser un número decimal |
| Mockups                 | <img width="173" alt="image" src="https://github.com/user-attachments/assets/88d9eb61-a417-4c6d-8a05-06252e3de045">                  | 
| Autor                   | Andrés Romero                      | 




### Revisión
| Criterio      | Comentario       | Realizado por | Solucionado |
|---------------|------------------|---------------|-------------|
| Completo      | La historia cubre los aspectos esenciales en la creación de una apuesta, sin embargo no tiene como criterio la validación del monto a apostar ya sea un numero positivo (mayor a 0) o un monto entero o decimal.  | Fabrizio Cucina     | Si |
| Consistente   | La historia es consistente ya que asegura que los campos solo se puedan crear si existe un competidor y apostador asociado a la apuesta, además del valor| Fabrizio Cucina      | Si |
| Negociable    | la historia es negociable ya que puede fácilmente el modificar algún valor o atributo necesario para la creación de una apuesta. | Fabrizio Cucina      | Si |
| Valiosa       | La historia es valiosa ya que permite cubrir un aspecto fundamental de la aplicación, que es poder crear apuestas. Haciendo rentable el negocio. | Fabrizio Cucina     | Si |
| Estimable     | La historia es estimable ya que la historia y las tareas son claras y concretas. | Fabrizio Cucina      | Si |
| Pequeña       | La historia es pequena y manejable, ya que se enfoca en la creacion de una apuesta y no en otros aspectos relacionados. | Fabrizio Cucina     | Si |
| Comprobable   | la historia es comprobable ya que al momento de escribir una apuesta , esta sale reflejado en la lista de apuestas. | Fabrizio Cucina      | Si |
