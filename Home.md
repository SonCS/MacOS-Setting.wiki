# MacOS Setting

## 전원
### 잠자기모드에서 대기모드으로 진입시간 늦추기
* 설정 확인 명령어 
```
# pmset -g |grep standbydelay

$ pmset -g | grep standbydelay
 standbydelay         43200
```
* 설정 값 변경
```
# sudo pmset -a standbydelay `원하는시간(밀리초)`

$ sudo pmset -a standbydelay 43200
Passwoad: `사용자 비밀번호 입력`
Warning: Idle sleep timings for "Battery Power" may not behave as expected.
- Disk sleep should be non-zero whenever system sleep is non-zero.
```

