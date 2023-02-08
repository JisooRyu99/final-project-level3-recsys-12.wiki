사용하는 추천모델의 입력과 출력은 모두 아이템입니다.
<br/> 
### **아이템 소모내역이 없는 새로운 유저에겐 어떻게 상품을 추천할 수 있을까요?**
</br>

# 기존 방식
<details>
    <summary>기존 방식</summary><br>
    <p>저희는 새로운 유저에 대한 추론 데이터셋을 다음과 같이 구성했습니다.</p>
    <ul>
        <li>
            오늘의 집의 "집들이" 글을 통해 이미지와 스타일 라벨 수집
        </li><br/>
        <img width="700" alt="스크린샷 2023-02-07 오후 4 04 38" src="https://user-images.githubusercontent.com/111856748/217171937-e0f681e4-670d-4d9c-8452-11f9c7d47a23.png">
        <li>
            스타일 별로 5개의 이미지를 무작위로 선택 (스타일 카테고리 개수 11개 * 무작위 5개 = 55개의 이미지)
        </li>
        <li>
            회원가입 시 55개의 이미지를 유저에게 보여주고, 5개 이상의 취향에 맞는 이미지를 선택
        </li><br/>
        <img width="700" alt="회원가입-기존" src="https://user-images.githubusercontent.com/111856748/217170404-5d5e067e-527c-42bc-8903-4206e563bf00.png">
        <li>
            유저가 고른 이미지에서 사용된 상품 중 소파, 선반처럼 유저의 취향이 반영되어 있는 카테고리의 상품을 유저의 Default 데이터로 활용
        </li><br/>
        <img width="700" alt="스크린샷 2023-02-07 오후 4 09 03" src="https://user-images.githubusercontent.com/111856748/217172761-0c947e14-1dc0-4653-bbd7-95d437c82fec.png">
    </ul>
    <p>만약 55개의 이미지 중 사용자 취향에 맞지 않는 이미지가 보여진다면 어떨까요?</p>
    <h2>유저가 선택에 불만족하여 서비스를 떠나가는 계기가 될 수 있습니다.</h2>
</details>
<details>
    <summary>기존 방식의 문제점</summary><br>
    <p>기존 방식에선 스타일이라는 라벨을 통해 보여지는 이미지를 구분했습니다. 뭐가 문제였을까요?<p><br/>
    <img width="600" alt="스타일별개수" src="https://user-images.githubusercontent.com/111856748/217194439-c2ec0f80-d784-410f-8830-8e7ead9a0642.png">
    <p>스타일 라벨 별 데이터 분포가 고르지 못한것을 볼 수 있습니다. 이러한 불균형을 포함한 데이터를 신뢰하긴 힘들어 보입니다.</p><br/>
    <div>
        <img height="250" alt="내추럴이미지" src="https://user-images.githubusercontent.com/111856748/217195763-138bf3f5-0219-477d-916e-fb93159ea4e5.jpg">
        <img height="250" alt="뜬금없는-이미지들" src="https://user-images.githubusercontent.com/111856748/217196862-2c93515e-f59a-4983-9b01-d2bf15bf3fd1.png">
    </div>
    <p>왼쪽은 내추럴로 분류되어 있는 이미지입니다. 저는 모던이라고 생각하는데.. 어떠신가요?</p>
    <p>스타일은 이처럼 주관적인 생각이 많이 반영됩니다. 스타일 라벨만으로 이미지를 구분하긴 어려워 보입니다.<p>
    <p>오른쪽 사진들을 스타일별로 구분하긴 힘들어 보입니다. 특히 사람이 등장하는 이미지는 인테리어보단 재미있게 짐볼을 타는 귀여운 아이들에 시선이 쏠리네요.</p>
    <br>
    <h2>해결해야 할 문제를 정의하면 다음과 같습니다.</h2><br>
<img width="958" alt="image" src="https://user-images.githubusercontent.com/111856748/217462943-88691449-7e39-4016-8ef8-622921002a71.png">
    <ul>
        <li>사람이 등장하면 시선이 분산됩니다. 필터링을 진행하겠습니다.</li>
        <li>스타일이 아닌 다른 방법으로 이미지를 나누어 봅시다.</li>
    </ul>
</details>
<br/>

# 해결과정
<details>
    <summary>해결 과정 보기</summary><br>
    <h1>1. YOLO 적용기</h1>
    <p>
        욜로 설명
    </p>
    <h1>2. Image Vectorization</h1>
    <p>
        이미지를 스타일 Feature가 아닌 다른 방법으로 분류해야 합니다. 하지만 Target Label도 없고 이미지를 뚜렷히 구분할 수 있는 다른 데이터가 있는 것도 아닙니다. 이러한 문제로 인해 이미지 자체에 담긴 정보를 추출하는 방식을 떠올렸습니다.
    </p><br>
    <h2>Self-supervised learning - Convolutional Auto Encoder</h2>
    <p>Convolutional Auto Encoder는 입력과 출력이 같도록 학습하는 구조입니다. 입력된 이미지는 Encoder  Layer를 통해 잠재공간으로 변환되고, 잠재공간은 다시 Decoder Layer를 통과하며 원본 데이터를 복원하게 됩니다. 추가로 잠재공간 상에 존재하는 이미지를 벡터화 시키기 위해 Flatten, Linear Layer를 추가하여 학습시켜 encoder를 통해 나온 데이터가 조금 더 Dense해 지도록 구성했습니다.</p>
    <p>사용된 모델은 다음과 같습니다.</p>
    <img width="400" alt="CAE" src="https://user-images.githubusercontent.com/111856748/217256368-25ea93f1-f34d-4ffb-8642-0d3fed7af7d7.png"><br>
    <p>
        이렇개 생성된 벡터를 t-SNE를 통해 시각화 한 결과는 다음과 같습니다.
    </p><br>
    <img width="400" alt="스크린샷 2023-02-05 오후 5 30 07" src="https://user-images.githubusercontent.com/111856748/217487507-f44e7112-d9a9-4c58-ab03-05089e2c0d28.png">
    <p>비슷한 무드를 가진 이미지끼리 어느정도는 뭉쳐있는 모습을 볼 수 있습니다. 이렇게 구한 벡터를 어떻게 활용할까요?</p>
    <h2>Algorithm</h2>
    <p>유저 취향을 알아내기 위해 유저의 선택폭을 늘려 줄 필요도 있고, 취향이 어느정도 발견되면 좁혀줄 필요도 있습니다. 저는 마치 포위망처럼 유저의 취향을 알아내려는 시도를 했습니다.</p>
    <img width="400" alt="스크린샷 2023-02-05 오후 5 30 07" src="https://user-images.githubusercontent.com/111856748/217488679-f907c891-5243-4a6a-8833-df9c0764529a.gif">
    <p>1. 초기엔 전체 범위에서 이미지가 보여집니다.</p>
    <p>2. 유저가 이미지를 고르면 이미지의 중심점을 구합니다.</p>
    <p>3. 유저가 고른 이미지의 개수와 반비례하는 Sample 개수 n을 구합니다.</p>
    <p>4. 중심점 기준으로 거리가 n 이하인 이미지 중 보여줄 이미지를 선택합니다.</p>
</details>
<br/>

# 결과

<img width="900" alt="모델적용결과" src="https://user-images.githubusercontent.com/111856748/217203386-793e4613-5eb3-47a3-afa3-801a369b835b.png">