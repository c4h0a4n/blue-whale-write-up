1. 보코가 도커 파일을 만들었는데 파일 안에있는 flage 파일을 실수로 삭제해버림
2. vm터미널에서 docker pull dreamhackofficial/blue-whale:1 을 통해서 도커 이미지를 다운로드
3.  dive 다운로드------생략
4.  dive dreamhackofficial/blue-whale:1으로 도커 이미지 레이어를 분석
5.  레이어 안에서 rm -r에 의해 삭제된 레이어를 확인
6.  확인 후 그 레이어에있는 etc 들어가기
7.  플레그 발견
8.  
