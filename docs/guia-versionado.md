# Guia de Versionado con Git

## Conceptos clave

### Repositorio
Un repositorio es un espacio donde se almacena todo el historial de cambios de un proyecto.

### Ramas (Branches)
- **main/master**: Rama principal con la version estable del proyecto.
- **Ramas secundarias**: Lineas de desarrollo independientes para nuevas funcionalidades o correcciones.

### Commits
Un commit es una instantanea de los cambios realizados en el codigo. Se recomienda usar etiquetas:
- `[new]`: Recurso nuevo
- `[improved]`: Mejora de funcionalidad existente
- `[fixed]`: Correccion de error
- `[updated]`: Reemplazo de recurso
- `[docs]`: Cambios en documentacion

### Operaciones basicas
1. **Clone**: Copiar un repositorio remoto a la maquina local
2. **Commit**: Guardar cambios en el repositorio local
3. **Push**: Subir cambios al repositorio remoto
4. **Pull**: Descargar y fusionar cambios del remoto
5. **Merge**: Combinar los cambios de una rama con otra

## Buenas practicas
- Escribir mensajes de commit claros y descriptivos
- Crear ramas para cada funcionalidad nueva
- Hacer commits frecuentes y pequenos
- Revisar los cambios antes de hacer push
