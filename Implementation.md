## 구현할 것
- [ ] EglHelper
- [ ] EglWrapper
- [ ] GlServer
- [ ] GlView
- [ ] GlEncoder

## EglHelper
- EGLContext, EGLSurface를 쉽게 다룰 수 있는 유틸

## EglWrapper
- EGL을 wrapping해서 error를 exception으로 변경 (꼭 필요할까?)

## GlServer
- EGLContext 하나를 가짐
- EGLSurface에 대한 렌더링 요청을 처리함

## GlView
- TextureView를 extend하여 구현
- Native surface를 할당받고, GlServer에게 drawing을 요청함
- Surface event를 핸들링 함
- Renderer를 가짐
  - onSurfaceInitialized()
  - onSurfaceResized(int width, int height)
  - onDrawFrame()
  - onSurfaceDestroyed()

## GlEncoder
- Gl로 그린 Surface를 encoding하여 gif, mp4를 출력
- Encoder로부터 surface를 할당받고, GlServer에 drawing을 요청하여 그림