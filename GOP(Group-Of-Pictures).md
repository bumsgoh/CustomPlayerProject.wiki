GOP 는 아래와 같은 picture type을 갖는다

- I Picture 또는 I Frame: 다른 picture type과 독립적으로 코딩되며 각 GOP의 시작부를 나타낸다.(즉 I Frame은 해석하기위해 추가적인 작업이 필요하지 않은 독립적인 하나의 picture 이다.)
- P Picture 또는 P Frame ( predictive coded picture) 은 이전 디코드된 Frame 와의 *motion compensated 차이 정보를 포함한다. 이전 디자인에서는 (MPEG-1/ MPEG-2(H.262)/ H.263 등 ) 각 P Frame은 하나의 Frame 만을 참조할 수 있다. 그리고 그 Frame 무조건 P Frame 앞에 와야하고 display , decode 순서로 I, P Frame 이어야 한다. 이 제약은 새로운 MPEG-4 / HEVC에서는 적용되지 않았다.
- B Picture 또는 B Frame (bipredictive coded picture)은이전 디코드된 Frame 와의 *motion compensated 차이 정보를 포함한다. I/ P Frame 정보를 보충해주는 역할을 한다.

<img width="329" alt="스크린샷 2019-05-18 오후 3 47 57" src="https://user-images.githubusercontent.com/34180216/57966380-fb987b00-798b-11e9-8ab1-d859d1566c1f.png">

I Frame은 완전한 이미지 1개를 가지고 있으며 다른 추가정보를 요구하지 않는다. 보통 인코더는I Frame을 랜덤 액세스 포인트로 사용하게 된다. 그러니까 비디오 스트림이 I Frame을 많이 포함할 수록 편집을 할 수 있는 부분이 많아지지만 용량이 커지고 I Frame을 줄일수록 반대의 상황이 된다.