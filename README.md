# Patitas del Valle – Tienda y agenda para mascotas (Cali)

Proyecto integrador del curso de Django (SENA – ADSO) con identidad visual en tonos morados, violetas y grises.

## Qué hace el proyecto
- Catálogo de productos con búsqueda, filtro por categoría, control de stock y detalle de producto.
- Carrito de compras en sesión, confirmación transaccional (`transaction.atomic`), historial de pedidos y comprobantes con precio histórico.
- Agenda de servicios (peluquería, veterinaria y paseos) con validación de zona horaria (`America/Bogota`), días hábiles, anticipación, cupo y cancelación.
- Roles `Cliente` y `Administrador`, panel de administración con alertas de inventario y `TabularInline` en pedidos, más páginas `403`, `404` y `500` propias.

Se recomienda utilizar version de python 3.13, version con mejor seguridad y con algo de vigencia.

## Instalación
1. `python -m venv venv`
2. `venv\Scripts\activate` (Linux/macOS: `source venv/bin/activate`)
3. `pip install "Django>=5.2,<5.3"` version lts de django.
4. `pip install -r requirements.txt`
5. `pip install pillow`
6. `python manage.py migrate`
7. `python manage.py createsuperuser`
8. `python manage.py runserver`

## Datos de ejemplo
Ingrese como administrador y pulse **«Cargar datos de ejemplo»** en el menú (no se incluyen credenciales reales ni datos personales sensibles).

## Pruebas
`python manage.py test`

## Autor
Jhonier Ferney P. – Programa ADSO (Cali)