## MPEG-2 TS (Transport Stream)

MPEG-2 TS는 MPEG-2 Part 1, Systems (ISO/IEC 13818-1 또는 ITU-T H.222.0) 비디오,오디오 등의 정보를 저장하거나 전송하기 위한 규격이며 MPEG-2 의 Elementary Stream을 패킷으로 만들때 여러 정보를 같이 포함할 수 있게해주는 컨테이너이다.  

TS packet의 크기는 188 바이트로 항상 고정되어 있고 더 큰 데이터는 쪼개지게 된다. 

 TS에서 말하는 프로그램이란?

- Elementary Stream의 집합으로 비디오와 오디오가 포함된 각 채널을 의미한다.



Payload

| 페이로드 데이터                    | 설명                                                         |
| ---------------------------------- | ------------------------------------------------------------ |
| Packetized Elementary Stream (PES) | 네트워크 전송을 위한 패킷의 크기로 나누어진 Elementary Stream이다. 분할된 첫 조각을 포함하는 패킷에는 PES 헤더라는 정보가 포함되어 전송되며 이후에는 분할된 데이터만 포함된다. |
| Program Association Table (PAT)    | 프로그램의 번호와 Program Map Table을 담고 있는 패킷의 Packet Identifier(PID) 간의 연결 관계를 담고 있다. |
| Program Map Table (PMT)            | 프로그램의 Elementary Stream을 담은 패킷에 대한 연결 정보를 담고 있다. |
| Conditional Access Table (CAT)     | 허가된 사용자만 해당 프로그램을 재생할 수 있게 하는 정보를 담고 있다. Scrambling을 사용할 경우 반드시 있어야 한다. |
| Network Information Table (NIT)    | 반드시 구현해야 하는 사항은 아니고, 내용 역시 사용자 임의대로 구성할 수 있다. |

PAT -> PMT -> PES(elementary stream)

위와 같은 관계이다.

### TS Packet Header

| 8 bits | 1 bit | 1 bit | 1 bit    | 13 bits | 2 bits | 2 bits | 4 bits    | AF   | Payload |
| ------ | ----- | ----- | -------- | ------- | ------ | ------ | --------- | ---- | ------- |
| sync   | Error | PUSI  | priority | PID     | TSC    | AF con | Con Count |      |         |


### TS PES Header

| 24 bits           | 8bits     | 16bits     | optinal PES Header | stuffing bytes | Data |
| ----------------- | --------- | ---------- | ------------------ | -------------- | ---- |
| Packet start code | stream ID | PES length | Length >= 3        | 0xff           |      |


Packet code 는 0x000001 이며 스트림의 시작부를 알리는 용도이다. 

Stream id 는 해당 ES 가 비디오인지 오디오인지를 알려준다. 

PES length는 해당 PES의 길이를 의미한다.

이후 선택적으로 옵셔널 필드가 올 수 있는데 내부에는 PTS와 DTS에 관한 정보가 있으므로 꼭 parsing을 해주어야 한다.

이 헤더 뒤로 실제 오디오나 비디오 데이터가 들어오게 된다.



<img src = "https://user-images.githubusercontent.com/34180216/57904780-2fea3980-78af-11e9-885b-8f5e7848f9fd.png">



자연스러운 재생을 위해서는 각 TS 파일이 I frame을 포함해야 한다. 관련 미디어 규격은 애플문서를 참고하면된다. 

재생 분량은 애플에서는 10초로 권고하고 있으며 이 분량이 짧아지면 추가적인 네트워킹이 많이 일어나게 되고 데이터 크기도 커지게된다 그러나 분량이 길어지면 재생중인 데이터와 앞으로 재생할 데이터사이의 간격이 커지므로 뒤늦게 재생이 가능하다. 


※ PTS 계산 방법
 
21 4D 41 15 D9
= 00100001 01000001 01000001 00010101 11011001
= 0010 000 1 010000010100000 1 000101011101100 1

  0010 : PTS 정보만 포함함을 의미
  000  : 부호 비트 (양수)
  1 : 마커 비트
  010000010100000 : PTS 상위 비트
  1 : 마커 비트
  000101011101100 : PTS 하위 비트
  1 : 마커 비트
 
∴ PTS = 010000010100000000101011101100(2) = 273681132

참고: 
https://behonestar.tistory.com/160

http://www.ktword.co.kr/abbr_view.php?id=716&m_temp1=3504&nav=2

https://github.com/guozhaohui/TSParser/blob/master/TSParser.py

http://www.img.lx.it.pt/~fp/cav/Additional_material/MPEG2_overview.pdf
 

