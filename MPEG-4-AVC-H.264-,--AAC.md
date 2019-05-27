![](https://user-images.githubusercontent.com/34180216/56627285-1a06a180-6680-11e9-8ed0-08879276c980.png)

- ftyp (file type box) 파일 호환성에 관한 데이터

- moov (movie box) 미디어에 관한 모든 메타 데이터가 저장됨

  - mvhd (movie header box) 무비 헤더 박스

    - iods 오브젝트 디스크립터 IOD
    - trak (track header box)  무비 트랙을 정의하는 박스
      - tkhd (track header) 트랙 헤더
      - tref (track reference) 트랙 메타데이터

    - mdia (media) 미디어 시작부

      - mdhd (media header) 미디어 헤더

      - hdlr (handler) 미디어 타입에 관한 내용

      - minf (media information) 미디어 정보, 샘플을 위한 정보 저장

        - vmhd (media information header) 미디어 타입에 관한 정보 저장
        - dinf (data information) 데이터 정보, 샘플데이터 위치를 위한 정보 저장
          - dref (data reference) 파일내 존재 여부와 파일명

        - stbl (sample table) 샘플 테이블
          - stts (time to sample) 샘플 시간정보
          - stsd (sample description) 샘플 디코딩 정보
            - esds (ES description) h263 es descriptor
            - avcC(AVC Configuration box) 

    - trak

    - trak

    - ...

