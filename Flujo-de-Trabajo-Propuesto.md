## GitHub Flow base
---
Para este proyecto se ha llegado al acuerdo de equipo que se usara GitHub Flow como formato de flujo de trabajo para el desarrollo de este mismo. Esta decisión se toma ya que es un flujo de trabajo ligero y sin burocracia que favorece la implementación e integración para despliegue continuo. De igual forma, garantiza repositorios bifurcados para cada desarrollador logrando versiones primarias estables dado que las aprobaciones a rama principal “Master” solo se da por los administradores de repositorio por medio de “Pull request” y así llevar los cambios a rama “Master”.
### Repositorios
---
|Nombre   | Ubicación (url/directorio) |Propósito |
|---|---|---|
| MISW4201-202114-Grupo24 |https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo24 | El repositorio como sistema de información tiene la finalidad de organizar, preservar y depositar el código fuente e información referente al proyecto IONIC. |

### Ramas
---
  
|Nombre rama   |Propósito   |
|---|---|
|Master / Main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |
|HUX_Feature   | Cada rama feature contiene la implementaciÃ³n de una funcionalidad o historia de usuario número “XX”. |


### Flujo
---
Entonces siendo así se tendrá una rama “Master” de la cual bifurcaran las ramas que cada desarrollador cree:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/vVP9Xcn/Imagen1.png" alt="Imagen1" border="0"></a>
  

Desde esta rama vendrá el primer paso que será la Creación de una rama por medio del siguiente comando:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/xGmd7pw/Imagen0.png" alt="Imagen0" border="0"></a>
 
Con este comando garantizamos que se cree una rama nueva y adicional que el desarrollador este en ese momento “sobre” ella para trabajar sin inconvenientes. Cabe aclarar que el nombre de la rama se usará el nombre “HU’numero’_’feature’” donde numero será el numero dado a la HU a desarrollar y “feature” el nombre de la característica que se esta desarrollando sobre esa rama.
Una vez creara la rama, es tiempo de realizar los cambios y desarrollos. Cuando pasa esto ya sea un adicionar, modificar o borrar, se deberá realizar los commit suficientes para adicionarlos a la rama. 

<a href="https://imgbb.com/"><img src="https://i.ibb.co/QDpHBdZ/Imagen2.png" alt="Imagen2" border="0"></a>
 
Cabe decir que los commits crearan un histórico transparente de tu trabajo. Cada commit tiene asociado un mensaje, en el cual se describe explicando porque se realiza el cambio en particular. Cada commit es considerar una unidad de cambio. Para esto se realizan los siguientes comandos:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/1qJxHvy/Imagen3.png" alt="Imagen3" border="0"></a>
 
<a href="https://imgbb.com/"><img src="https://i.ibb.co/vdMzJ7j/Imagen4.png" alt="Imagen4" border="0"></a>
 

Teniendo esto ya claro se decide realizar el “Pull Request” del cambio. Entiéndase que el “Pull Request” inicializa una discusión sobre los cambios realizados con los commits. En este punto el equipo podrá ver exactamente cuales cambios podrían ser integrados si cumplen con el requisito inicial. 
Cada usuario abre un “Pull Request” por medio de GIT:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/tPZnbY3/Imagen5.png" alt="Imagen5" border="0"></a>
 
Acá se deberá especificar el cambio que se desee que sea integrado a la rama principal por medio de una solicitud.
 
Una vez solicitada la “Pull Request”, desde GitActions se validara y aprobara automáticamente los cambios generados haciendo el “Push” a la rama con los cambios.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/QcXdY5Z/Imagen6.png" alt="Imagen6" border="0"></a>
 
Adicionalmente se realizarán las pruebas pertinentes en ambiente productivo antes de realizar el “merge” en la rama “Master”. Como estrategia de Integración continua, una vez el “Pull request” ha sido revisado y los “tests” de pruebas hayan dado “OK”, se verifican los cambios sobre producción. 
*Nota: Si los cambios llegan a dar problemas, no pasaran en la ejecución de GitActions.
Finalmente, una vez todo ha sido verificado, es tiempo de realizar el merge del código en la rama principal “Master”

<a href="https://imgbb.com/"><img src="https://i.ibb.co/vVmmfN6/Imagen7.png" alt="Imagen7" border="0"></a>
 

Para este procedimiento desde GitActions se generar el merge para realizar con la rama Main o Master: 

<a href="https://imgbb.com/"><img src="https://i.ibb.co/MnCHWK1/Imagen9.png" alt="Imagen9" border="0"></a>
 
Primero se ubica sobre la rama Main que en este caso es “Master” con el comando “Checkout”. 
Luego ejecuta el comando “Merge” + la rama que creamos.
Si todo va OK tenemos ya los cambios subidos a la rama principal.


### Acuerdos
---
  
|Acción   |Quién   |Cuando   |Donde   |
|---|---|---|---|
| La Creación de ramas features | Equipo de Desarrollo | Se realizara una nueva feature   | Desde local   |
| La aprobación Pull Request | Equipo de Desarrollo | Cuando este el Done   | Repositorio por medio de GitActions |
| Clonación Ramas | Equipo de Desarrollo | Cuando se va a realizar una nueva feature   | Desde equipo Local   |
| Integraciones de Ramas | Equipo de Desarrollo | Se realice una modificación sobre alguna feature o requisito  | Desde una pull request   |
| Modificación de Ramas features | Equipo de Desarrollo | Se realice una modificación sobre alguna feature o requisito  | Desde Local   |
| Eliminación de Ramas features | Equipo de Desarrollo | Cuando se da el DoD del requisito  | Desde equipo Local  |
| Cobertura de pruebas unitarias | Equipo de Desarrollo | Cuando se realiza un desarrollo de un feature nuevo  | desde Local  |
| Cobertura de pruebas funcionales automatizada | Equipo de Desarrollo | Se realiza el desarrollo de una nueva feature  | Desde GitActions  |





