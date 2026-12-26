![API Stand Tests](banner.png)
 # API Stand Tests | API REST Testing

## Descripción

Automatización de 10 pruebas de API REST para validar la creación de usuarios con Python, Pytest y Requests.

## Objetivo

Validar las reglas de creación de usuarios mediante pruebas automatizadas del parámetro `firstName`.

## Herramientas utilizadas

- Python
- Pytest
- Requests
- REST API
- JSON
- Git y GitHub

## Cobertura de pruebas

| Escenario | Resultado esperado |
|---|---|
| Nombre de 2 caracteres | HTTP 201 |
| Nombre de 15 caracteres | HTTP 201 |
| Nombre de 1 carácter | HTTP 400 |
| Nombre de 16 caracteres | HTTP 400 |
| Nombre con espacios | HTTP 400 |
| Caracteres especiales | HTTP 400 |
| Nombre con números | HTTP 400 |
| Campo obligatorio omitido | HTTP 400 |
| Nombre vacío | HTTP 400 |
| Tipo de dato numérico | HTTP 400 |

## Técnicas aplicadas

- Análisis de valores límite.
- Particiones de equivalencia.
- Pruebas positivas y negativas.
- Validación de campos obligatorios.
- Verificación de códigos HTTP y respuestas JSON.

## Estructura del proyecto

- `configuration.py`: configuración del servidor y endpoints.
- `data.py`: datos de prueba.
- `sender_stand_request.py`: solicitudes HTTP.
- `create_user_test.py`: pruebas automatizadas.

## Ejecución

1. Instalar las dependencias: `pip install pytest requests`
2. Configurar una URL válida del entorno de pruebas.
3. Ejecutar: `pytest create_user_test.py -v`

## Resultados

- 10 pruebas automatizadas.
- 2 escenarios positivos.
- 8 escenarios negativos.

La ejecución requiere un entorno de pruebas disponible.

## Autora

María Fernanda León Rico  
QA Tester Junior | Functional & API Testing
