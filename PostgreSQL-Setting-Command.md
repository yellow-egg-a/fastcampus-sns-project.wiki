# 1️⃣ PostgreSQL 설치 후 psql 실행하여 아래 명령어 수행

``` sql
CREATE ROLE admin_fastcampus_sns WITH LOGIN PASSWORD 'admin_fastcampus_sns';

ALTER USER admin_fastcampus_sns WITH CREATEDB;
ALTER USER admin_fastcampus_sns WITH SUPERUSER;

-- user 목록 확인
\du

CREATE DATABASE fastcampus_sns;
GRANT ALL PRIVILEGES ON DATABASE fastcampus_sns TO admin_fastcampus_sns;

-- database 목록 확인
\l

\connect fastcampus-sns

select * from "user";
```

# 2️⃣ 프로젝트의 application.yaml에 아래 설정 정보 추가
```
spring.datasource:
  hikari.maximum-pool-size: 4
  url: jdbc:postgresql://localhost:5432/fastcampus_sns
  username: admin_fastcampus_sns
  password: admin_fastcampus_sns
  platform: postgres
  driver-class-name: org.postgresql.Driver
```