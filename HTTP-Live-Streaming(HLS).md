### m3u 포맷

멀티미디어 파일의 재생목록을 나타내는 포맷이며 파일을 재생하기 전에는 해당 파일의 정보를 알 수 없다는 특징이 있다.

### m3u 확장포맷 (m3u8)

UTF-8 문자를 사용할 수 있으며 파일에 대한 메타데이터를 제공할 수 있다.

```
#EXTM3U
#EXT-X-STREAM-INF:PROGRAM-ID=1, BANDWIDTH=20>0000 
gear1/prog_index.m3u8
#EXT-X-STREAM-INF:PROGRAM-ID=1, BANDWIDTH=311111
gear2/prog_index.m3u8
#EXT-X-STREAM-INF:PROGRAM-ID=1, BANDWIDTH=484444
gear3/prog_index.m3u8
#EXT-X-STREAM-INF:PROGRAM-ID=1, BANDWIDTH=737777
gear4/prog_index.m3u8

( apple에서 제공하는 테스트 URL ) 
```



### m3u8 규칙

- 첫 줄은 #EXTM3U 로 시작한다.
- 모든 m3u8 포맷의 지시어는 맨 앞을 #EXT로 시작한다.



| 지시어                | 형식                                        | 역할                                                         |
| --------------------- | ------------------------------------------- | ------------------------------------------------------------ |
| #EXTM3U               | #EXTM3U                                     | 파일의 가장 첫 줄에 명시하여 파일이 m3u8 포맷임을 명시한다.  |
| #EXTINF               | #EXTINF: <재생 시간:초>,<제목>              | 이 지시어의 다음에 명시된 콘텐츠의 재생 시간과 제목을 명시한다. |
| #EXT-X-TARGETDURATION | #EXT-X-TARGETDURATION: <시간: 초>           | 파일 목록에 나열된 각 파일의 최대 재생 시간을 명시한다.      |
| #EXT-X-ENDLIST        | #EXT-X-ENDLIST                              | 플레이 리스트에서 재생할 콘텐츠가 더 이상 없음을 의미한다. 이 지시어가 표시된 줄 이후의 콘텐츠는 무시한다. |
| #EXT-X-DISCONTINUITY  | #EXT-X-DISCONTINUITY                        | 이 지시어가 표지된 줄을 기준으로 이전 줄과 이후 줄에서 재생하는 콘텐츠의 정보가 변경되었음을 표시한다. 예를 들어 이전 콘텐츠와 이후 콘텐츠의 파일 포맷, 파일이 갖고 있는 미디어 트랙의 개수, 인코딩 정보, 재생 시간 정보 등이 변경되면 이 지시어를 플레이리스트에서 정보가 바뀌는 파일 사이에 명시하여 플레이어가 새로운 정보를 사용해야 하는 시점을 알려 준다.. |
| #EXT-X-MEDIA-SEQUENCE | #EXT-X-MEDIA-SEQUENCE: <첫 파일의 일련번호> | 제일 먼저 플레이해야하는 파일의 일련번호를 명시한다. 예를 들어 그림 1의 경우와 같이 0,1,2의 파일이 있을 경우 이 지시어의 값은 0이 된다. 이 지시어가 포함되지 않은 경우 첫 분할 파일의 일련 번호는 0으로 간주한다. |
| #EXT-X-KEY            | #EXT-X-KEY: <암호화 방법>[, <key>]          | 암호화된 파일을 해독하는 키 값을 명시한다. HTTP Live Streaming에서는 재생 시간에 따라 분할된 각 파일을 암호화하여 전송할 수 있다. 암호화된 파일을 해독할 때 필요한 키 값을 플레이어에게 알려 주기 위해 사용한다. |
| #EXT-X-STREAM-INF     | #EXT-X-STREAM-INF                           | 이 지시어 다음 줄의 콘텐츠에 대한 정보를 제공한다. #EXTINF는 재생 시간에 대한 정보만 제공하고, #EXT-X-STREAM-INF는 다음과 같은 정보를 제공한다. BANDWIDTH: 10진수로 표시한 bps 값PROGRAM-ID: 플레이 리스트 파일에 있는 콘텐츠가 갖는 고유 값CODEC: 해당 콘텐츠에 적용된 코텍(codec) 정보RESOLUTION: 해상도 |





## Adaptive Bitrate Streaming

스트리밍은 네트워킹을 사용하여 데이터를 가져오거나 전송하는 것이기 때문에 네트워크의 영향을 많이 받게된다. 네트워크 속도에 따라서 사용자가 끊김 현상을 겪어서 불편함을 느낄 수 있는 것이다. 이러한 경우를 방지하기 위해서 유동적으로 bitRate를 조정할 수 있는 adaptive Bitrate Streaming 을 제공하고 있다. 

쉽게말해서 다양한 화질의 TS파일을 미리 준비해 놓아 비트레이트에 따라서 다른 파일을 제공하는 것이다.








