# Cross-Origin Resource Sharing (CORS)

`CORS`란 추가 HTTP 헤더를 사용하여, 한 출처에서 실행 중인 웹 애플리케이션이 다른 출처의 선택한 자원에 접근할 수 있는 권한을 부여하도록 브라우저에 알려주는 체제 (출처 : MOZILLA)

### SOP (Same Origin Policy)
다른 출처의 리소스를 사용하는 것에 제한 하는 보안 방식
### CORS 정책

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
