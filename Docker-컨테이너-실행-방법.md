## compose 파일에 정의된 도커 컨테이너 생성 및 실행 방법

1. `docker-compose.yml` 파일이 위치한 디렉토리에서 아래의 명령어를 수행합니다

```bash
docker-compose -f docker-compose.yml up -d
```

2. 실행중인 컨테이너를 대상으로 bash 쉘 접속
```bash
docker exec -it {접속할 컨테이너명}
docker exec -it picketing_database bash
```

3. mysql 접속하여 생성된 database, 테이블 확인
```bash
mysql -u picketing_admin -p
```

4. 또는 `Sequel Pro`나 `MySQL Workbench`로 접속하여 생성된 db, table 확인