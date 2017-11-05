### [17/11/05] FRCNN 두번 실행 시 강제 종료 되는 에러 해결
-같은증상 깃헙 이슈보드: [HERE](https://github.com/BVLC/caffe/issues/1917)

- 위 링크의 해결법대로 따라했지만 새로운 에러가 뜨는 결과가 반복되어 다르게 해결함. 결국 library의 충돌 때문에 일어나는 현상이라 판단되어 Makefile.config의 USE_PKG_CONFIG := 1 옵션을 uncomment 하고 caffe 새로 빌드한뒤 실행하니 에러가 사라짐. 왜 그런진 잘 모르겠음.. opencv library랑 충돌 일어나는 것 같아서 그냥 opencv library path와 관련있는 옵션을 활성화 했을 뿐... 
