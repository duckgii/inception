<div align="center">

# Inception

**NGINX, WordPress(PHP-FPM), MariaDB를 각각 직접 만든 Docker 이미지로 띄우고 Compose로 묶은 42서울 인프라 과제**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress_+_PHP--FPM_7.4-21759B?style=flat-square&logo=wordpress&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![Debian](https://img.shields.io/badge/Debian_bullseye-A81D33?style=flat-square&logo=debian&logoColor=white)
![42Seoul](https://img.shields.io/badge/42Seoul-5서클-000000?style=flat-square)

</div>

## 과제 소개

미리 만들어진 공식 이미지를 받아 쓰지 않고, 서비스마다 Debian 이미지에서 출발해 Dockerfile을 직접 작성합니다. 컨테이너 세 개를 하나의 네트워크로 묶고, 외부에서는 HTTPS(443)로만 접속할 수 있게 합니다. 컨테이너를 지워도 데이터베이스와 사이트 파일은 남아 있어야 합니다.

## 구성

```
            HTTPS :443
                │
        ┌───────▼────────┐
        │     nginx      │  TLS 1.2 / 1.3, 자체 서명 인증서
        └───────┬────────┘
                │ FastCGI  wordpress:9000
        ┌───────▼────────┐
        │   wordpress    │  PHP-FPM 7.4, wp-cli
        └───────┬────────┘
                │ MySQL  :3306
        ┌───────▼────────┐
        │    mariadb     │
        └────────────────┘
      (세 컨테이너 모두 intra 브리지 네트워크)
```

| 컨테이너 | 하는 일 |
|:--|:--|
| **nginx** | 빌드할 때 `openssl`로 자체 서명 인증서를 만들고 443 포트만 엽니다. `.php` 요청은 FastCGI로 `wordpress:9000`에 넘기고, 나머지는 `/var/www/html`에서 바로 응답합니다. |
| **wordpress** | PHP-FPM이 소켓 대신 `0.0.0.0:9000`에서 요청을 받도록 설정을 바꿨습니다. 시작 스크립트가 wp-cli로 WordPress(한국어판) 다운로드, `wp-config.php` 생성, 사이트 설치, 관리자 외 일반 사용자 생성까지 처리합니다. |
| **mariadb** | 다른 컨테이너에서 접속할 수 있게 `bind-address`를 `0.0.0.0`으로 바꿨습니다. 시작 스크립트가 데이터 디렉터리를 초기화하고, root 비밀번호 설정, 데이터베이스와 사용자 생성, 권한 부여 SQL을 `--bootstrap` 모드로 실행합니다. |

### 데이터 보존

| 볼륨 | 컨테이너 경로 | 호스트 경로 |
|:--|:--|:--|
| `mariadbDB` | `/var/lib/mysql` | `/home/yeoshin/data/mariadb` |
| `wordpressDB` | `/var/www/html` (nginx, wordpress 공유) | `/home/yeoshin/data/wordpress` |

볼륨을 호스트 디렉터리에 bind로 연결해서 컨테이너를 지웠다가 다시 올려도 글과 DB가 그대로 남습니다. 모든 컨테이너는 `restart: always`로 설정했습니다.

## 고민한 점

- **다시 시작해도 망가지지 않게.** 컨테이너는 재시작될 때마다 시작 스크립트를 다시 실행합니다. 그래서 WordPress 스크립트는 `wp-config.php`가 이미 있으면 다운로드와 설정 생성을 건너뛰고, `wp core is-installed`로 설치 여부를 확인한 뒤에만 설치합니다.
- **nginx와 PHP-FPM 연결.** 두 서비스가 다른 컨테이너에 있어 유닉스 소켓을 쓸 수 없습니다. PHP-FPM을 TCP 9000번으로 열고, nginx는 Compose 네트워크의 서비스 이름(`wordpress`)으로 찾아가게 했습니다.
- **메인 프로세스는 포그라운드로.** 시작 스크립트 마지막에 `exec "$@"`로 `php-fpm7.4 -F`, `mysqld`를 PID 1로 실행하고, nginx도 `daemon off;`로 띄워 컨테이너가 바로 종료되지 않게 했습니다.

## 실행

```bash
make          # 호스트 데이터 디렉터리를 만들고 docker compose up -d --build
make clean    # 컨테이너와 이미지 삭제 (데이터는 유지)
make fclean   # 볼륨과 호스트 데이터까지 삭제
make re       # 전부 지우고 다시 빌드
```

브라우저에서 `https://yeoshin.42.fr`로 접속합니다. 자체 서명 인증서라 브라우저 경고가 뜹니다. 로컬에서 접속하려면 `/etc/hosts`에 도메인을 등록해야 합니다.

환경 변수는 `srcs/.env`에서 읽습니다.

| 서비스 | 변수 |
|:--|:--|
| wordpress | `DBNAME` `DBUSER` `DBPASS` `DBHOST`, `URL` `TITLE`, `ADMIN_USER` `ADMIN_PASSWORD` `ADMIN_EMAIL`, `USER` `USER_EMAIL` `ROLE` `USER_PASS` |
| mariadb | `MARIADB_ROOT` `MARIADB_ROOT_PASSWORD` `MARIADB_DATABASE` `MARIADB_USER` `MARIADB_PASSWORD` |

## 파일 구조

```
Makefile
srcs/
├── docker-compose.yaml
├── .env
└── requirements/
    ├── nginx/        Dockerfile, conf/default.conf
    ├── wordpress/    Dockerfile, docker-entrypoint.sh
    └── mariadb/      Dockerfile, tools/docker-entrypoint.sh
```
