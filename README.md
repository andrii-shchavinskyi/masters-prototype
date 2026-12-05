# ChainMart BI — Прототип системи індексації блокчейн-даних

Автоматизований ETL-конвеєр та сервіс генерації аналітичних вітрин за ABI смарт-контрактів Ethereum з інтеграцією у PostgreSQL, FastAPI та Grafana.

## Структура проєкту
- `abis/` — описи ABI та метаданих токенів (`erc20_usdc.json`, `uniswap_v3_pool.json`)
- `app/abi_mapper.py` — модуль автоматичного відображення ABI у DDL PostgreSQL (таблиці `decoded.*`, індекси BRIN/B-Tree, вітрини `analytics.*`)
- `app/extractor.py` — адаптивний JSON-RPC клієнт для Infura з контролем лімітів `-32005`, пакетним збором заголовків та перевіркою цілісності ланцюга (`parent_hash`)
- `app/decoder.py` — ABI-декодер подій та нормалізатор токенів
- `app/pipeline.py` — оркестратор ETL із масовим завантаженням через PostgreSQL `COPY`
- `app/api.py` — REST API шлюз FastAPI (`/health`, `/contracts`, `/ddl/{slug}`, `/metrics/*`)
- `benchmarks/run_benchmarks.py` — порівняльний бенчмарк (Direct RPC vs Raw DB vs Optimized BI Model)
- `grafana/` — автопровізіонування джерела даних PostgreSQL та дашборду

## Запуск
```bash
cp .env.example ../.env  # вкажіть INFURA_API_KEY
docker compose up -d --build
docker compose exec api python -m app.cli sync --blocks 10000
docker compose exec api python -m benchmarks.run_benchmarks
```
- FastAPI Swagger UI: `http://localhost:8000/docs`
- Grafana Dashboard: `http://localhost:3000`
