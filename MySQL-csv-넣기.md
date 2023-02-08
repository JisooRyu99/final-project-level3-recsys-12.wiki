# MySQL csv 넣기
```sql
LOAD DATA LOCAL INFILE "FILE_PATH" INTO TABLE DBNAME.TABLE_NAME FIELDS TERMINATED BY ",";
```

## 오류 발생

ERROR 3948 (42000): Loading local data is disabled; this must be enabled on both the client and server sides

```sql
mysql> show global variables like 'local_infile';
```

<img src = "https://user-images.githubusercontent.com/90206705/217549014-acf0b795-2d42-47e5-907e-143e475592dc.png" width=40% height=20%)>

```sql
mysql> set global local_infile=true;
```

이걸 입력하면 OFF 가  ON으로 바뀐다.

<img src = "https://user-images.githubusercontent.com/90206705/217549194-f3d1fb92-2dc4-44ad-a095-0ea0b02a3345.png" width=40% height=20%>

ON으로 바뀐 것을 확인 했으면 exit한 후 다시 접속해준다.

그 후 실행 방법처럼 다시한번 시도하면 된다.
