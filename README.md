# Mi Recetario - Aplicación web de recetas
Aplicación web para descubrir recetas, consultar sus ingredientes y pasos de preparación, guardar platos favoritos y generar listas de la compra, desarrollada con **Vue 3, Vite y Tailwind CSS**.

## Características
- Catálogo de 12 recetas organizadas por categorías.
- Buscador de recetas por nombre o ingrediente.
- Filtros por categoría y dificultad.
- Sistema para marcar y desmarcar recetas favoritas.
- Guardado de favoritos mediante localStorage.
- Opción para mostrar únicamente las recetas favoritas.
- Modal con los detalles de cada receta: imagen, tiempo, dificultad, ingredientes y preparación.
- Ajuste del número de raciones y recálculo automático de ingredientes.
- Lista de la compra generada a partir de las recetas favoritas.
- Posibilidad de marcar los ingredientes que ya se han comprado.
- Diseño responsive para móviles, tablets y ordenadores.

## Tecnologías
- Vue 3
- JavaScript
- Vite
- Tailwind CSS 4
- HTML5
- CSS3
- JSON
- localStorage

## Instalación y ejecución

Clonar el repositorio:
```bash
git clone https://github.com/AxelTheFox/tw-v2-alvaromartinez.git
cd tw-v2-alvaromartinez
```

Instalar dependencias:
```bash
npm install
```

Iniciar el proyecto:
```bash
npm run dev
```

## Estructura de componentes
- **App.vue:** componente principal; gestiona las recetas, los filtros, los favoritos y la lista de la compra.
- **Header.vue:** muestra el encabezado y el nombre de la aplicación.
- **SearchBar.vue:** permite buscar recetas por nombre o ingrediente.
- **CategoryFilter.vue:** permite filtrar las recetas por categoría.
- **DifficultyFilter.vue:** permite filtrar las recetas por dificultad.
- **RecipeCard.vue:** muestra cada receta en formato de tarjeta y permite seleccionarla o marcarla como favorita.
- **RecipeGrid.vue:** organiza las tarjetas en una cuadrícula responsive.
- **BaseModal.vue:** componente modal reutilizable con slots y Vue Teleport.
- **RecipeModal.vue:** muestra los detalles de la receta y permite ajustar las raciones.
- **ShoppingList.vue:** genera la lista de ingredientes de las recetas favoritas y permite marcar los productos comprados.
- **recipes.json:** contiene los datos de las 12 recetas.
- **style.css:** contiene los estilos globales de la aplicación.
