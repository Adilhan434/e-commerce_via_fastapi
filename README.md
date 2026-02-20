# FastAPI Products API

## Setup
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Run
```bash
uvicorn main:app --reload
```

## Endpoints
- GET `/products` - List all products
- POST `/products` - Create a product
- GET `/products/{id}` - Get a product by ID

## Example
```bash
curl -X POST "http://localhost:8000/products" -H "Content-Type: application/json" -d '{"name":"Laptop","price":999.99}'
```
