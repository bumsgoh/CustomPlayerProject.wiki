
H.264 는 아주 복잡하고 코덱과 세팅을 다루는 일은 어렵다. 한발짝 더 다가가기 위해 두 가지 파라미터 Level and Profile를 배워본다.

# “Profile”은 무엇인가 ?

H.264 supports some encoding profiles (Baseline, Main, High, High10, Extended). These profiles represent a sub-set of the encoding techniques available in H.264. This is usefull to target decoders with very different decoding capabilities (memory and processing power in primis).

H.264는 인코딩시 profile이라는 것을 지원하는데 (Baseline, Main, High, High10, Extended와 같은 종류가 있다) 이 profile들은 H.264 sub-set 의 가능한 인코딩 기술을 표시한것이다. 이로써 특정 디코더를 정하는데에 도움을 주게된다.

- 먼저 baseline은 단 한가지의 기술의 sub-set을 지원하는데 그렇기 때문에 심플하다. 더 적은 코드와 파워를 요구하며 그렇기에 모바일이나 파워가 적은 장비에서 유용하다.

- main profile은 대부분의 인코딩 기술을 지원하는데 이것은 baseline 보다 디코딩시 더많은 코드와 메모리, 파워를 요구하게된다. 보통 셋톱박스 같은 곳에서 쓰인다. 

- High profile은 가상적으로 모든 H.264 인코딩 기술을 지원하며 HD, Full HD, 블루레이 같은 것을 위해 설계되었고 보통 소프트웨어 디코더에서도 지원이 된다. 

그럼 어떤 profile이 좋은것일까? 어떤 장비를 사용하는지에 따라서 맞추어야 하는것이지 어떤게 좋다 라고 할 수는 없다.


# “Level”이란 무엇인가 ?

profile은 코드의 복잡도와 파워에 관한 문제였다면 level은 bandwidth, resolution 에 관한 문제이다. 간단하게 낮은 level은 낮은 resolution, 낮은 max bitrate를 의미하며 프레임에 대한 적은 메모리 레퍼런스 저장을 의미한다.



ref: https://sonnati.wordpress.com/2008/10/25/a-primer-to-h-264-levels-and-profiles