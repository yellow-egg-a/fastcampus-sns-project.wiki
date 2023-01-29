# 1️⃣ PostgreSQL 설치 후 psql 실행하여 아래 명령어 수행

``` sql
CREATE ROLE admin_sns WITH LOGIN PASSWORD 'admin_sns';

ALTER USER admin_sns WITH CREATEDB;
ALTER USER admin_sns WITH SUPERUSER;

-- user 목록 확인
\du

CREATE DATABASE sns;
GRANT ALL PRIVILEGES ON DATABASE sns TO admin_sns;

-- database 목록 확인
\l

\connect sns

select * from "user";
```

# 2️⃣ 프로젝트의 application.yaml에 아래 설정 정보 추가
```
spring.datasource:
  hikari.maximum-pool-size: 4
  url: jdbc:postgresql://localhost:5432/sns
  username: admin_sns
  password: admin_sns
  platform: postgres
  driver-class-name: org.postgresql.Driver
```