# :computer: Cold Start 문제 개선
>사용하는 추천모델의 입력과 출력은 모두 아이템입니다.<br/> 아이템 소모내역이 없는 새로운 유저에겐 어떻게 상품을 추천할 수 있을까요?

<h1>기존 방식</h1>
저희는 새로운 유저에 대한 추론 데이터셋을 다음과 같이 구성했습니다.

<ul id="explain_origin">
  <li>오늘의 집의 "집들이" 글을 통해 이미지와 스타일 라벨 수집</li>
  <li>스타일 별로 5개의 이미지를 무작위로 선택</li>
  <li>스타일 카테고리 개수 11개 * 무작위 5개 = 55개의 이미지</li>
  <li>회원가입 시 55개의 이미지를 유저에게 보여주고, 5개 이상의 취향에 맞는 이미지를 선택</li>
  <li>유저가 고른 이미지에서 등장한 상품 중 소파, 선반처럼 유저의 취향이 반영되어 있는 상품에 대해서 유저의 Default 데이터로 활용</li>
</ul>

<p>
  <img width="600" alt="오늘의집-스타일" src="https://user-images.githubusercontent.com/111856748/217171937-e0f681e4-670d-4d9c-8452-11f9c7d47a23.png">
  <em><br/>데이터 수집</em>
</p>

<p>
  <img width="600" alt="회원가입-기존" src="https://user-images.githubusercontent.com/111856748/217170404-5d5e067e-527c-42bc-8903-4206e563bf00.png">
  <em><br/>회원가입-기존</em>
</p>

<p>
  <img width="600" alt="데이터셋-구성" src="https://user-images.githubusercontent.com/111856748/217172761-0c947e14-1dc0-4653-bbd7-95d437c82fec.png">
  <em><br/>추론 데이터셋 구성</em>
</p>

<br/>
기존 방식과 발생한 문제에 대해서 여기에 기술

- [기존 방식](https://github.com/boostcampaitech4lv23recsys2/final-project-level3-recsys-12/wiki/프로젝트-소개/Cold-start-문제-개선/기존-방식)
- [모델 소개 - Convolutional AutoEncoder](https://github.com/boostcampaitech4lv23recsys2/final-project-level3-recsys-12/wiki/프로젝트-소개/Cold-start-문제-개선/모델-소개-CAE)
- [취향 저격 알고리즘](https://github.com/boostcampaitech4lv23recsys2/final-project-level3-recsys-12/wiki/프로젝트-소개/Cold-start-문제-개선/Algorithm)
- [모델 적용 결과](https://github.com/boostcampaitech4lv23recsys2/final-project-level3-recsys-12/wiki/프로젝트-소개/Cold-start-문제-개선/결과)



