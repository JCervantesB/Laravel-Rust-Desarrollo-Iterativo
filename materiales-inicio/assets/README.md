# Assets del Quiosco

Este directorio contiene la **estructura y el manifiesto** de los 66 archivos que necesita el proyecto.
Los archivos binarios no están incluidos en el curso: deposita aquí los reales antes de la Lección 1.6.

## Estructura al copiarlos al proyecto

```text
public/
├── logo.svg                  → Logo (160x160)
├── icon_cafe.svg             → CategoryIcon de Cafe
├── icon_hamburguesa.svg
├── icon_pizza.svg
├── icon_dona.svg
├── icon_pastel.svg
├── icon_galletas.svg
└── products/                 → 59 fotos .jpg, una por producto
```

`getImagePath(path)` resuelve un nombre como `cafe_01` a `/products/cafe_01.jpg`; si `path` empieza por `https://res.cloudinary.com`, devuelve la URL intacta (`REQ-TR-03`).

## 1. Logotipo e iconos (7 archivos)

- `logo.svg`
- public/icon_cafe.svg
- public/icon_hamburguesa.svg
- public/icon_pizza.svg
- public/icon_dona.svg
- public/icon_pastel.svg
- public/icon_galletas.svg

## 2. Fotos de producto (59 archivos)

| id | Archivo en `public/products/` | Categoría |
| --- | --- | --- |
| 1 | `cafe_01.jpg` | Cafe |
| 2 | `cafe_02.jpg` | Cafe |
| 3 | `cafe_03.jpg` | Cafe |
| 4 | `cafe_04.jpg` | Cafe |
| 5 | `cafe_05.jpg` | Cafe |
| 6 | `cafe_06.jpg` | Cafe |
| 7 | `cafe_07.jpg` | Cafe |
| 8 | `cafe_08.jpg` | Cafe |
| 9 | `cafe_09.jpg` | Cafe |
| 10 | `cafe_10.jpg` | Cafe |
| 11 | `cafe_11.jpg` | Cafe |
| 12 | `cafe_12.jpg` | Cafe |
| 13 | `cafe_13.jpg` | Cafe |
| 14 | `cafe_14.jpg` | Cafe |
| 15 | `donas_01.jpg` | Donas |
| 16 | `donas_02.jpg` | Donas |
| 17 | `donas_03.jpg` | Donas |
| 18 | `donas_04.jpg` | Donas |
| 19 | `donas_05.jpg` | Donas |
| 20 | `donas_06.jpg` | Donas |
| 21 | `donas_07.jpg` | Donas |
| 22 | `donas_08.jpg` | Donas |
| 23 | `donas_09.jpg` | Donas |
| 24 | `donas_10.jpg` | Donas |
| 25 | `donas_11.jpg` | Donas |
| 26 | `donas_12.jpg` | Donas |
| 27 | `donas_13.jpg` | Donas |
| 28 | `donas_14.jpg` | Donas |
| 29 | `galletas_01.jpg` | Galletas |
| 30 | `galletas_02.jpg` | Galletas |
| 31 | `galletas_03.jpg` | Galletas |
| 32 | `galletas_04.jpg` | Galletas |
| 33 | `galletas_05.jpg` | Galletas |
| 34 | `galletas_06.jpg` | Galletas |
| 35 | `hamburguesas_01.jpg` | Hamburguesas |
| 36 | `hamburguesas_02.jpg` | Hamburguesas |
| 37 | `hamburguesas_03.jpg` | Hamburguesas |
| 38 | `hamburguesas_04.jpg` | Hamburguesas |
| 39 | `hamburguesas_05.jpg` | Hamburguesas |
| 40 | `hamburguesas_06.jpg` | Hamburguesas |
| 41 | `hamburguesas_07.jpg` | Hamburguesas |
| 42 | `hamburguesas_08.jpg` | Hamburguesas |
| 43 | `pastel_01.jpg` | Pasteles |
| 44 | `pastel_02.jpg` | Pasteles |
| 45 | `pastel_03.jpg` | Pasteles |
| 46 | `pastel_04.jpg` | Pasteles |
| 47 | `pastel_05.jpg` | Pasteles |
| 48 | `pastel_06.jpg` | Pasteles |
| 49 | `pizzas_01.jpg` | Pizzas |
| 50 | `pizzas_02.jpg` | Pizzas |
| 51 | `pizzas_03.jpg` | Pizzas |
| 52 | `pizzas_04.jpg` | Pizzas |
| 53 | `pizzas_05.jpg` | Pizzas |
| 54 | `pizzas_06.jpg` | Pizzas |
| 55 | `pizzas_07.jpg` | Pizzas |
| 56 | `pizzas_08.jpg` | Pizzas |
| 57 | `pizzas_09.jpg` | Pizzas |
| 58 | `pizzas_10.jpg` | Pizzas |
| 59 | `pizzas_11.jpg` | Pizzas |

**Total:** 1 logotipo + 6 iconos + 59 fotos = **66 archivos**.
