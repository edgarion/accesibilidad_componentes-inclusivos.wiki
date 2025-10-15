**## Ejemplo: tabindex="-1" **
en desplegables de selección de talla por qué usar tabindex="-1"
El tabindex="-1" es útil en desplegables porque:

* Evita duplicar navegación: El contenedor desplegable no debería ser navegable, solo los elementos dentro
* Mejora la accesibilidad: Los lectores de pantalla no se pierden en contenedores intermedios
* Control programático: Permite enfocar el contenedor mediante JavaScript cuando sea necesario

Beneficios clave del tabindex="-1"

1. Orden de navegación limpio: Al presionar Tab, solo navegas por elementos accionables (botón principal y opciones dentro)
2. Control programático: JavaScript puede enfocar el desplegable cuando sea necesario sin que interfiera con la navegación natural
3. Mejor experiencia con lectores de pantalla: Evita anuncios redundantes del contenedor

Este patrón es ideal para desplegables, modales y cualquier contenedor que no deba ser parte del flujo normal de navegación.


***





