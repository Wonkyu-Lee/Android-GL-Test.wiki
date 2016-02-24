# Android-GL-Test


### 필요한 기능
* On-screen rendering과 동시에 encoding
* Off-screen encoding 중에 앱이 background로 내려가도 문제없이 완료
* On-screen rendering과 동시에 Off-screen encoding (정말 필요할까?)


### Idea
* 리소스 중복 로딩을 막기 위해 EGLContext 하나로 EGLSurface 여러 개를 rendering
* EGLContext에 대한 동기화 문제를 해결하기 위해 Render thread가 전체 drawing을 담당
  * RFL의 singleton 객체를 여러 thread에서 사용하면 발생하는 문제도 피할 수 있음
* EGLSurface들은 필요에 따라 다른 thread에서 만들어지므로 Render thread에 queue로 rendering 요청
  * Encoder의 input surface
  * TextureView가 제공하는 기본 surface


## 해결할 문제
* EGLContext를 view 밖 어디에 둘지
* EGLContext를 앱이 실행되는 동안 persistent하게 유지 가능할지
* GL resource 관리
  * GL activity가 stop될 때, GL resource들을 해제 시켜주는게 보통인데, 
    EGLContext를 공유하면서 background에서 돌아가는 encoder 때문에 GL resource 해제 타이밍이 애매해짐

* EGLContext의 초기화, validation, 
* Native surface는 view에서 life-cycle callback을 제공해줌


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