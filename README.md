# grab-lite

Backend gọi xe viết bằng Go, làm để học hệ thống event-driven từng bước.

## Chạy thử

Cần Go 1.27+.

```bash
cd services/order-service
go run .
# mở terminal khác:
curl http://localhost:8081/healthz
```

## Test

```bash
cd services/order-service
go vet ./...
go test ./...
```

## Lộ trình

1. [x] Khung repo, `order-service` có `/healthz`, CI
2. [ ] Postgres + migration bảng `orders`
3. [ ] `domain`: Order và quy tắc hợp lệ
4. [ ] `app`: use case CreateOrder
5. [ ] `adapters`: HTTP + Postgres, `POST /orders`
6. [ ] Idempotency-Key
7. [ ] Outbox + Kafka
