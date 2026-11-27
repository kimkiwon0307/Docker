<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/a7314486-3d1e-45db-8cce-fa8da6200915" />


# Docker 6장 2교시 — Volume · Bind Mount · 데이터 영속성 · 백업

## 1. Docker 데이터 영속성이란?

컨테이너를 삭제하거나 재생성해도 **데이터가 유지되도록 별도의 저장소에 보관하는 것**이다.

- **Writable Layer:** 컨테이너의 쓰기 가능 계층으로, 컨테이너 삭제 시 함께 삭제됨
- **Volume:** 컨테이너와 별도로 데이터를 저장하여 재사용 가능
- **데이터 영속성(Persistence):** 컨테이너의 생명주기와 데이터 저장을 분리

## 2. Volume과 Bind Mount 차이

| 구분 | Volume | Bind Mount |
|---|---|---|
| 개념 | Docker가 관리하는 저장소 | 호스트의 파일·디렉터리 연결 |
| 저장 위치 | Docker 관리 영역 | 사용자가 지정한 호스트 경로 |
| 대표 용도 | MySQL 데이터 저장 | 설정 파일·소스코드 공유 |
| 데이터 유지 | Named Volume은 컨테이너 삭제 후에도 기본 유지 | 호스트 파일 유지 |

### 주요 옵션

| 옵션 | 의미 |
|---|---|
| `-v` | 저장소를 컨테이너에 연결 |
| `--mount` | type·source·target을 명시해 연결 |
| `:ro` / `readonly` | 읽기 전용 설정 |
| `--rm` | 컨테이너 종료 시 자동 삭제 |

## 3. Docker 데이터 저장 구조

```text
[MySQL 컨테이너]
      |
      | /var/lib/mysql
      v
[Docker Named Volume]
      |
      v
컨테이너 삭제·재생성 후에도
동일 Volume을 연결하면 데이터 재사용 가능
```

## 4. 핵심 명령어

### Volume 관리

```bash
# Volume 목록 확인
sudo docker volume ls

# Named Volume 생성
sudo docker volume create movie-db-data

# Volume 상세 정보 확인
sudo docker volume inspect movie-db-data

# Volume 연결 및 데이터 저장
sudo docker run --rm \
  -v movie-db-data:/data \
  busybox:1.37 \
  sh -c 'echo "Hello Docker" > /data/test.txt'

# 새 컨테이너에서 데이터 확인
sudo docker run --rm \
  -v movie-db-data:/data \
  busybox:1.37 \
  cat /data/test.txt
```

### Bind Mount

```bash
# 호스트 디렉터리를 읽기 전용으로 연결
sudo docker run --rm \
  -v "$(pwd)/config:/app/config:ro" \
  busybox:1.37 \
  ls /app/config
```

### Volume 백업·복원

```bash
# 백업 디렉터리 생성
mkdir -p backup

# Volume 백업
sudo docker run --rm \
  -v movie-db-data:/data:ro \
  -v "$(pwd)/backup:/backup" \
  busybox:1.37 \
  tar -czf /backup/movie-backup.tar.gz -C /data .

# 복원 대상 Volume 생성
sudo docker volume create movie-restored-data

# Volume 복원
sudo docker run --rm \
  -v movie-restored-data:/data \
  -v "$(pwd)/backup:/backup:ro" \
  busybox:1.37 \
  tar -xzf /backup/movie-backup.tar.gz -C /data
```

※ 위 백업 방식은 일반 파일 실습용이다. 실제 실행 중인 MySQL은 `mysqldump` 등 데이터 일관성을 고려한 백업 방식이 필요하다.

## 5. Volume과 Backup 차이

- **Volume:** 컨테이너를 삭제해도 데이터를 유지하기 위한 저장소
- **Backup:** 데이터 손상·실수·삭제에 대비한 별도 복구 사본

Volume이 있다고 백업이 불필요한 것은 아니다.

## 6. AWS 프로젝트 적용

- **로컬 Docker:** Named Volume으로 MySQL 데이터 저장
- **AWS ECS Fargate:** 애플리케이션 컨테이너 실행
- **Amazon RDS MySQL:** 영화 예약 데이터 영구 저장
- **Amazon S3:** 필요한 백업 파일·객체 저장

## 7. 핵심 요약

1. **Writable Layer:** 컨테이너 삭제 시 해당 계층의 데이터 삭제
2. **Named Volume:** 컨테이너와 독립적으로 데이터 저장·재사용
3. **Bind Mount:** 호스트 경로를 컨테이너에 연결
4. **`-v` / `--mount`:** 데이터 저장소 연결
5. **`:ro`:** 읽기 전용 마운트
6. **Backup:** 데이터 손상·삭제에 대비한 복구 사본 확보

---

**학습 결과:** 6장 2교시 개념 학습 완료 / 객관식 8문제 중 8문제 정답 (100%)

**전체 진도:** Docker 1~6장, 10/15교시 개념 학습 완료

**다음 학습:** 7장 1교시 — AWS Docker 포트폴리오 프로젝트 설계 및 구축 시작
