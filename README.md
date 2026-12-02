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

## 실행 가이드

아래 화면은 모두 Ubuntu(GitHub Actions 러너)에서 이 저장소를 그대로 받아 실제로 띄우고 찍었습니다.

### 준비물

| 필요한 것 | 설치 | 확인 |
|:--|:--|:--|
| Linux (과제 기준 VM) | | |
| Docker Engine과 Compose 플러그인 | [Docker 공식 문서](https://docs.docker.com/engine/install/) | `docker --version`, `docker compose version` |
| make, git, curl | `sudo apt install make git curl` | `make --version` |
| sudo 권한 | `make fclean`이 호스트 데이터 폴더를 `sudo rm -rf`로 지웁니다 | |

### 1단계. 코드 받기

```bash
git clone https://github.com/duckgii/inception.git
cd inception
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/inception/01-clone.png" width="720" alt="1단계: 코드 받기">

### 2단계. `.env` 직접 만들기

`srcs/.env`는 각자 만들어 씁니다. 저장소에 올라가 있는 값은 쓰지 말고, 비밀번호를 모두 새로 정해 아래 형식으로 채웁니다. 화면의 `change-me-...`는 예시 값입니다.

```bash
# wordpress
DBNAME=wordpress_db
DBUSER=wpuser
DBPASS=change-me-db
DBHOST=mariadb
URL=https://yeoshin.42.fr
TITLE=YEOSHIN
ADMIN_USER=wpcli
ADMIN_PASSWORD=change-me-admin
ADMIN_EMAIL=wpcli@example.com
USER=bob
USER_EMAIL=bob@example.com
ROLE=subscriber
USER_PASS=change-me-user
# mariadb
MARIADB_ROOT=root
MARIADB_ROOT_PASSWORD=change-me-root
MARIADB_DATABASE=wordpress_db
MARIADB_USER=wpuser
MARIADB_PASSWORD=change-me-db
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/inception/02-env.png" width="720" alt="2단계: .env">

`DBUSER`와 `MARIADB_USER`, `DBPASS`와 `MARIADB_PASSWORD`, `DBNAME`과 `MARIADB_DATABASE`는 같은 값이어야 WordPress가 DB에 접속합니다.

### 3단계. 도메인 등록과 데이터 폴더

nginx는 `yeoshin.42.fr`으로 설정되어 있습니다. 내 컴퓨터에서 이 주소가 나를 가리키게 합니다.

```bash
echo "127.0.0.1 yeoshin.42.fr" | sudo tee -a /etc/hosts
```

볼륨은 `/home/yeoshin/data` 아래에 연결됩니다. `make`가 이 폴더를 만드는데, 다른 계정이라면 `/home/yeoshin`을 만들 권한이 없으니 먼저 만들어 둡니다. 경로를 바꾸고 싶으면 `Makefile`과 `srcs/docker-compose.yaml`의 `/home/yeoshin/data`를 함께 바꿉니다.

```bash
sudo mkdir -p /home/yeoshin && sudo chown $USER /home/yeoshin
```

### 4단계. Dockerfile 두 군데 고치기 (2026년 12월 기준 필요)

과제를 낸 뒤 Debian 저장소와 wp-cli가 바뀌어서, 지금 그대로 빌드하면 두 군데에서 막힙니다.

**문제 1. apt-get이 404로 실패합니다.** Debian 11(bullseye) 보안 업데이트 패키지가 `archive.debian.org`로 옮겨졌기 때문입니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/inception/03-fail-apt.png" width="720" alt="apt 404 오류">

세 Dockerfile의 `FROM debian:bullseye` 바로 아래에 저장소 주소를 바꾸는 줄을 넣습니다.

```dockerfile
FROM debian:bullseye
RUN sed -i "s|deb.debian.org/debian-security|archive.debian.org/debian-security|" /etc/apt/sources.list
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/inception/04-patch-apt.png" width="720" alt="apt 저장소 수정">

**문제 2. WordPress 다운로드가 끝나지 않습니다.** 지금의 wp-cli는 한국어판 압축을 풀 때 PHP zip 확장이 필요해서, 없으면 아래 오류를 내고 컨테이너가 계속 재시작합니다.

```text
$ docker logs wordpress
Downloading WordPress 7.1.5 (ko_KR)...
md5 hash verified: 97227c2860c034ca57e9f8e1668c9359
Error: Couldn't extract WordPress archive. Extracting a zip file requires ZipArchive.
```

`srcs/requirements/wordpress/Dockerfile`에 `php7.4-zip`을 설치하는 줄을 더합니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/inception/06-patch-zip.png" width="720" alt="php7.4-zip 추가">

### 5단계. 빌드하고 띄우기

```bash
make
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/inception/07-make.png" width="720" alt="5단계: make">

이미지 세 개를 빌드하고 `Container nginx Started`까지 나오면 됩니다. 첫 실행에서는 WordPress 컨테이너가 한국어판을 내려받아 설치하는 시간이 더 걸립니다.

### 6단계. 컨테이너 상태 확인

```bash
docker ps
docker logs wordpress
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/inception/08-ps.png" width="720" alt="6단계: docker ps">

세 컨테이너가 모두 `Up`이고, 바깥으로 열린 포트는 nginx의 443 하나뿐입니다. WordPress 로그 끝에 설치 완료와 사용자 생성 메시지가 보이면 준비가 끝난 것입니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/inception/09-logs.png" width="720" alt="WordPress 로그">

### 7단계. 브라우저로 접속

`https://yeoshin.42.fr`을 엽니다. 자체 서명 인증서라 처음에 경고가 뜨는데, 고급 설정에서 계속 진행을 누르면 됩니다.

| 첫 화면 | 글 화면 |
|:--:|:--:|
| <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/inception/20-home.png" width="420" alt="WordPress 첫 화면"> | <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/inception/21-post.png" width="420" alt="글 화면"> |

### 8단계. 관리자 로그인

`https://yeoshin.42.fr/wp-login.php`에서 `.env`의 `ADMIN_USER`, `ADMIN_PASSWORD`로 로그인합니다.

| 로그인 | 로그인 후 대시보드 |
|:--:|:--:|
| <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/inception/22-login.png" width="420" alt="로그인"> | <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/inception/23-dashboard.png" width="420" alt="대시보드"> |

글 목록과 사용자 목록에서 시작 스크립트가 만든 기본 글과 일반 사용자(`USER`, 역할 `ROLE`)를 확인할 수 있습니다.

| 글 목록 | 사용자 목록 |
|:--:|:--:|
| <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/inception/24-admin-posts.png" width="420" alt="글 목록"> | <img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/inception/25-admin-users.png" width="420" alt="사용자 목록"> |

### 9단계. HTTPS와 TLS 확인

```bash
curl -kI https://yeoshin.42.fr
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/inception/11-curl.png" width="720" alt="curl 응답">

TLS 1.2와 1.3으로는 연결되고, 1.1은 거절되는지 봅니다. 80번 포트는 열려 있지 않습니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/inception/12-tls.png" width="720" alt="TLS 버전 확인">

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/inception/13-http80.png" width="720" alt="80번 포트">

### 10단계. 데이터가 남는지 확인

```bash
docker volume ls
ls /home/yeoshin/data/wordpress
make clean && make
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/inception/10-volume.png" width="720" alt="볼륨">

`make clean`으로 컨테이너와 이미지를 지우고 다시 올려도, 호스트 폴더에 남은 데이터로 사이트가 그대로 뜹니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/inception/14-restart.png" width="720" alt="다시 올린 뒤">

### 11단계. 정리

```bash
make fclean
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/inception/15-fclean.png" width="720" alt="11단계: make fclean">

컨테이너, 이미지, 볼륨과 `/home/yeoshin/data`까지 모두 지웁니다.

### 자주 나는 문제

| 증상 | 원인과 해결 |
|:--|:--|
| `apt-get` 단계에서 `404 Not Found`, `failed to solve` | 4단계 문제 1. 보안 저장소 주소를 `archive.debian.org`로 바꿉니다. |
| `docker ps`에서 wordpress만 `Restarting`, 브라우저에는 `403 Forbidden` | 4단계 문제 2. `docker logs wordpress`에 `requires ZipArchive`가 보이면 `php7.4-zip`을 설치합니다. WordPress 파일이 없으니 nginx가 403을 돌려줍니다. |
| `mkdir: cannot create directory '/home/yeoshin'` | 3단계처럼 폴더를 먼저 만들고 권한을 줍니다. |
| 브라우저에서 사이트를 찾을 수 없음 | `/etc/hosts`에 도메인을 등록했는지 확인합니다. |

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
