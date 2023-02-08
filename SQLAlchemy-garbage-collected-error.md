# fetchall() 인덱스 오류

`IndexError: list index out of range`

backend를 실행을 한 후, index 오류가 발생하는 이슈가 발생했습니다. list를 벗어나지 않는데, 처음 실행할 때 한번씩 index 오류가 발생했습니다.<br>
찾아본 결과 fetchall()에서 자동으로 garbage-collector가 실행되어 오류난 것으로 판단했습니다.

🗑️ :해결 방안 : print(list)를 통해 garbage를 정리해줬습니다.


