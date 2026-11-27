<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/7b09f970-9221-4fd3-ba45-8f7ae7e52a4f" />


# Docker 6장 1교시 — Docker Network · DNS · 컨테이너 통신

## 1. Docker Network란?

Docker 컨테이너 간 통신과 외부 네트워크 연결을 관리하는 기능이다.

### Docker Network 종류

| 종류 | 특징 |
|---|---|
| **Bridge** | 컨테이너에 분리된 네트워크 환경 제공 |
| **Host** | 호스트의 네트워크를 직접 공유 |
| **None** | 외부 네트워크 연결 비활성화 |

- **Default Bridge:** Docker가 기본 생성하며 컨테이너 이름 기반 DNS를 기본 제공하지 않음
- **User-defined Bridge:** 사용자가 직접 생성하며 컨테이너 이름 기반 DNS 지원

## 2. Docker DNS

같은 User-defined Bridge 네트워크에 연결된 컨테이너끼리 **컨테이너 이름으로 통신**할 수 있도록 이름을 IP 주소로 변환하는 기능이다.

```text
WEB 컨테이너 (movie-web)
         |
         | http://movie-api:8080
         v
Docker DNS (movie-api → IP 주소)
         |
         v
WAS 컨테이너 (movie-api)
         |
         | movie-db:3306
         v
DB 컨테이너 (movie-db)
```

**핵심 개념**
- `localhost`: 컨테이너 내부에서는 기본적으로 자기 자신
- `movie-api`: 같은 사용자 정의 네트워크의 API 컨테이너 이름
- `movie-db`: 같은 사용자 정의 네트워크의 DB 컨테이너 이름
- 컨테이너 IP가 변경될 수 있으므로 IP 직접 지정보다 이름 기반 통신 권장

## 3. Docker 포트 매핑

```bash
docker run -d -p 127.0.0.1:18097:80 nginx:alpine
```

| 항목 | 의미 |
|---|---|
| `-p` | 호스트 포트와 컨테이너 포트 연결 |
| `127.0.0.1` | 호스트 로컬 접속 주소 |
| `18097` | 호스트 포트 |
| `80` | 컨테이너 내부 포트 |

- **`EXPOSE 80`:** 이미지에서 사용하는 포트를 명시하며 실제 외부 포트 공개는 하지 않음
- **`-p`:** 호스트에서 컨테이너로 접속할 수 있도록 포트를 게시
- 같은 User-defined Bridge의 컨테이너끼리는 일반적으로 `-p` 없이 내부 포트로 통신 가능

## 4. 핵심 명령어

```bash
# 네트워크 목록
sudo docker network ls

# 사용자 정의 Bridge 생성
sudo docker network create --driver bridge movie-net

# 네트워크 상세 정보
sudo docker network inspect movie-net

# 네트워크를 지정하여 컨테이너 실행
sudo docker run -d \
  --name movie-web \
  --network movie-net \
  -p 127.0.0.1:18097:80 \
  nginx:alpine

# 같은 네트워크에서 DNS 통신 확인
sudo docker run --rm \
  --network movie-net \
  busybox:1.37 \
  wget -qO- http://movie-web:80

# 네트워크 연결 추가
sudo docker network connect movie-net 컨테이너명

# 네트워크 삭제 (연결된 컨테이너 정리 후)
sudo docker network rm movie-net
```

## 5. 핵심 요약

1. **Bridge:** 컨테이너에 독립적인 네트워크 제공
2. **User-defined Bridge:** 컨테이너 이름 기반 Docker DNS 지원
3. **Docker DNS:** 컨테이너 이름을 IP 주소로 변환
4. **localhost:** 컨테이너 내부에서는 자기 자신
5. **`-p`:** 호스트와 컨테이너 사이의 포트 매핑
6. **`EXPOSE`:** 사용할 포트를 명시하는 설정

---

**학습 결과:** 6장 1교시 개념 학습 완료 / 객관식 7·8문제 정답 (87.5%)

**다음 학습:** 6장 2교시 — Docker Volume · Bind Mount · 데이터 영속성 · 백업
