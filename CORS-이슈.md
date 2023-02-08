> front와 back 사이에 요청을 주고 받으려면 사이트간 HTTP 요청을 허용해야한다.<br/>
해주지 않았을 경우 아래와 같은 오류가 나타난다.
<p align="center"><img src="https://user-images.githubusercontent.com/90206705/217190275-9e39161c-7a78-468d-9e4e-454b0c962ba2.png"></p>


# Cross-Origin Resource Sharing (CORS)

`CORS`란 추가 HTTP 헤더를 사용하여, 한 출처에서 실행 중인 웹 애플리케이션이 다른 출처의 선택한 자원에 접근할 수 있는 권한을 부여하도록 브라우저에 알려주는 체제 (출처 : MOZILLA)

### SOP (Same Origin Policy)
다른 출처의 리소스를 사용하는 것에 제한 하는 보안 방식
- 하나의 출처(Origin)에서 로드된 자원(문서나 스크립트)이 호스트나 프로토콜, 포트번호가 일치하지 않는 자원과 상호작용 하지 못하도록 요청 발생을 제한하고, 동일 출처(Same Origin)에서만 접근이 가능한 정책

### CORS 정책
![CORS 정책](https://user-images.githubusercontent.com/90206705/217184193-414b605b-fae5-49a4-8e79-5e08ca89a550.jpeg)
- CORS라는 방어막이 존재하기 때문에 안전하게 리소스를 가져올 수 있음

### FastAPI에서 CORS 제어

- FastAPI에서 `CORSMiddleware`라는 모듈을 통해 CORS를 제어할 수 있다.<br/>

1. `CORSMiddleware`를 import 해준다.
```python
from fastapi.middleware.cors import CORSMiddleware
```

2. Resource 요청을 허용할 Origin을 적어준다.
```python
origins = [
    "http://localhost:8080",
]
```
3. middleware를 등록한다.
```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=origins,
    allow_credentials=True,  # cross-origin request에서 cookie를 포함할 것인지 (default=False)
    allow_methods=["*"],     # cross-origin request에서 허용할 method들을 나타냄. (default=['GET']
    allow_headers=["*"],     # cross-origin request에서 허용할 HTTP Header 목록
)
```
