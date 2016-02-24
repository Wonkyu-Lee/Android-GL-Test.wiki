# Android-GL-Test

### 하고 싶은 것들

* 하나의 EGLContext로 여러 개의 EGLSurface에 rendering
 * Renderer thread에서 GL rendering을 담당
 * EGLSurface를 다른 thread에서 만들고 Renderer thread에 drawing 요청
 * Background에서 GL로 drawing 하기

* On-screen rendering
 * TextureView에 GL rendering
 * SurfaceTexture가 available해지면, 

* Off-screen rendering

```java
int getString() {
    return 1;
}
```