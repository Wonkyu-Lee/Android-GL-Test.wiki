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


### 해결할 문제
* EGLContext를 view 밖 어디에 둘지
* EGLContext를 앱이 실행되는 동안 persistent하게 유지 가능할지
  * 일반적인 surface는 프레임워크에서 life-cycle callback을 제공하고 EGLContext도 surface life-cycle에 맞춰
    초기화, 해제하면 쉬운데 surface lifce-cycle과 독립적으로 EGLContext를 유지하기 애매함
* GL resource 관리
  * GL activity가 stop될 때, GL resource들을 해제 시켜주는게 보통인데, 
    EGLContext를 공유하면서 background에서 돌아가는 encoder 때문에 GL resource 해제 타이밍이 애매해짐
  * GL resource holder를 만들고 reference counting으로 관리하면 될까?
* EGLContext의 persistency를 보장할 수 없다면 validation check 후, 복원
  * GL resource도 복원 필요
  * Native surface는 view에서 life-cycle callback을 제공해줌


### On-screen rendering
* TextureView에 SurfaceTextureListener를 이용해서 주어지는 surface를 사용
* Render thread에 queue를 통해 drawing 요청
  1. 현재 surface를 make current
  2. draw call

### Off-screen rendering and encoding
* EGLConfig에 EGL_RECORDING_ANDROID이 설정되어 있어야 함
* Encoder에서 input surface 생성
* Render thread에 queue를 통해 drawing 요청
  1. encoder에서 받은 surface를 make current
  2. draw call
* 다른 방법들
  * Encoder에서 input surface 받는 API 사용하는 대신 EGL pbuffer surface를 사용해서 메모리에 그리고, 이것을 encoder에 feed
  * EGLContext를 유지하므로 FBO를 이용해 texture로 렌더링하고, 이것을 surface texture로 감싸서 encoder에 feed?
    (이렇게 가능한지 확인 필요)

### On-screen rendering and encoding
* TextureView에 SurfaceTextureListener를 이용해서 주어지는 surface를 사용: drawing surface
* EGLConfig에 EGL_RECORDING_ANDROID이 설정되어 있어야 함
* Encoder에서 input surface 생성: encoding surface
* Render thread에 queue를 통해 drawing 요청
  * 방법 1: 두 번 그리기
  * 방법 2: FBO 사용해서 texture에 한 번 그리고 여러 surface에서 사용
  * 방법 3: drawing surface에 그리고, encoding surface에 blit (GLES3에서만 가능)

### Encoding input surface
* Texture에 rendering한 것을 encoding
  * Texture를 encoder input으로 넣는 api 확인
  * Texture를 encoder에서 제공하는 input surface에 drawing하면 buffer swap할 때 자동으로 encoder에 feed됨




## Implementation


### Renderer
```java
public class Renderer {
    private RendererHandler mHandler;
    private final Object mStateFence = new Object();

    private enum State {
        NOT_READY,
        RUNNING,
        STOPPING,
    }

    private State mState = State.NOT_READY;

    public void start() {
        synchronized (mStateFence) {
            if (mState != State.NOT_READY)
                return;

            new Thread(new Runnable() {
                @Override
                public void run() {
                    initializeAndRun();
                }
            }).start();

            while (mState != State.RUNNING) {
                try {
                    mStateFence.wait();
                } catch (InterruptedException e) {
                    // ignore
                }
            }
        }
    }

    private void initializeAndRun() {
        Looper.prepare();

        synchronized (mStateFence) {
            mHandler = new RendererHandler();
            mState = State.RUNNING;
            mStateFence.notify();
        }

        Looper.loop();

        synchronized (mStateFence) {
            mHandler = null;
            mState = State.NOT_READY;
        }
    }

    public void stop() {
        synchronized (mStateFence) {
            if (mState != State.RUNNING)
                return;

            mState = State.STOPPING;
        }

        mHandler.post(new Runnable() {
            @Override
            public void run() {
                Looper.myLooper().quit();
            }
        });
    }

    public void queueEvent(Runnable r) {
        synchronized (mStateFence) {
            if (mState != State.RUNNING)
                return;
        }

        mHandler.post(r);
    }

    public class RendererHandler extends Handler {
        @Override
        public void handleMessage(Message msg) {
            super.handleMessage(msg);
        }
    }
}
```