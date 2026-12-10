# 原生 arm64 的 PostGIS 镜像
# 官方 postgis/postgis 只有 amd64,这里用官方 postgres:17(多架构)+ PGDG apt 包构建
# 数据目录、用户、entrypoint 与官方 postgis 镜像完全一致,可无缝替换
FROM postgres:17

RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        postgresql-17-postgis-3 \
        postgresql-17-postgis-3-scripts \
    ; \
    rm -rf /var/lib/apt/lists/*
