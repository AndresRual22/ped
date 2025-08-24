# Plataforma Inteligente – Django Monolito Modular

## Requisitos
- Python 3.11+
- PostgreSQL 14+
- (Opcional) Docker

## Pasos rápidos
1. Levanta PostgreSQL con Docker:
   ```bash
   docker compose up -d
   ```
2. Instala dependencias:
   ```bash
   pip install -r requirements.txt
   ```
3. Ejecuta migraciones:
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```
4. Levanta servidor:
   ```bash
   python manage.py runserver
   ```
5. Endpoints ejemplo:
   - `GET /api/inventory/?tenant_id=mi_empresa`
   - `POST /api/inventory/`
   - `GET /api/suppliers/`
   - `POST /api/sales/`
