# 그리퍼 설정표

| 항목                    | 값                    | 비고         |
| --------------------- | -------------------- | ---------- |
| 관리 주소                 | http://192.168.1.1   | 브라우저 접속    |
| 모델·펌웨어                |                      | 비밀번호 제외 캡처 |
| Initialize(캘리브레이션) 완료 | Y/N                  |            |
| 최소/최대 스트로크            |                      |            |
| 파지 속도                 |                      |            |
| 단단한 블록 파지력            |                      |            |
| 종이컵 파지력               | 15~20% (예시)          | 변형 없음 확인   |
| 연동 방식                 | DI/DO · 필드버스 · 별도 통신 |            |







#Gripper Program



CUP_Grip

#0 : Grasp

Input -> DI : 10, Output ->     RG2-0 Width 80mm, 10N, DO: 10

#1 : Release

Input -> DI : 01, Output ->     RG2-0 Width 100mm, 10N, DO: 01



Block Grip

#0 : Grasp

Input -> DI : 10 & RG2-0 Width >=40 mm, Output -> RG2-0 Width 80mm, 15N, DO: 10

#1 : Release

Input -> DI : 01 & RG2-0 Width <=40 mm, Output -> RG2-0 Width 100mm, 15N, DO: 01



Bit : 0 /1, 2가지, off / on 

00 : Release

01 : Cup Grasp

10 : Block Grasp

11 : Board Marker Grasp 





#Grip_All

#0 -> 00 : Release

- Input -> DI : 00, Output -> RG2-0 Width 100mm, 10N, DO: 00

#1 -> 01 : Cup Grasp

- Input -> DI : 01, Output -> RG2-0 Width 80mm, 10N, DO: 01

#2 -> 10 : Block Grasp

- Input -> DI : 10, Output -> RG2-0 Width 32mm, 15N, DO: 10

#3 -> 11 : Board Marker Grasp

- Input -> DI : 11, Output -> RG2-0 Width 20mm, 20N, DO: 11
  
  

~~ tild 

` back tic 



```python
exit()
```


