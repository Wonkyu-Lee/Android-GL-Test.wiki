# Android-GL-Test


### 필요한 기능
* On-screen rendering과 동시에 encoding
  * EGLConfig에서 EGL_RECORDING_ANDROID를 1로 설정하면 eglSwapBuffers()에서 encoder에 프레임을 바로 feed 가능
* Off-screen encoding 중에 앱이 background로 내려가도 문제없이 완료
* On-screen rendering과 동시에 Off-screen encoding (정말 필요할까?)


### 해결 방법
* 


### 하고 싶은 것들
* 하나의 EGLContext로 여러 개의 EGLSurface에 rendering
  * 목적 - GL resource들을 한 번만 로딩해서 쓰기 위해
  * Renderer thread에서 GL rendering을 담당
  * 다른 thread에서 만든 EGLSurface에 대한 drawing 요청을 Renderer thread가 queue로 받아서 처리
  * RFL의 singleton 객체를 여러 thread에서 사용하면 동기화 문제 발생. ex) Matrix manager

* On-screen rendering
 * TextureView에 GL rendering
 * SurfaceTexture가 available해지면, 

* Off-screen rendering

```java
int getString() {
    return 1;
}
```