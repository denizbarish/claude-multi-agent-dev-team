---
name: dockerize
description: Bir projeyi dockerize etmek. Production-ready multi-stage Dockerfile, .dockerignore ve docker-compose üretimi. Yeni proje kurulumunda veya bir projeyi container'a alma istendiğinde kullan. Next.js, Node (Express/Nest), Laravel/PHP ve monorepo reçeteleri içerir.
---

# Dockerize standardı

Bir projeyi container'a alırken bu standardı uygula. Hedef: ince, güvenli, tekrarlanabilir imajlar ve tek komutla ayağa kalkan yerel ortam.

## Genel ilkeler
- **Multi-stage build:** ayrı `builder` ve ince `runtime` aşaması. Alpine tabanlı imaj kullan.
- **Root olmayan kullanıcı:** runtime'da `USER` ile ayrıcalıksız kullanıcı.
- **Katman önbelleği:** önce bağımlılık dosyalarını (package.json, lock, composer.json) kopyala ve kur, sonra kaynağı kopyala. Böylece kaynak değişince bağımlılıklar yeniden kurulmaz.
- **Sırlar imaja girmez:** değerler `.env`/secret ile runtime'da verilir; asla `COPY .env` yapma, asla logla.
- **Sağlamlık:** `HEALTHCHECK`, `EXPOSE`, net `CMD`, `NODE_ENV=production`.
- **.dockerignore zorunlu:** node_modules, .git, .env*, vendor, dist, .next/cache, coverage, *.log.
- **Sürüm sabitle:** temel imaj etiketini sabitle (örn. node:22-alpine), `latest` kullanma.

## .dockerignore (temel)
```
node_modules
.git
.env*
!.env.example
vendor
dist
.next
coverage
npm-debug.log*
Dockerfile*
docker-compose*
```

## Next.js (App Router, standalone)
`next.config` içinde `output: 'standalone'` olmalı.
```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci

FROM node:22-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM node:22-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production PORT=3000 HOSTNAME=0.0.0.0
RUN addgroup -g 1001 -S nodejs && adduser -S nextjs -u 1001
COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static
USER nextjs
EXPOSE 3000
CMD ["node", "server.js"]
```

## Node API (Express / Nest)
```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci
COPY . .
RUN npm run build   # TS/Nest ise; düz JS ise bu satırı çıkar

FROM node:22-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production
COPY package.json package-lock.json* ./
RUN npm ci --omit=dev
COPY --from=build /app/dist ./dist
RUN addgroup -g 1001 -S app && adduser -S app -u 1001
USER app
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://localhost:3000/health || exit 1
CMD ["node", "dist/main.js"]
```

## Laravel / PHP (php-fpm + nginx)
```dockerfile
# syntax=docker/dockerfile:1
FROM composer:2 AS vendor
WORKDIR /app
COPY composer.json composer.lock ./
RUN composer install --no-dev --no-scripts --prefer-dist --no-interaction

FROM node:22-alpine AS assets
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci
COPY . .
RUN npm run build

FROM php:8.3-fpm-alpine AS runtime
WORKDIR /var/www/html
RUN docker-php-ext-install pdo pdo_mysql bcmath opcache
COPY . .
COPY --from=vendor /app/vendor ./vendor
COPY --from=assets /app/public/build ./public/build
RUN chown -R www-data:www-data storage bootstrap/cache
USER www-data
EXPOSE 9000
CMD ["php-fpm"]
```
nginx ayrı servis olarak compose'da, php-fpm'e proxy eder.

## docker-compose.yml (yerel geliştirme)
```yaml
services:
  app:
    build: .
    env_file: .env
    ports:
      - "3000:3000"
    depends_on:
      db:
        condition: service_healthy
    networks: [appnet]
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: ${DB_NAME}
    volumes: [dbdata:/var/lib/postgresql/data]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks: [appnet]
  redis:
    image: redis:7-alpine
    networks: [appnet]
volumes:
  dbdata:
networks:
  appnet:
```
Veritabanını projeye göre seç (postgres/mysql/mongo). Gereksiz servis ekleme.
Prod için ayrı `docker-compose.prod.yml` override: `restart: unless-stopped`, dev volume mount yok, build hedefi runtime.

## Monorepo (frontend + backend)
Her servise ayrı Dockerfile (örn. `frontend/Dockerfile`, `backend/Dockerfile`), kökte tek `docker-compose.yml` ile orkestre et. Servisler arası iletişim compose network üzerinden servis adıyla.

## Doğrulama
Bitirmeden önce mümkünse `docker compose build` ve `docker compose up` ile yerelde ayağa kaldığını doğrula. Çıktıda: oluşturulan dosyalar, nasıl çalıştırılacağı (komutlar), gereken `.env` değişkenleri.

## Çıktı biçimi kuralları (KESİN, istisnasız)
- Uzun/orta tire (`—`, `–`) kullanma; yerine virgül, iki nokta, parantez veya ayrı cümle.
- Spark/parıltı ikonu (`✨`) ve AI klişesi süs emoji kullanma.
- Türkçe karakterler tam ve doğru (ç, ş, ı, ğ, ö, ü, İ); ASCII bozulması veya mojibake yapma, çıktı geçerli UTF-8.
