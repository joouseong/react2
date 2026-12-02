# 주우성 202230236

## 12월 2일(13주차)

### Fetching Data

**3. 스트리밍**

- 서버 컴포넌트에서 async/await을 사용하는 경우 Next.js는 동적 렌더링을 선택
- 즉, 모든 사용자 요청에 대해 서버에서 데이터를 가져와서 렌더링
- 데이터 요청 속도가 느린 경우, 모든 데이터를 가져올 때까지 전체 경로의 렌더링이 차단됨
- 초기 로드 시간과 사용자 경험을 개선하려면 스트리밍을 사용하여 페이지의 HTML을 더 작은 단위의 블록으로 나누고, 점진적으로 서버에서 클라이언트로 해당 블록을 전송할 수 있음
  <br>
  <br>
- 애플리케이션에서 스트리밍을 구현하는 방법은 두 가지
  1. loading.tsx 파일로 페이지 감싸기
  2. `<Suspense>`컴포넌트로 감싸기

**3-1. loading.tsx를 사용하는 방법**

- 데이터를 가져오는 동안 페이지를 스트리밍하려면, 페이지와 동일한 폴더에 파일을 만들 수 있음
- 사용자가 페이지를 탐색하면 페이지가 렌더링되는 동안 레이아웃과 로딩 상태가 즉시 표시
- 렌더링이 완료되면 새로운 콘텐츠가 자동으로 교체
- 내부적으로는 해당 파일이 내부에 중첩되며, 자동으로 파일과 그 아래의 모든 하위 파일을 경계로 감쌈
- 이 때문에 캐시되지 않은 데이터나 런타임 데이터에 접근하는 레이아웃은 동일한 경로 세그먼트로 대체되지 않음
- 대신 레이아웃 렌더링이 완료될 때까지 탐색을 차단
- 캐시 컴포넌트는 빌드 시간 오류를 통해 이러한 문제를 방지
- 스트리밍 경로 구간에는 효과적이지만, 런타임에 더 가깝거나 캐시되지 않은 데이터에 접근하는 것을 권장

**3-2. `<Suspense>`를 사용하는 방법**

- 페이지의 어떤 부분을 스트리밍할지 더욱 세밀하게 지정 가능
- 예를 들어, 경계선 밖에 있는 페이지 콘텐츠는 즉시 표시하고, 경계선 안에 있는 블로그 게시물 목록은 스트리밍할 수 있음

**3-3. 의미 있는 로딩 상태 생성**

- 즉시 로딩 상태는 탐색(접속) 후 사용자에게 즉시 표시되는 대체 UI
- 즉시 로딩 상태란 loading.jsx 파일을 추가하여 폴더 내에 로딩 상태를 생성하는 것을 의미
- 최상의 사용자 경험을 위해 앱의 응답을 사용자가 쉽게 이해할 수 있도록 의미 있는 로딩 상태를 디자인하는 것이 좋음

**4-1. 순차적 데이터 fetch**

- 트리 구조 내 중첩된 컴포넌트 각각이 자체 데이터를 가져올 때 중복 요청이 제거되지 않으면 순차적 데이터 가져오기가 발생하며, 이로 인해 응답 시간이 길어짐
- 한 번의 fetch가 다른 하나의 fetch 결과에 따라 달라지는 경우 이 패턴이 필요할 수 있음
- 예를 들어, `<Playlists>`컴포넌트는 `<Artist>` 컴포넌트가 데이터 fetch를 완료한 후에 데이터 fetch를 시작

- 사용자 경험을 개선하려면 `React <Suspense>`를 사용하여 데이터를 가져오는 동안 fallback을 표시해야 함

**4-2. 병렬 데이터 fetch**

- 경로 내의 데이터 요청이 동시에 발생할 때 병렬 데이터 가져오기가 발생
- 기본적으로 레이아웃과 페이지는 병렬로 렌더링 됨. 따라서 각 세그먼트는 가능한 한 빨리 데이터 fetch를 시작
- 그러나 컴포넌트 내부에서 여러 개의 async/await 요청이 다른 요청 뒤에 배치되는 경우 순차적으로 처리될 수 있음
- 데이터를 사용하는 컴포넌트 외부에서 요청을 정의하고 Promise.all 등을 사용하여 함께 해결함으로써 요청을 병렬로 시작할 수 있음
- `request()`를 사용할 때 요청 하나라도 실패하면 `Promise.all`전체 작업이 실패, 이를 처리하려면 `request()` `Promise.allSettled` 대신 `request()`메서드를 사용할 수 있음

**4-4. 데이터 사전 로딩**

- 컴포넌트가 다른 차단 작업 후에 렌더링될 경우, 요청 입력값이 이미 준비되어 있더라도 데이터 요청이 늦게 시작
- 사전 로딩은 요청을 더 일찍 시작하여 해당 작업과 병렬로 실행되도록 함으로써 요청 워터폴 현상을 방지
- 데이터를 미리 로드하려면, 작업을 차단하기 전에 데이터 가져오기 함수를 호출한 await다음, 결과를 사용하는 컴포넌트에서 동일한 함수를 호출
- 데이터 가져오기 함수는 일치하는 호출을 중복 제거하여 구성 요소가 사전 로딩 중에 시작된 요청을 재사용할 수 있도록 해야 함
  - 동일한 요청 fetch은 자동으로 메모이제이션됨
  - ORM이나 데이터베이스를 사용하는 경우, 데이터 가져오기 함수를 `<code>.</code>`로 감싸야 함

### CSS

Next.js는 CSS를 사용하여 응용 프로그램의 스타일을 지정하는 여러 가지 방법을 제공

- Tailwind CSS
- CSS Modules
- Global CSS
- External StyleSheets
- Sass (Guide)
- CSS-In_JS (Guide)

**1. Tailwind CSS**

- Tailwind CSS 는 사용자 정의 디자인을 구축하기 위한 저수준 유틸리티 클래스를 제공하는 유틸리티 중심의 CSS 프레임워크

**2. CSS Modules**

- CSS 모듈은 고유한 클래스 이름을 생성하여 CSS의 범위를 로컬로 지정
- 이를 통해 이름 충돌에 대한 걱정 없이 다른 파일에서 동일한 클래스를 사용할 수 있음
- CSS 모듈 사용을 시작하려면 .module.css 확장자가 있는 새 파일을 만들고 app 디랙토리의 컴포넌트로 가져와야함

**3. Global CSS**

- 전역 CSS를 사용하여 응용 프로그램 전체에 스타일을 적용할 수 있음
- app/global.css 파일을 만들고 루트 레이아웃에 가져와 모든 경로에 스타일 적용

- 알아두면 좋은 점
  - 전역 스타일은 디렉토리 내의 모든 레이아웃, 페이지 또는 컴포넌트로 가져올 수 있음
  - 그러나 Next.js는 Suspense와의 통합을 위해 React의 내장 스타일시트 지원 기능을 사용하므로, 현재로서는 경로 간 이동 시 스타일시트가 제거되지 않아 충돌이 발생할 수 있음
  - 따라서 진정한 의미의 전역 CSS(예: Tailwind의 기본 스타일)에는 전역 스타일을 사용하고, 컴포넌트 스타일링에는 Tailwind CSS를 , 필요한 경우 사용자 지정 범위의 CSS에는 CSS Modules를 사용하는 것을 권장

1. 전역적으로 한 번만 적용되어야 하는 스타일은 global.css 에 선언해서 사용

- 예를 들어 Tailwind의 기본 스타일을 global에 import

2. 대부분의 컴포넌트 스타일은 Tailwind로 처리
3. Tailwind로 처리하기 어려운 특정컴포넌트에 한해서 CSS Module로 커스텀 스타일을 만들어 사용

**Next.js에서 추천하는 스타일링 방법**
[Global Styles = 전체 앱에 공통 적용되는 스타일]

- 대표적인 Global Style이 적용되는 예
  1. html, body 기본 스타일
  2. reset 스타일
  3. 전역 폰트 import
  4. 전역 색상/레이아웃 규칙
  5. 공통 animation 정의 등

**4. External StyleSheets**

- 외부 패키지에서 게시한 스타일시트는 app 디렉토리의 컴포넌트를 포함하여, 어디에서든 가져올 수 있으며, 구성 요소가 같은 위치에 있는 경우에도 가져올 수 있음

**5. 순서 지정 및 병합**

- Next.js는 프로덕션 빌드 중 스타일시트를 자동으로 청크(병합)하여 CSS를 최적화 함
- CSS의 순서는 코드에서 스타일을 가져오는 순서에 따라 다름
- 예를 들어, `<BaseButton>`이 page.module.css보다 먼저 import 되면 base-button.module.css가 page.module.css 보다 먼저 요청됨
- <small>chunking(덩이 짓기)는 정보를 의미 있는 단위로 나누어 묶음으로 만드는 것을 말함. 예를 들어 자연어 처리(NLP)에서 문장을 품사 단위로 나누어 구(phrase) 단위로 묶는 작업을 청크라고 함</small>

**권장 사항**
CSS 순서를 예측가능하게 유지하려면

- CSS 가져오기는 단일 JavaScript 또는 TypeScript 진입 파일에 포함
- 애플리케이션의 루트 디렉토리에 전역 스타일과 Tailwind 스타일시트를 가져오기
- Tailwind CSS는 유틸리티 클래스를 통해 일반적인 디자인 패턴을 모두 지원하므로 대부분의 스타일링 요구 사항에 적합
- Tailwind 유틸리티만으로는 충분하지 않을 경우, 컴포넌트별 스타일을 위해 CSS Modules를 사용
- CSS 모듈에 일관된 명명 규칙을 사용. 예를 들어, `<CSS 모듈 이름>` 대신 `<CSS 모듈 이름>`을 사용하는 식 `<name>.module.css`
- 중복 가져오기를 방지하기 위해 공유 스타일을 공유 구성 요소로 추출
- ESLint처럼 가져오기를 자동으로 정렬하는 린터나 포맷터를 끄기
- cssChunking해당 옵션을 사용하여 next.config.jsCSS를 분할하는 방식을 제어 할 수 있음

**7. 개발 vs 프로덕션**

- 개발 중에는 Fast Refresh로 CSS 업데이트가 즉시 적용됨
- 프로덕션 환경에서는 모든 CSS 파일이 자동으로 여러 개의 압축 및 코드 분할된 .css 파일로 연결되어, 각 경로에 최소한의 CSS만 로드되도록 보장
- 프로덕션 환경에서는 자바스크립트가 비활성회된 상태에서도 CSS가 로드되지만, 개발 환경에서는 Fast Refresh를 위해 자바스크립트가 필요
- 개발 환경에서는 CSS 순서가 다르게 동작할 수 있기 때문에, 최종 CSS 순서를 확인하려면 항상 빌드(next build)를 확인

### Image and Font Optimization

**1-1. 이미지 최적화**

- Next.js `<Image>` 컴포넌트는 HTML `<img>`요소를 확장하여 제공
- 크기 최적화: 각 기기에 맞게 자동으로 적절한 크기의 이미지를 제공하여, WebP와 같은 최신 이미지 형식을 사용
- 시각적 안정성: 이미지 로딩 시 레이아웃이동(layout shift)을 자동으로 방지
- 페이지 로딩 속도 향상: 브라우저의 기본 지연 로딩(native browser lazy loading) 기능을 사용하여 뷰포트에 들어갈 때만 이미지를 로드, 흐림 효과를 저굥한 placeholder를 제공
- 자산(Asset)관리의 유연성: 원격 서버에 저장된 이미지도 원하는 대로 이미지 크기를 조정할 수 있음
- `<Image>`를 사용하려면, next/image에서 import하여 컴포넌트 내에서 렌더링에 사용
- src 속성은 로컬 또는 원격 이미지 모두 가능

**WebP 파일의 특징**

- 효율적인 압축으로 파일 크기가 작고, 손실 및 무손실 압축 지원하며, 투명도(알파채널) 및 애니메이션 기능을 지원
- 이러한 특징을 통해 웹 페이지 로딩 속도를 향상시키고, 대역폭 사용량을 줄일 수 있으며, JPEG, PNG, GIF 등 기존 이미지 형식의 장점을 한 번에 포함할 수 있음

[WebP의 장점]

- 파일 크기가 작아 웹사이트 로딩 속도를 개선
- 데이터 전송 속도를 높이고 저장 공간을 절약
- 기존 이미지 형식의 단점으 보완하여 고품질 이미지를 효율적으로 제공

**1-2. 로컬 이미지**

- 정적 파일(이미지, 폰트 등)은 루트 디렉토리의 public 디렉토리에 저장할 수 있음
- public 디렉토리 내으 파일은 기본 URL(/)을 시작으로 코드에서 참조할 수 있음

**import 이미지 vs public 이미지**

- Next.js의 핵심 기능 중 하나인 자동 이미지 최적화의 혜택을 최대한 누리려면 import 형식을 우선적으로 고려해야 함
- Next.js 공식 문서에서 가장 강력하게 권장하는 방식
- 대부분의 로컬 이미지에 이 형식을 사용하는 것이 가장 좋음
- 컴포넌트 내에서 사용하는 모든 이미지: UI 요소, 배경 이미지, 로고 등
- 빌드 타임에 경로가 확정된 이미지: 소스 코드와 함께 빌드 되어야 하는 정적인 이미지 파일
- 최적화와 성능이 가장 중요한 이미지: Next.js가 자동으로 WebP 변환, 지연 로딩, 다양한 화면 크기에 맞는 이미지 생성(sreset) 등을 적용하여, CLS(Cumulative Layout Shift)를 효과적으로 방지할 수 있음

**1-3. 원격 이미지**

- 원격 이미지를 사용할 때 src 속성에 URL 문자열을 지정할 수 있음
- Next.js는 빌드 과정에서 원격 파일에 접근할 수 없기 때문에, width, height, blurURL 등 속성을 수동으로 제공해야 함

**2-1. 글꼴 최적화**

- next/font모듈은 자동으로 글꼴을 최적화하고, 외부 네트워크 요청을 제거하여, 개인 정보 보호와 성능을 향상시킴
- 이 모듈은 모든 글꼴 파일에 대한 자체 호스팅 기능이 내장되어 있음
- 따라서 레이아웃 이동 없이 모듈을 최적의 상태로 로드할 수 있음
- next/font 사용하려면 현재 next/font/local 또는 next/font/google에서 import하고, 적절한 옵션과 함께 함수처럼 호출하여 사용
- 글꼴을 적용할 때는 엘리먼트의 className을 이용하여 설정
- 글꼴은 글꼴이 사용되는 컴포넌트에만 적용됨
- 전체 애플리케이션에서 폰트를 적용하려면 Root Layout에 글꼴을 추가

**2-2. Google 글꼴**

- 모든 Google 글꼴을 자동으로 자체 호스팅할 수 있음
- 즉, 사용자가 일일이 폰트 파일을 다운로드해 서버에 올릴 필요 없이, Next.js가 알아서 구글 폰트 파일을 자신의 서버로 복사하고 경로까지 짜동으로 연결해 준다는 의미
- 글꼴은 정적 assets으로 저장되며, 배포와 동일한 도메인에서 제공되므로 사용자가 사이트를 방문할 때 브라우저에서 Google에 요청을 보내지 않음
  <br>
  <br>
- 최상의 성능과 유연성을 위해 가변 폰트(variable font) 사용을 권장

**2-3. local 글꼴**

- localFont 함수를 사용하려면 next/font/local에서 import한 후 로컬 글꼴 파일의 경로를 src에 지정
- 글꼴은 public 디렉토리에 저장하거나, app 디렉토리 내부에 함께 배치할 수 있음
  <br>
  <br>
- 단일 글꼴 패밀리에 여러 파일을 사용하려면 src를 배열로 지정할 수 있음

**보충 설명 - next/font/google**

- 폰트는 구글 폰트 사이트에서 마음에 드는 것을 고르면 한가지 문제가 발생
- 폰트의 이름이 한 단어로 되어있는 경우라면 정상으로 동작
- 그러나 이름이 여러 단어로 되어있는 경우는 snake_case를 사용
- 그럼에도 정상 동작 하지 않을 때는 다운로드 받아 local에서 사용해야 함

**보충 설명 - next/font/local**

- public 폴더 안에 폰트를 읽을 수 없음
- 이유는 next/font/local은 실제 파일 경로를 필요로 하고, public은 URL 기반(static asset 위치)이기 때문에 서로 맞지 않아 오류 발생
- 따라서 로컬 폰트는 src/ 아래에 있어야 함
- 로컬 폰트는 Next.js에서 최적화를 해주지 않기 때문에 직접 woff2로 변환해서 사용해야 함
- 지원하는 폰트의 포맷은 다양함 .woff2/.woff/.ttf/.otf 등
- 다만 woff2를 추천
  - 가장 가볍고
  - 압축 효율 최고
  - 브라우저 지원률 최고
  - Next.js도 자동 최적화 시 가장 잘 작동

### Deploying(배포)

- Next.js는 Node.js 서버 Docker 컨테이너, 정적 내보내기 형태로 배포하거나 다양한 플랫포멩서 실행되도록 조정할 수 잇음
  배포 옵션 | 기능 지원
  |---|---|
  Node.js 서버 | 모두
  도커 컨테이너 | 모두
  정적 내보내기 | 제한된
  어댑터 | 플랫폼 별

**1. Node.js 서버**

- Next.js는 Node.js를 지원하는 모든 공급 업체에 배포할 수 있음
- package.json 파일에 "build" 및 "start" 스크립트가 포함되어 있는지 확인

  ```json
  {
    "scripts": {
      "dev": "next dev",
      "build": "next build",
      "start": "next start"
    }
  }
  ```

- 다음 pnpm build 또는 npm run build를 실행하여 애플리케이션을 빌드하고, pnpm start 또는 npm run start를 실행하여 Node.js 서버를 시작
- Node.js 서버는 모든 Next.js 기능을 지원
- 필요한 경우 사용자 지정 서버로 eject 할 수도 있음

**2. Docker**

- Next.js는 Docker 컨테이너를 지원하는 모든 제공업체에 배포할 수 잇음
- 여기에는 kubernetes와 같은 컨테이너 오케스트레이터나 Docker를 실행하는 클라우드 제공업체가 포함됨
- Docker 배포는 모든 Next.js 기능을 지원

**3. 정적 내보내기**

- Next.js를 사용하면 정적 사이트 또는 단일 페이지 애플리케이션(SPA) 으로 시작한 다음 나중에 선택적으로 서버가 필요한 기능을 사용하도록 업그레이드할 수 있음
- Next.js는 정적 내보내기를 지원하므로 HTML/CSS/JS 정적 자산을 제공할 수 있는 모든 웹 서버에 배포 및 호스팅할 수 있음. 여기에는 AWS S3, Nginx 또는 Apache와 같은 도구가 포함

**4. Adapters**

- Next.js는 다양한 플랫폼의 인프라 기능을 지원하도록 조정할 수 있음
- Deployment Adapter API를 통해 플랫폼은 Next.js 애플리케이션의 빌드 및 배포 방식을 맞춤 설정할 수 있음

**Vercel의 Next.js**

- Next.js는 Vercel에서 유지 관리하는 웹을 위한 풀스택 React 프레임워크
- Next.js는 셀프 호스팅 방식으로 작동하지만 Vercel에 배포할 경우 구성이 전혀 필요 없으며 확장성, 가용성, 성능을 전반적으로 향상시킴

[Getting started]

- Next.js 프로젝트가 이미 있다면, Vercel CLI를 설치하고 프로젝트 루트 디렉터리에서 vercel 명령어를 실행
- Next.js 예제 저장소 중 하나를 github로 복제한 후 Vercel에 배포
- 또는 Vercel 마켓플레이스에서 템플릿을 선택
- Vercel 배포는 github와 통합되어 Next.js 프로젝트에 대한 각 풀 리퀘스트에 대한 미리보기 URL을 생성할 수 있음

---

## 11월 25일(12주차)

### Fetching Data

**use Hook을 사용한 실습**

**Fetch의 이해**

- 실습한 코드에서 fetch(url).then((res) => res.json())이라는 부분에 대하여
  - fetch(url)
    - fetch()함수는 브라우저의 Fetch API로 HTTP 요청을 보낼 때 사용
    - 기분적으로 GET방식으로 요청 수행
    - 첫 번째 인자로 요청(request)할 URL, 두 번째 인자로 요청 옵션을 전달
    - 옵션은 method, headers, body 등이 있음
    - `Promise<Response>` 객체를 반환
    - 응답이 도착하면 then()을 통해 결과를 처리
    - 성공적으로 응답이 도착하면 resolve() 함수가 호출
    - Promise는 네트워크 요청이 완료되면 resolve(성공)됨

  - HTTP 상태코드가 4xx/5xx 이어도 Promise는 reject(오류)되지 않음
  - 네트워크 에러(통신 오류)가 아니라면 무조건 resolve가 됨
  - 따라서 404, 500 등의 오류를 처리하려면 예외처리가 별도로 필요
    ```tsx
    function getPosts() {
      return fetch("https://jsonplaceholder.typicode.com/posts").then((res) =>
        res.json(),
      );
    }
    ```

- 예제 코드

  ```tsx
  const promise = new Promise((resolve, reject) => {
    //비동기 작업 수행
    if (성공) {
      resolve("성공 결과");
    } else {
      reject("에러 메시지");
    }
  });
  ```

  1. Promise의 기본 구조
  - new Promise()를 호출하면 Promise 객체가 생성
  - 생성자의 인자로 callback 함수가 들어가는데, 이 callback은 두 개의 매개변수를 받음
    - resolve
    - reject
  2. resolve의 기능
  - resolve(value)는 Promise의 상태를 "fulfilled(이행됨)"으로 바꾸고, 그 값(value)을 .then()으로 전달
  3. 자주 혼동하는 부분
  - resolve는 Promise 안에서 자동으로 전달되는 함수
  - 직접 정의하는 것이 아닌 new Promise 내부 callback의 첫 번째 매개변수로 주어짐
  4. 이미 존재하는 Promise를 resolve하는 경우
  - 경우에 따라서 새 Promise를 만들지 않고, 이미 존재하는 값을 "즉시 이행된 Promise"로 감싸고 싶을 때가 있음
  - 이런 경우 Promise.resolve()를 사용
    ```tsx
    Promise.resolve("이미 완료된 값").then(console.log);
    // 출력: 이미 완료된 값
    ```
  - 이 것은 `new Promise((resolve) => resolve('이미 완료된 값'))` 과 같음

- .then((res) => ...)
  - fetch()가 반환한 Promise 객체가 then()메서드를 가지고 있음
  - Promise 객체가 resolve되면, then()의 callback 함수가 실행
  - 여기서 res는 서버에서 반환된 Promise 객체
  - Promise 객체는 status, header, body 등 HTTP 응답 전체를 포함
  - res.ok는 상태 코드가 200~299인지 boolean으로 알려줌
  - res.status는 숫자로 알려줌(예: 200, 404)
  - fetch와 마찬가지로 예외처리는 별도

- res.json()
  - res.json()은 Promise 객체의 본문(body)을 JSON으로 파싱하는 비동기 함수
  - 내부적으로 문자열 형태의 Response body를 읽고, JSON.parse()를 수행하여 자바스크립트 객체로 변환
  - 이 함수도 Promise를 반환하기 때문에 다시 then() 체이닝을 통해 파싱된 데이터를 사용할 수 있음
  - 파싱이 완료되면 resolve되고, 파싱에 실패(유효하지 않은 JSON)하면 reject됨
  - Response body는 한 번만 읽을 수 있음. res.json() 또는 res.text() 등 하나만 사용이 가능
  - 내부적으로는 response stream -> text -> JSON.parse(text)처럼 동작
  - JSON 파싱 에러의 예외 처리가 필요

- 정리하면

  | 구성요소 | 소속             | 설명                                          | 예시                 |
  | -------- | ---------------- | --------------------------------------------- | -------------------- |
  | fetch()  | 전역함수(WebAPI) | HtTP 요청을 보내고 `Promise<Response>`를 반환 | fetch(url)           |
  | .then()  | Promise 메서드   | Promise가 완료되면 callback 실행              | fetch(url).then(...) |
  | .json()  | Response 메서드  | Body를 JSON으로 반환하는 또다른 Promise 반환  | res.json()           |

**Suspense Component**

- 비동기 작업 중에 UI의 일부를 일시적으로 대체 UI(fallback)로 보여주어 사용자 경험을 향상시키는 React 기능(예: 데이터 로딩, 컴포넌트 동적 임포트)

[Suspense의 핵심 기능]

- 비동기 작업이 완료될 때까지 해당 컴포넌트 트리 렌더링을 일시 중지
- 작업이 완료되면 실제 UI로 자동 전환
- 비동기 로딩 중 보여줄 fallback UI(로딩 인디케이터 등)을 지정할 수 있음
- import하여 사용 `import {Suspense} from 'react'`
  <br>
  <br>
- Suspense 내부에 여러 개의 컴포넌트가 있을 경우, 내부 컴포넌트 중 하나라도 로딩 중이면 fallback UI가 표시되고, 모든 작업이 완료되면 한번에 실제 UI가 노출
- 이 기능을 활용하면 여러 비동기 컴포넌트를 독립적으로 대기 하거나, 병령 로딩 상태를 효과적으로 관리할 수 있음

**Promise<...>**

- Next.js 15.1부터 주요 내부 API들이 비동기(Promise 기반)구조로 변경 됨
- 내부 API(예: param, searchParam, headers, cookies)가 즉시 사용 가능한 값이 아니라 비동기적으로 처리되며 Promise를 반환하게 됨
- 즉 Promise<...>는 비동기 연산의 결과를 나타내는 객체 타입으로, 연산이 즉시 완료되지 않고 미래의 어느 시점에서 결과가 결정될 때 이를 표현한다는 의미
- `Promise<{id:string}>`는 미래에 `{id:string}` 객체를 반환하겠다는 약속
- 즉, 서버 컴포넌트로부터 `Promise<{id:string}>` 객체를 받았다면, 클라이언트 컴포넌트에서는 use Hook을 사용해서 개별 데이터에 접근

- Next.js 15.1 이전과 이후의 변화

  | 항목      | 15.0 이하               | 15.1 이상                             |
  | --------- | ----------------------- | ------------------------------------- |
  | 구조      | `{id:string}`           | `Promise<{id:string}>`                |
  | 사용 방식 | `params.id`로 바로 접근 | `const {id} = await params` 사용 필수 |
  | 특징      | 동기 객체               | 비동기 객체(await 필수)               |

[이런 변화가 도입된 이유]

- Next.js의 렌더링 모델이 RSC(React Server Component) 및 스트리밍 렌더링과 완전하게 통합되면서, 모든 데이터 소스가 서버렌더링 단계에서 지연(load:lazy)방식으로 비동기 처리되도록 바뀜
- 이를 통해 더 빠른 요청 병렬 처리 및 효율적인 데이터 페칭이 가능해짐

**서버 컴포넌트에서 getPosts()함수를 사용하려면**

- fetch부분만 별도의 함수로 선언
  <br>
  <br>
- 앞에서 getPosts()함수를 구현해 봤지만 실무에서 사용한다면 좀더 복잡해짐
  - 통신 방식의 설정, cache 설정, 요청 중단, API Key 사용여부, 예외 처리 등
- 이런 경우라면 별도의 컴포넌트나 라이브러리로 만들어 놓는 것이 재사용에 유리
- src/app/blog4/page.tsx

  ```tsx
  import Posts from "@/components/posts";
  import { Suspense } from "react";
  import getPosts from "@/lib/getPosts";

  export default function Page() {
    // Don't await the data fetching function
    const posts = getPosts("https://jsonplaceholder.typicode.com/posts");

    return (
      <Suspense fallback={<div>Loading...</div>}>
        <Posts posts={posts} />
      </Suspense>
    );
  }
  ```

- src/components/posts.tsx

  ```tsx
  "use client";
  import { use } from "react";

  export default function Posts({
    posts,
  }: {
    posts: Promise<{ id: string; title: string }[]>;
  }) {
    const allPosts = use(posts);

    return (
      <ul>
        {allPosts.map((post) => (
          <li key={post.id}>{post.title}</li>
        ))}
      </ul>
    );
  }
  ```

- src/lib/getPosts.tsx

  ```tsx
  export default function getPosts(url: string) {
    const res = fetch(url);
    const json = res.then((r) => r.json());

    return json;
  }
  ```

[데이터의 전체적인 흐름]

1. blog에 접속하면 getPosts 라이브러리를 호출하여 fetch 정보를 전달
2. getPosts는 받은 정보를 이용하여 fetch 데이터를 가져온 후 json 형태로 blog에 return
3. blog는 getPosts로부터 받은 데이터를 Posts 컴포넌트에 props로 전달
4. 이때 blog는 Posts로부터 데이터를 받을 때까지 Suspense로 fallback UI를 실행
5. Posts 컴포넌트는 받은 props를 use Hook을 사용하여 데이터를 저장
6. 저장된 데이터는 map함수를 사용하여 list를 만들고, 그 결과를 blog로 return
7. list를 받으면 blog는 fallback UI 실행을 중지하고 즉시 list를 렌더링

**1. 데이터 가져오기**

[1-4. 커뮤니티 라이브러리(서드파티 라이브러리 및 도구)]

- 클라이언트 컴포넌트의 fetch data는 SWR 또는 React Query와 같은 커뮤니티 라이브러리를 사용할 수 있음
- SWR(Stale-While-Revalidate): Vercel에서 만든 라이브러리로 먼저 캐시된(stale/오래된) 데이터를 빠르게 보여준 후, 백그라운드에서 최신 데이터(revalidate)를 다시 가져옴. 그리고 최신 데이터가 도착하면 자동으로 화면을 업데이트
- 이런 라이브러리는 캐싱, 스트리밍 및 기타 기능에 대한 자체적인 의미(semantic)를 가지고 있음

**제네릭(T)를 사용하여 반환 값의 타입을 명시적으로 지정**

- src/app/blog5/page.tsx

  ```tsx
  "use client";
  import { Suspense } from "react";
  import useSWR from "swr";

  const fetcher = <T,>(url: string): Promise<T> =>
    fetch(url).then((r) => r.json());
  type Photo = {
    id: string;
    title: string;
  };

  export default function Blog5Page() {
    const { data, error, isLoading } = useSWR<Photo[]>(
      "https://jsonplaceholder.typicode.com/photos",
      fetcher,
    );

    if (isLoading) return <div>Loading...</div>;
    if (error) return <div>Error: {error.message}</div>;

    return (
      <>
        <h1>Blog5 Page - Photo Titles</h1>
        <ul>
          <Suspense>
            {data.map((post: { id: string; title: string }) => (
              <li key={post.id}>{post.title}</li>
            ))}
          </Suspense>
        </ul>
      </>
    );
  }
  ```

- 이 경우 반환 타입을 타입스크립트가 추론. fetch(url).then((r) => r.json())의 결과는 일반적으로 `Promise<any>` 또는 `Promise<unknown>`로 추론
- 문제는 any나 unknown으로 추론될 경우, 이 함수를 사용하는 쪽에서는 데이터의 실제 구조(r.name, r.id 등)를 알 수 없기 때문에, 사용할 때마다 타입을 명시하거나 별도의 타입 가드를 사용해야 함
- 결과적으로 타입 안전성이 낮아져 런타임 오류의 가능성이 높아짐
  <br>
  <br>
- 이를 해결하기 위해서 TypeScript에서는 Generic을 제공
- TypeScript의 제네릭은 타입을 매개변수처럼 사용하여 컴포넌트를 정의할 때 특정 타입에 종속되지 않도록 만드는 방법
- 타입을 동적으로 지정하여 동일한 로직을 다양한 타입에 대해 재사용할 수 있음
- 즉, 타입 안정성을 유지하면서도 유연한 코드를 작성할 수 있게 해줌
  <br>
  <br>
- 제네릭 `<T,>`를 사용하여 타입 변수 T를 도입
- 콤마(,)는 JSX문법과의 충돌을 피하기 위해 사용
- 반환 타입은 `Promise<T>`로 명시적으로 지정
- 이렇게 하면 함수를 호출할 때 원하는 타입을 지정하여 타입 안전하게 사용 가능
  <br>
  <br>
- `useSWR<Photo[]>`는 useSWR의 제네릭 타입으로 데이터 구조를 알려주는 부분
- 즉 fetcher가 `Promise<Photo[]>`를 반환한다고 명시하는 것
- data?.map(...)에서 data는 처음에 undefined일 수 있으므로 옵셔널 체이닝(Optional Chaining)/(?.)을 사용하면 안전
- TypeScript에서 옵셔널 체이닝은 객체의 속성이나 메서드에 접근할 때, 해당 속성이나 메서드가 null 또는 undefined일 가능성이 있을 경우 안전하게 접근할 수 있도록 도와주는 문법

**2. 중복된 요청 제거 및 데이터 캐시**

- 중복된 fetch 요청을 제거하는 한 가지 방법은 요청 메모이제이션(request memoization)을 사용하는 것
- 즉, 같은 데이터를 여러 번 요청하지 않게 하려면, '요청 메모이제이션'을 사용할 수 있다는 의미
- 이 메커니즘을 사용하면, 하나의 렌더링 과정(single render pass) 안에서 같은 URL과 옵션을 가진 GET 또는 HEAD 방식의 fetch 호출들은 하나의 요청으로 결합됨
- 즉, 렌더링 중에 같은 주소와 설정으로 여러 번 fetch()를 호출하더라도. Next.js는 그것들을 하나의 네트워크 요청으로 통합해서 처리한다는 의미
- 이 작업은 자동으로 수행되며, fetch에 Abort 신호를 전달하여 작업을 취소(opt out)할 수 있음
- 요청 메모이제이션은 요청의 수명에 따라 범위가 지정됨
  <br>
  <br>
- Next.js의 데이터 캐시를 사용하여 fetch 중복을 제거할 수도 있음. 예를 들어, fetch 옵션에서 `cache:'force-cache'`를 설정
- 데이터 캐시를 사용하면 현재 렌더 패스와 수신 요청에서 데이터를 공유할 수 있음
- fetch를 사용하지 않고 대신 ORM이나 데이터베이스를 직접 사용하는 경우 React 캐시 함수로 데이터 액세스를 래핑할 수 있음

---

## 11월 18일(11주차)

### Server and Client Component

**외부(서드파티) component 실습**

- 위 예시 처럼 작성하면 오류 발생 -> 먼저 모듈을 설치하면 해결 가능
- 하지만 모듈을 설치한 후에도 다시 Carousel 컴포넌트를 사용할 때 오류 발생
- 이 오류는 Carousel 컴포넌트의 타입 저의(CarouselProps)에 필수 prop인 item이 정의 되어있어서, `<Carousel/>`을 props 없이 렌더링해서 발생하는 타입 에러
- items에서 사용할 이미지는 'https://picsum.photos/'의 더미를 사용
- acme-carousel의 주요 옵션 및 기능
  - 자동 전환(autoplay)
  - 반응형(responsive)
  - 지원터치/스와이프 제어(touch/swipe)
  - 가상화(virtualization) 및 지연 로딩(lazy loading)
  - 접근성(accessibility) 기능
  - 고급 애니메이션 및 3D 효과 등

- src/components/Gallery.tsx

  ```tsx
  "use client";

  import "./styles.css";
  import { Carousel } from "acme-carousel";

  export default function Gallery() {
    const items = [
      {
        id: "1",
        src: "https://picsum.photos/id/1015/800/600",
        alt: "Landscape 1",
      },
      {
        id: "2",
        src: "https://picsum.photos/id/1016/800/600",
        alt: "Landscape 2",
      },
      {
        id: "3",
        src: "https://picsum.photos/id/1018/800/600",
        alt: "Landscape 3",
      },
    ];

    return (
      <Carousel
        items={items}
        autoplay={{ enabled: true, interval: 2000, pauseOnHover: true }}
        infinite
      />
    );
  }
  ```

[라이브러리 작성자를 위한 조언]

- component 라이브러리를 빌드하는 경우, client 전용 기능에 의존하는 진입점에 'use client' 지시문을 추가
- 이렇게 하면 사용자가 래퍼를 만들 필요 없이 component를 server component로 가져올 수 있음

- 일부 번들러는 'use client' 지시어를 제거할 수 있음
  - React Wrap Balancer 및 Vercel Analytics 저장소에서 'use client' 지시어를 포함하도록 esbuild를 구성하는 방법의 예를 확인할 수 있음

**3-7. 환경 변수 노출 예방**

- JavaScript 모듈은 server 및 client 컴포넌트 모듈 간에 공유될 수 있음
- 이 말의 의미는 실수로 server 전용 코드를 client로 가져올 수도 있다는 뜻
- 예를들어 다음 함수를 보면

  ```tsx
  export async function getData() {
    const res = await fetch("https://external-service.com/data", {
      headers: {
        authorization: process.env.API_KEY,
      },
    });

    return res.json();
  }
  ```

- client에 노출되어서는 안되는 API_KEY 내용이 포함되어있음
- Next.js에서는 `NEXT_PUBLIC_`접두사가 붙은 환경 변수만 client 번들에 포함
- 접두사가 붙지 않은 변수의 경우 Next.js에서 빈 문자열로 대체
- 결과적으로 client에서 getData()를 가져와서 실행할 수는 있지만 예상대로 작동되지는 않음
- client component에서 실수로 사용되는 것을 방지하려면 server-only package(서버 전용 패키지)를 사용할 수 있음

- 그 다음 패키지를 서버 전용 코드가 포함된 파일로 import:

  ```tsx
  import "server-only";

  export async function getData() {
    const res = await fetch("https://external-service.com/data", {
      headers: {
        authorization: process.env.API_KEY,
      },
    });

    return res.json();
  }
  ```

- 이제 모듈을 client component로 가져오려고 하면 빌드 타임 오류 발생

- 해당 client-only(클라이언트 전용) 패키지는 클라이언트 전용 로직이 포함된 모듈을 표시하는 데 사용할 수 있음 (예: window 객체에 액세스하는 코드)
- Next.js에서 server-only 또는 client-only를 설치하는 것은 선택 사항
- 그러나 lint 규칙에 불필요한 종속성을 표시하는 경우, 문젤ㄹ 방지하기 위해 해당 종속성을 설치할 수 있음

  ```pnpm
  pnpm add server-only
  ```

- Next.js는 server-ony 및 client-only 모듈 import를 내부적으로 처리하여, 모듈이 잘못된 환경에서 사용될 경우 더 명학한 오류 메ㅣ지를 제공
- PM에서 제공하는 관련 패키지의 내용은 Next.js에서 사용되지 않음

### Fetching Data

**1. Fetching Data (데이터 가져오기)**

**1-1 서버 컴포넌트**

- 서버 컴포넌트에서 데이터를 fetch하는 방법은 두 가지가 있음
  1. fetch API
  2. ORM 또는 데이터베이스

  [ 1. fetch API 사용 ]
  - 데이터를 가져오려면 fetch API를 사용하여 컴포넌트를 비동기식 함수로 변환하고 다음 fetch의 호출을 기다림. 예를 들어:
    ```tsx
    export default async function Page() {
      const data = await fetch("https://api.vercel.app/blog");
      const posts = await data.json();
      return (
        <ul>
          {posts.map((post) => (
            <li key={post.id}>{post.title}</li>
          ))}
        </ul>
      );
    }
    ```

  [알아두면 좋은 정보]
  - fetch 응답은 기본적으로 캐싱되지 않음
  - 그러나 Next.js는 라우팅 페이지를 미리 렌더링하고, 성능 향상을 위해 출력은 캐싱됨
  - 동적 렌더링을 사용하려면 `{cache: 'no-store'}`옵션을 사용
  - 개발 중에는 가시성과 디버깅을 개선하기 위해 fetch 호출을 기록할 수 있음

  [ 2. ORM 또는 데이터베이스 사용 ]
  - 서버 컴포넌트는 서버에서 렌더링 되기 때문에 ORM이나 데이터베이스 클라이언트를 사용해서 안전하게 데이터베이스 쿼리를 실행할 수 있음
  - 컴포넌트를 비동기 함수로 변환하고 호출을 기다리면 됨

    ```tsx
    import { db, posts } from "@/lib/db";

    export default async function Page() {
      const allPosts = await db.select().from(posts);
      return (
        <ul>
          {allPosts.map((post) => (
            <li key={post.id}>{post.title}</li>
          ))}
        </ul>
      );
    }
    ```

  - <small>ORM(Object-Relational Mapping)은 객체 지향 프로그래밍 언어와 관계형 데이터베이스 간의 데이터를 자동으로 변환해주는 기술 </small>

**1-2. 클라이언트 컴포넌트**

- 클라이언트 컴포넌트에서 데이터를 fetch하는 방법은 두 가지가 있음
  1. React의 use Hook
  2. SWR 또는 React 쿼리와 같은 통신 라이브러리

  [ 1. use Hook 을 사용한 스트리밍 데이터 ]
  - React의 use Hook을 사용하여 서버에서 클라이언트로 데이터를 스트리밍
  - 서버 컴포넌트에서 데이터를 먼저 fetch하고, 그 결과(promise)를 클라이언트 컴포넌트에 prop으로 전달
  - 서버 컴포넌트는 async가 가능하기 때문에 await fetch()도 사용 가능
  - 하지만 클라이언트 컴포넌트에서는 async가 불가능하기 때문에 직접 fetch가 불가능(렌더링 중 fetch 금지)
  - 이런 이유 때문에 서버에서 fetch한 결과를 prop으로 넘기고, 클라이언트에서는 use(promise)를 써서 데이터를 가져옴

---

## 11월 11일(10주차)

### Server and Client Component

**Context Provider 실습 코드 설명**

1. Context 생성 코드 설명(ThemeProvider.tsx) - client 컴포넌트

- context를 사용하면 props를 사용하지 안혹도 전역적으로 사용할 theme, 언어 설정, 로그인 정보 등을 하위 컴포넌트에 전달할 수 있음
- createContext()는 React 컴포넌트 트리 전체에 값을 공유할 수 있도록 하는 역할
- createContext(...)로 Context 객체를 생성하여, theme state를 공유
- <{...}> 부분은 타입 부분
  - theme: 'light' 또는 'dark'중 하나
  - toggleTheme: 아무 인자도 받지 않고, 반환값도 없는 함수
- 초기값은 provider가 없을 때 사용할 fallback value
  - React에서는 createContext()를 호출할 때 기본값이 반드시 있어야 함
  - 보통은 실제 동작하지 않는 빈 함수(() => {})를 기본으로 넣어둠
  - 실제 동작은 ThemeProvider 컴포넌트에서 설정
  - theme: 'lgiht', toggleTheme: () => {}
    <br>
    <br>
- 다음 파일 내부에서 ThemeProvider 컴포넌트를 정의
- useState로 theme 상태를 관리 : <'light' | 'dark'>은 TypeScript의 "유니온 타입" 이며, 초기값은 light라는 것을 의미
  `const [theme, setTheme] = useState<'light' | 'dark'>('light')`
- TypeScript의 유니온 타입이란?
  - `|`(파이프)로 여러 타입을 연결해서 "이 값은 각각의 타입 중 하나가 될 수 있다"는 것을 지정
  - 코드에서 문자열 리터럴 유니온 타입의 경우, state 값으로 'light' 또는 'dark'만 설정할 수 있어 코드 자동완성과 타입 안정성이 향상됨
    <br>
    <br>
- 다음은 useEffect Hook을 사용해서 테마(Theme)를 HTML, 문서 전체에 적용하는 아주 전형적인 패턴
- useEffect Hook은 컴포넌트가 렌더링된 후 부수 효과(side effect)를 실행하기 위한 함수

  ```tsx
  useEffect(() => {
    if (typeof window !== "undefined") {
      document.documentElement.dataset.theme = theme;
    }
  }, [theme]);
  ```

- if문의 조건절은 "현재 실행 환경이 브라우저인지 확인"하는 부분
  - 서버 사이드 렌더링(SSR) 단계에서는 window 객체가 없음
  - 만약 서버에서 window를 참조하면 오류 발생(ReferenceError: window is not defined)
  - 따라서 `typeof window !== 'undefined'`은 클라이언트(브라우저) 환경일 때만 실행하라는 의미
    <br>
    <br>
- `document.documentElement`는 HTML 문서의 `<html>` 요소를 가리킴
- `dataset.theme = theme`은 `<html>`태그에 data-theme 속성을 추가하는 코드
- 만일 theme state 값이 "dark"라면 다음과 같이 HTML을 반환 `<html data-theme="dark">`
- `useEffect`의 두 번째 인자 `[theme]`는 의존성 배열(dependency array)
  - theme 값이 변경될 때마다 `useEffect` 안의 코드가 다시 실행
  - 즉, 테마가 바뀔 때마다 HTML의 `data-theme` 속성도 업데이트
- 이 방법을 사용할 경우 CSS에서 속성을 조건으로 스타일을 다르게 지정할 수 있음

- 여기서 `html[data-theme='light']`는 속성 선택자(Attribute Selector)로 CSS에서 클래스나 아이디 처럼 요소를 선택하는 또 다른 방법
- 속성 선택자는 class를 여러 개 붙이는 경우보다 스타일 충돌을 줄일 수 있음

  ```css
  html[data-theme="light"] {
    background-color: white;
    color: black;
  }
  html[data-theme="dark"] {
    background-color: black;
    color: white;
  }
  ```

- theme state를 삼항 연산자를 토글해서 setTheme함수를 이용해서, toggleTheme에 저장
  ```tsx
  const toggleTheme = () => {
    setTheme((t) => (t === "dark" ? "light" : "dark"));
  };
  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
  ```
- ThemeContext.Provider는?
  - `createContext` 함수를 호출하면, React는 Context 객체 하나를 생성
  - 이 객체 안에는 여러 속성이 있는데, 대표적인 것이 다음 두 가지
    - `ThemeContext.Provider`, `ThemeContext.Consumer`
  - 즉, Provider는 `createContext()`를 호출하면 자동으로 생성되는 React 컴포넌트
- 따라서 `ThemeContext.Provide`r 컴포넌트에 현재 theme state와 함께 `toggleTheme` 함수도 함께 props로 전달
  - 즉, 하위 컴포넌트에서는 현재 theme state를 알 수 없기 때문에 버튼 쪽으로 `toggleTheme` 함수와 함께 theme state를 전달하는 것

2. 테마 토글 버튼 코드 설명 (ThemeStatus.tsx) - client 컴포넌트

- `ThemeContext`를 사용하기 위해 `theme-provider`를 import
- `useContext`함수를 이용해서 `ThemeContext`에서 전달받은 theme와 `toggleTheme`를 추출
- 클릭 이벤트가 발생하면 추출된 `togglTheme`함수가 실행되고, 버튼 내의 삼항연사자를 사용하여 버튼의 모양을 교체

  ```tsx
  "use client";

  import { useContext } from "react";
  import { ThemeContext } from "./ThemeProvider";

  export default function ThemeStatus() {
    const { theme, toggleTheme } = useContext(ThemeContext);
    return (
      <div style={{ display: "inline-block", marginLeft: 12 }}>
        <button onClick={toggleTheme} aria-label="toggle theme">
          Theme: {theme === "dark" ? "🌙 Dark" : "☀️ Light"}
        </button>
      </div>
    );
  }
  ```

- aria-label : 텍스트가 없거나 불분명할 때, 화면 낭독기 등 보조 기술이 버튼의 역할을 설명하도록 접근성 이름을 제공
- aria: Accessible Rich Internet Applications의 약자

3. RootLayout 수정 코드 설명 - server 컴포넌트

- ThemeProvider와 ThemeStatus(버튼) 컴포넌트 사용을 위해 import
- ThemeStatus는 출력을 원하는 곳에 삽입
- ThemeProvider는 `<html>...</html>`을 감싸줌
  - 문서의 설명으로는 `{children}`을 감싸면 최적화 될 수 있다고 되어 있지만 이 프로젝트의 경우 동작하지 않음
  - why? css의 속성 선택자로 `html`을 사용하기 때문

**Context provider 실행 과정 리뷰**

1. Context 생성(ThemeProvider.tsx)

- createContext(...)로 Context 객체를 생성: 초기값은 provider가 없을 때 사용할 fallback값
- 이 파일 내부에서 ThemeProvider 컴포넌트를 정의
  -useState로 theme 상태를 관리
  - toggleTheme 함수는 setTheme를 호출해 상태를 변경
  - useEffect로 상태 변경 시 document.documentElement.dataset.theme에 값을 기록(전역 스타일 적용 용도)
  - ThemeContext.Provider에 value{{theme, toggleTheme}}를 넣고 children을 감싸줌

2. Provider 배치(RootLayout)

- RootLayout에서 ThemeProvider로 루트를 감싸줌
- 이렇게 하면 Provider 하위에 렌더링 되는 모든 컴포넌트들이 ThemeContext에 접근할 수 있음
- children은 RootLayout으로 전달된 자식 컴포넌트들을 의미하고, Provider가 그들을 감싸므로 자식들이 Context에 접근 가능해지게 됨

**Context Provider의 동작 순서**

1.  사용자가 ThemeStatus의 버튼 클릭
2.  toggleTheme() 호출
3.  Provider 내부의 setTheme이 실해오디어 theme 상태가 변경
4.  상태 변경으로 Provider와 그 하위 컴포넌트들이 리렌더링되어 theme 값이 최신으로 반영됨
5.  useEffect가 실행되어 `document.documentElement.dataset.theme`값도 갱신(글로벌 스타일 반영)

**Context proivder 순서도 형식으로 정리**

1. 앱 시작 / RootLayout 렌더

- RootLAyout이 렌더되고 ThemeProvider로 chlidren을 감쌈

2. Context 생성(초기화)

- ThemeContext = createContext(...)가 정의되어 있음(기본값 제공)

3. Provider 인스턴스 생성

- ThemeProvider 컴포넌트가 실행되어 내부 state(theme, setTheme) 생성(useState)
- Provider의 value = {theme, toggleTheme}로 설정

4. 하위 트리 렌더링

- Provider로 감싼 children이 렌더됨, 이 하위 트리는 Context에 접근 가능

5. Consumer 사용: ThemeStatus 렌더

- ThemeStatus가 렌더되어 useContext(ThemeContext)로 {theme, toggleTheme}를 가져옴

6. 사용자 상호작용: 버튼 클릭

- 사용자가 ThemeStatus의 버튼을 클릭하면 toggleTheme()호출

7. 상태 변경 내부 처리

- ThemeProvider의 toggleTheme가 setTheme을 호출하여 theme 상태를 변경

8. 부수효과 실행 (useEffect)

- theme 변경으로 ThemeProvider의 useEffect가 실행, document.documentElement.dataset.theme = theme로 설정

9. 리렌더링 전파

- state 변경으로 Provider와 그 하위 Consumer 들이 최신 value를 받아 리렌더링됨
- ThemeStatus는 새 theme 값을 받아 UI를 갱신

10. 결과: 레이아웃/스타일 반영

- data-theme 속성 변경을 바탕으로 CSS가 적용되면 실제 시각적 테마 변경이 화면에 반영됨

```mermaid
flowchart TD
    A[RootLayout 렌더] --> B[ThemeProvider 생성 useState: theme]
    B --> C[Provider value 제공 -> children 렌더]
    C --> D[ThemeStatus useContext 읽음]
    D --> E[사용자 클릭 -> toggleTheme 호출]
    E --> F[setTheme newTheme 실행 state 변경]
    F --> G[useEffect 실행 -> document.dataset.theme 업데이트]
    G --> H[Provider & Consumer 리렌더 -> UI 갱신]
```

**3.6 외부(서드 파티) component**

- client 전용 기능에 의존하는 외부 component를 사용하는 경우, 해당 component를 client component에 래핑하여 예상대로 적용하는지 확인할 수 있음
- 예를 들어, `<Carousel />`은 acme-carousel 패키지에서 가져올 수 있음
- 이 component는 useSate를 사용하지만 'use client' 지시문은 없음
- client component 내에서 `<Carousel />`을 사용하면 예상대로 작동

  ```tsx
  "use client";

  import { useState } from "react";
  import { Carousel } from "acme-carousel";

  export default function Gallery() {
    const [isOpen, setIsOpen] = useState(false);

    return (
      <div>
        <button onClick={() => setIsOpen(true)}>View pictures</button>
        {/* Works, since Carousel is used within a Client Component */}
        {isOpen && <Carousel />}
      </div>
    );
  }
  ```

- 그러나 server component 내에서 직접 사용하려고 하면 오류 발생
- 이는 Next.js가 `<Carousel />`이 client 전용 기능을 사용하고 있다는 것을 알지 못하기 때문
- 이 문제를 해결하려면 client 전용 기능에 의존하는 외부 component를 자체 client component로 래핑할 수 있음

  ```tsx
  "use client";

  import { Carousel } from "acme-carousel";

  export default Carousel;
  ```

- 이제 server compoent 내에서 `<Carousel />`을 직접 사용할 수 있음

  ```tsx
  import Carousel from "./carousel";

  export default function Page() {
    return (
      <div>
        <p>View pictures</p>
        {/*  Works, since Carousel is a Client Component */}
        <Carousel />
      </div>
    );
  }
  ```

---

## 11월 4일(9주차)

### Server and Client Component

**3-3. server에서 client component로 데이터 전달**

- props를 사용하여 server component에서 client component로 데이터를 전달 할 수 있음
- 앞에서 작성한 `PostPage(/[id]/page.tsx)` server component는 client component인 `LikeButton`으로 likes props를 전달하고 있는 것을 확인할 수 있음

  ```tsx
  <LikeButton likes={post.likes} />
  ```

* 다른 방법으로는 use Hook을 사용하여 server component에서 client component로 데이터를 스트리밍 할 수도 있음.
* 알아두면 좋은 정보: client component에 전달되는 Props는 React로 직렬화가 가능해야 함

**직렬화(serialization)란?**

- 일반적으로는 메모리에 있는 복잡한 데이터를 바이트의 연속 형태로 변환하는 과정을 의미
- 즉, 자바스크립트의 객체나 배열처럼 구조가 있는 데이터를 파일로 저장하거나, 네트워크로 전송하기 쉽게 만드는 과정
- React나 Next.js 같은 프레임워크는 컴포넌트의 상태나 트리 구조를 서버에서 직렬화하여 클라이언트로 전송하고, 클라이언트에서 역직렬화 하는 과정을 자주 수행

**3-4. server 및 client component의 인터리빙**

- 인터리빙(Interleaving)은 여러 데이터 블록이나 비트를 섞어서 전송하거나 처리하여 오류 발생 시 영향을 최소화하는 기술
- 특히 데이터 통신에서 버스트 오류(지속적인 오류)를 줄이고 오류 정정 코드를 효과적으로 사용하기 위해 사용
- 문서에서는 server 컴포넌트와 client 컴포넌트가 섞여서(interleaved) 동작할 때 자주 등장하는 패턴
- server 컴포넌트의 prop을 client 컴포넌트에 전달할 수 있음
- 이를 통해 client component 내에서 server에서 렌더링된 UI를 시각적으로 중첩할 수 있음
- `<ClientComponent>'에 공간(slot)을 만들고 children을 끼워넣는 패턴이 일반적

  ```tsx
  "use client";

  export default function Modal({ children }: { children: React.ReactNode }) {
    return <div>{children}</div>;
  }
  ```

  ```tsx
  import Modal from "./ui/modal";
  import Cart from "./ui/cart";

  export default function Page() {
    return (
      <Modal>
        <Cart />
      </Modal>
    );
  }
  ```

* 예를 들어, client의 state를 사용하여 표시 여부를 전환(toggle)하는 `<Modal>` 컴포넌트 안에 server에서 데이터를 가져오는 `<Cart>` 컴포넌트가 있음
* 그 다음 부모 server 컴포넌트(예: `<Page>`) 안에 `<Modal>`의 자식으로 `<Cart>`를 전달할 수 있음
  - Modal을 불러오는 곳이 Page 이기 때문에 Page가 parent가 되는 것
* 이 패턴에서는 server 컴포넌트가 client 컴포넌트에 props로 전달되더라도 서버에서 미리 렌더링 됨

* 정리하면 클라이언트 컴포넌트가 껍데기 역할을 하고, 서버 컴포넌트가 그 안의 내용(children)으로 들어오는 구조(패턴)를 설명하는 것

* Next.js에서는 기본적으로
  - Server Component - 서버에서 렌더링 됨(데이터 페칭 가능)
  - Client Component - 브라우저에서 렌더링 됨(상호작용 가능)
* 즉, 서버 컴포넌트 안에는 클라이언트 컴포넌트를 넣을 수 있지만, 그 반대는 직접적으로는 불가능

**server 및 client component interleaving 실습**

- src/components/ClientLayout.tsx

  ```tsx
  "use client";

  export default function ClientLayout({
    children,
  }: {
    children: React.ReactNode;
  }) {
    return (
      <div className="layout">
        <h1>클라이언트 레이아웃</h1>
        <div className="content">
          {children} {/* <-- 이 부분이 "slot" */}
        </div>
      </div>
    );
  }
  ```

- src/components/ServerContent.tsx

  ```tsx
  export default async function ServerContent() {
    const data = await fetch(
      "https://jsonplaceholder.typicode.com/posts/1",
    ).then((r) => r.json());
    return <p>서버에서 가져온 제목{data.title}</p>;
  }
  ```

- src/app/interleaved/page.tsx

  ```tsx
  import ClientLayout from "@/components/ClientLayout";
  import ServerContent from "@/components/ServerContent";

  export default function Page() {
    return (
      <ClientLayout>
        <ServerContent />
      </ClientLayout>
    );
  }
  ```

- 동작 과정을 살펴보면
  1. Next.js는 먼저 ServerContent를 서버에서 렌더링 -> HTML로 변환
  2. 이 HTML을 ClientLayout의 {children} 자리에 "끼워 넣음"
  3. 그 다음 클라이언트에서는 ClientLayout만 hydration(즉 JS 연결)
  4. 결국 서버 데이터는 이미 들어와 있고, 버튼이나 이벤트 등은 클라이언트 컴포넌트에서 처리가 가능
  - -> 이렇게 둘이 섞여(interleaved) 있는 패턴만 되는 것

**Context란?**

- Next.js에서 Context는 React의 Context API를 사용하여 컴포넌트 사이에 데이터를 공유하는 메커니즘을 의미
- 즉, 부모 컴포넌트에서 자식 컴포넌트로 직접 props를 전달하지 않고도, 특정 데이터를 필요한 컴포넌트에서 쉽게 접근하고 사용할 수 있도록 도와줌

[주요 특징]

- 전역 상태관리
  - Context를 사용하면 애플리케이션 전체에서 공유해야 하는 데이터를 중앙 집중적으로 관리할 수 있음(예: 사용자 정보, 테마 설정 등)
- props drilling 문제 해결
  - 컴포넌트 트리가 깊어질수록 props를 계속 전달해야 하는 번거로움을 줄여줌
  - Context를 사용하면 필요한 컴포넌트에서 바로 데이터를 가져올 수 있으므로, 코드의 가독성을 높이고 유지 보수를 용이하게 함
- React 컴포넌트에서 사용
  - Context는 React에서 제공하는 기능이기 때문에, Next.js에서도 React 컴포넌트를 사용하여 구현

[Netx.js 에서 Context 사용 시 고려사항]

- 클라이언트 컴포넌트 : Next.js 13부터 클라이언트 컴포넌트 내에서 Context를 자유롭게 사용 가능
- 서버 컴포넌트: 서버 컴포넌트에서는 직접 Context를 생성하거나 사용할 수 없지만, 클라이언트 컴포넌트로 데이터를 전달하여 간접적으로 사용 가능
- 성능: Context를 과도하게 사용하면 렌더링 성능에 영향을 줄 수 있으므로, 필요한 경우에만 신중하게 사용

```tsx
// Context 생성
const MyContext = React.createContext();
function MyComponent() {
  const value = useContext(MyContext);
  return <div>{value}<div>;
}
```

```tsx
function App() {
  return (
    <MyContext.Provider value="Hello from Context">
      <MyComponent />
    </MyContext.Provider>
  );
}
```

- MyContext는 Context 객체를 나타내고, MyContext.Provider는 MyComponent에 데이터를 제공
- 'useContext(MyContext)'를 통해 MyComponent는 "Hello from Context" 값을 가져와서 렌더링

**3-5. Context provider (컨텍스트 제공자)**

- React Context는 일반적으로 전역 상태를 공유하는데 사용됨
- 그러나 server component에서는 React Context가 지원되지 않음
- Context를 사용하려면 children을 허용하는 client component로 만들어야 함
- 그 다음 server component로 가져옴 (예: Layout)
- 이제 server component에서 Provider component를 직접 감싸서 렌더링 할 수 있으며, 앱 전체의 다른 모든 client component는 이 Context를 사용할 수 있음

알아두면 좋은 정보

- Provider component를 트리에서 가능한 한 깊숙이 렌더링해야 함
- ThemeProvider가 전체 html 문서 대신 {children}만 래핑하는 방식을 주목
- 이렇게 하면 Next.js가 server component의 정적 부분을 최적화하기 더 쉬워짐

**Context provider 실습**

- src/components/ThemeProvider.tsx

  ```tsx
  "use client";

  import { createContext, useEffect, useState } from "react";

  export const ThemeContext = createContext<{
    theme: "light" | "dark";
    toggleTheme: () => void;
  }>({
    theme: "light",
    toggleTheme: () => {},
  });

  export default function ThemeProvider({
    children,
  }: {
    children: React.ReactNode;
  }) {
    const [theme, setTheme] = useState<"light" | "dark">("light");

    useEffect(() => {
      if (typeof window !== "undefined") {
        document.documentElement.dataset.theme = theme;
      }
    }, [theme]);

    const toggleTheme = () => {
      setTheme((t) => (t === "dark" ? "light" : "dark"));
    };
    return (
      <ThemeContext.Provider value={{ theme, toggleTheme }}>
        {children}
      </ThemeContext.Provider>
    );
  }
  ```

- src/component/ThemeStatus.tsx

  ```tsx
  "use client";

  import { useContext } from "react";
  import { ThemeContext } from "./ThemeProvider";

  export default function ThemeStatus() {
    const { theme, toggleTheme } = useContext(ThemeContext);
    return (
      <div style={{ display: "inline-block", marginLeft: 12 }}>
        <button onClick={toggleTheme} aria-label="toggle theme">
          Theme: {theme === "dark" ? "🌙 Dark" : "☀️ Light"}
        </button>
      </div>
    );
  }
  ```

- src/layout.tsx

  ```tsx
  import ThemeProvider from "@/components/ThemeProvider";
  import ThemeStatus from "@/components/ThemeStatus";
  import Link from "next/link";
  import "./global.css";

  export default function RootLayout({
    children,
  }: Readonly<{ children: React.ReactNode }>) {
    return (
      <html lang="en">
        <body>
          <ThemeProvider>
            <header>
              <p>=== Root Layout Header ===</p>
              <ThemeStatus />
              <nav>
                <Link href="/">Home</Link> |&nbsp;
                <Link href="/counter">Counter</Link> |&nbsp;
                <Link href="/interleaved">Interleaved</Link> |&nbsp;
                <br />
                <br />
                Slug Page Menu : &nbsp;
                <Link href="/nextjs">nextjs</Link> | &nbsp;
                <Link href="/routing">routing</Link> | &nbsp;
                <Link href="/ssr-ssg">ssr-ssg</Link> | &nbsp;
                <Link href="/dynamic-routes">dynamic-routes</Link>
                <br />
              </nav>
              <br />
              <br />
            </header>
            <main>{children}</main>
            <footer>=== Root Layout Footer ===</footer>
          </ThemeProvider>
        </body>
      </html>
    );
  }
  ```

- src/global.css

  ```tsx
  html[data-theme="light"] {
    background-color: white;
    color: black;
    transition:
      background-color 0.3s,
      color 0.3s;
  }

  html[data-theme="dark"] {
    background-color: #121212;
    color: white;
    transition:
      background-color 0.3s,
      color 0.3s;
  }
  ```

---

## 10월 28일(8주차)

### Server and Client Component

**3.1 client component 사용 실습**

- src/components/counter.tsx

  ```tsx
  "use client";

  import { useState } from "react";

  export default function Counter() {
    const [count, setCount] = useState(0);

    return (
      <div>
        <p>{count} likes</p>
        <button onClick={() => setCount(count + 1)}>Click me</button>
      </div>
    );
  }
  ```

  - Counter 컴포넌트를 작성하는 대표적인 이유
    - 다른 컴포넌트의 완성을 위해 사용
    - 라우팅 페이지의 렌더링을 위해 사용

* src/app/[id]/page.tsx

  ```tsx
  export default async function PostPage({
    params,
  }: {
    params: Promise<{ id: string }>;
  }) {
    const { id } = await params;

    // posts에서 슬러그에 해당하는 포스트 찾기
    // getPost 대신 직접 posts 배열에서 찾기
    const post = posts.find((p) => p.id === id);

    if (!post) {
      notFound();
    }

    return (
      <>
        <main>
          <h1>{post.title}</h1>
          <p>{post.content}</p>
          <LikeButton likes={post.likes} />
        </main>
      </>
    );
  }
  ```

* src/ui/LikeButton.tsx

  ```tsx
  "use client";

  import { useState } from "react";

  export default function LikeButton({ likes }: { likes: number }) {
    // Optimistic Updates(낙관적 업데이트)
    // 클아이언트 전용 컴포넌트 - 초기 likes 값을 받아 로컬에서 즉시 반영
    // 서버에 저장하지 않고, 단순히 UI 상에서 좋아요 수를 증가시키는 역할
    const [count, setCount] = useState<number>(likes ?? 0);
    const [isLiking, setIsLiking] = useState(false);

    const handleClick = async () => {
      // 낙관적 업데이트
      setIsLiking(true);
      setCount((c) => c + 1);

      // 실제 저장 로직(API 호출 등)이 있다면 이곳에서 호출할 수 있음
      // 예: await fetch('/api/like'), {method: 'POST', body: JSON.stringify({id})}

      // 예제에서는 짧은 지연 후 버튼 상태만 해제
      setTimeout(() => setIsLiking(false), 300);
    };

    return (
      <button onClick={handleClick} disabled={isLiking} aria-pressed={false}>
        👍 {count}
      </button>
    );
  }
  ```

**3-2. JS bundle 크기 줄이기**

- client JavaScript 번들의 크기를 줄이려면 UI의 큰 부분을 client component로 표시하는 대신 특정 대화형 component에 "use client"를 추가
- 예를 들어, 다음 예제의 `<layout>` 컴포넌트는 로고와 탐색 링크와 같은 정적 요소가 대부분이지만 대화형 검색창이 포함되어 있음
- `<Search>`는 대화형이기 때문에 client component가 되야 하지만, 나머지 layout은 server component로 유지될 수 있음
- 나머지 layout은 server component로 유지해야 함

```tsx
// Client Component
import Search from "./search";
// Server Component
import Logo from "./logo";

// Layout is a Server Component by default
export default function Layout({ children }: { children: React.ReactNode }) {
  return (
    <>
      <nav>
        <Logo />
        <Search />
      </nav>
      <main>{children}</main>
    </>
  );
}
```

```tsx
"use client";

export default function Search() {
  // ...
}
```

- `<Search />`는 사용자와의 상호작용이 바로 이루어질 가능성이 있기 때문에 client component로 사용하고, `<Logo />`는 상대적으로 중요하지 않고 이미지 등 용량이 크기 때문에 server component로 사용하는 것이 좋음

---

## 10월 14일(7주차)

### Server and Client Component

**1. server 및 client component를 언제 사용해야 하나**

- 예를 들어 `<Page>` 컴포넌트는 게시물에 대한 데이터를 가져와서, client 측 상호 작용을 처리하는 `<LikeButton>`에 props로 전달하는 server component
- 그리고 @/ui/like-button은 client component이기 때문에 use client를 사용

```tsx
import LikeButton from "@/app/ui/like-button";
import { getPost } from "@/lib/data";

export default async function Page({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  const post = await getPost(id);

  return (
    <div>
      <main>
        <h1>{post.title}</h1>
        {/* ... */}
        <LikeButton likes={post.likes} />
      </main>
    </div>
  );
}
```

```tsx
"use client";

import { useState } from "react";

export default function LikeButton({ likes }: { likes: number }) {
  // ...
}
```

**# Optimistic Update**
[Optimistic Update(낙관적 업데이트)]

- 사용자에 의해서 이벤트가 발생하면, 서버 응답을 기다리지 않고 클라이언트(브라우저)의 UI를 즉시 변경(업데이트)
- 서버에 보낸 요청의 성공을 낙관한다고 가정해서 먼저 화면에 변화를 보여줌
- 서버에서 응답이 없으면, UI를 원래 상태로 롤백
- 네트워크 지연 동안에도 앱이 "빠르게 반응"하도록 느끼게 하는 것이 목적
- (장점)
  - 서버 응답 속도와 관계없이 즉각적인 피드백을 제공하여 사용자 경험을 향상
  - 네트워크 상태가 나쁘거나 응답 시간이 길어도 사용자에게 체감되는 속도가 빠름
- (단점)
  - 서버에서 오류가 발생하면, 사용자에게는 잠시동안 잘못된 정보가 표시될 수 있음
  - 오류 발생 시 복구 로직이 필요

**# Pessimistic Update**
[Pessimistic Update(비관적 업데이트)]

- 이벤트가 발생하면 먼저 서버에 요청을 보내고, 서버에서 성공 응답을 받은 후에 클라이언트의 UI를 업데이트
- (장점)
  - 서버의 응답을 기반으로 하기 때문에 데이터의 일관성이 보장
  - 오류가 발생할 가능성이 낮고, 잘못된 정보가 표시될 염려가 없음
- (단점)
  - 사용자는 서버의 응답을 기다려야 하므로, 응답이 늦어지면 사용자 경험이 저하될 수 있음
  - 특히 네트워키 지연이 발생할 경우 체감 속도가 느려짐

**낙관 VS 비관**
구분 | 낙관적 업데이트 | 비관적 업데이트
|---|---|---|
UI 업데이트 시점 | 요청 직후 즉시 | 서버 응답을 받은 후
응답 실패 시 | 원래 상태로 롤백 | UI 변경 없음
속도 및 반응성 | 빠름 | 상대적으로 느림
적용 예시 | 좋아요 버튼, 댓글 작성 | 데이터 조회 후 렌더링

**2. Next.js에서 server와 client component는 어떻게 동작하는가**
**2-1. server component의 작동**

- Next.js는 server에서 React의 API를 사용하여 렌더링을 조정
- 렌더링 작업은 개별 라우팅 세그먼트 별 묶음(Chunk)으로 나뉨(layout 및 page)
- server component는 RSC Payload(React Server Component Payload)라는 특수한 데이터 형식으로 렌더링 됨
- client component와 RSC Payload는 HTML을 미리 렌더링(prerender)하는데 사용됨

**RSC Payload란 무엇인가**

- RSC Payload는 렌더링된 React Server Components 트리를 직렬화하여 표현한 컴팩트한 형태
- cleint에서 React가 브라우저의 DOM을 업데이트하는데 사용됨
- RSC Payload에는 다음 내용이 포함됨
  - server component의 렌더링 결과
  - client component가 렌더링될 위치 및 해당 JavaScript 파일 참조를 위한 자리 표시자(Placeholder)
  - server component에서 client component로 전달되는 모든 props

**# RSC는 JSON인가, 바이너리 인가**
과거: JSON 기반

- RSC 초기에는 JSON 형식의 문자열로 데이터를 전달
- 예: {type "component", props:{title:"Hello"}}

현재: 바이너리형식으로 최적화

- 최신 React 특히 Next.js App Router는 RSC를 compact binary format으로 전송
- JSON이 아니라, React 전용 이진 포맷으로 스트림(stream)을 통해 전달
- 이 방식은 JSON보다 용량이 작고, 빠르게 파싱할 수 있음

왜 JSON 대신 바이너리를 사용할까

| 비교 항목   | JSON                | Binary(RSC)                           |
| ----------- | ------------------- | ------------------------------------- |
| 크기        | 크다                | 작다(compact)                         |
| 파싱 속도   | 느리다(문자열 파싱) | 빠르다(stream + 이진 파싱)            |
| 구조 표현력 | 제한적(문자만)      | 더 복잡한 참조 및 내부 구조 표현 가능 |
| RSC 최적화  | -                   | 최적화됨                              |

**2-2. client component의 작동(첫 번째 load)**

1. HTML은 사용자에게 경로(라우팅 페이지)의 비대화형(정적) 미리보기를 즉시 보여주는데 사용
2. RSC 페이로드는 client와 server component 트리를 조정하는데 사용
3. JavaScript는 client component를 hydration하고, 애플리케이션을 대화형으로 만드는 데 사용됨

Hydration이란?

- Hydration은 이벤트 핸들러를 DOM에 연결하여 정적 HTML을 인터렉티브하게 만드는 React의 프로세스

**2-3. 후속 네비게이션**
후속 탐색을 할 때:

- RSC 페이로드는 즉시 탐색할 수 있또록 prefetch 및 cache됨
- client component는 server에서 렌더링된 HTML 없이 전적으로 client에서 렌더링됨

**3. Example**
**3-1. client component 사용**

- 파일의 맨 위, 즉 import문 위에 "use client"지시문을 추가하여 client component를 생성할 수 있음
- "use client"는 server와 client 모듈 트리 사이의 경계를 선언하는 데 사용됨
- 파일에 "use client"로 표시되면 해당 파일의 모든 import와 자식 component는 client 번들의 일부로 간주됨
- 즉, client를 대상으로 하는 모든 component에 이 지시문을 추가할 필요가 없음

---

## 10월 7일(6주차)

### Linking and Navigating

**# 일반 함수와 객체 구조 분해 할당 매개 변수의 처리**

```tsx
function Page({
    params,
}: {
    params, Promise<{slug: string}>
})
```

- 일반 함수의 매개 변수 처리
  ```tsx
  function Page(prrps) {...}
  ```
- 객체 구조 분해 할당 매개 변수 처리
  ```tsx
  function Page({params}) {...}
  ```
- 이 코드는 다음 코드를 축약한 것
- 즉 Next.js가 넘겨준 객체 중에서 params를 받아 사용한다는 의미
  ```tsx
  function Page(props) {
    const params = props.parmas;
  }
  ```

```tsx
function Page({
    params, // 실제 매개변수
}: {
    params, Promise<{slug: string}> // 타입 지정
})
```

- 첫 번째 {params,}는 실제로 받을 값을 구조 분해 할당하는 부분
- 두 번째 {parmas: Promise<{slug: string}>}는 TypeScript에서 위의 매개변수 params의 타입을 설명하는 부분
- slug: stromg은 객체 중 slug의 값이 문자열이라는 의미
- Promise로 이 객체를 감싸고 있는 것은 나중에 이런 형태로 prop을 전달하겠다는 의미
- params가 Promise이기 때문에 아래 코드에서 await params로 받을 수 있는 것
  ```tsx
  function Page({
      params,
  }: {
      params, Promise<{slug: string}>
  }) {
      const {slug} = await params;
  }
  ```

**# generateStaticParams를 사용하는 경우 실습**

```tsx
import { notFound } from "next/navigation";
import { posts } from "../posts";

export async function generateStaticParams() {
  return posts.map((post) => ({
    slug: post.slug,
  }));
}

export default async function Posts({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  const post = posts.find((p) => p.slug === slug);

  if (!post) {
    // 404 처리
    notFound();
  }

  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.content}</p>
    </article>
  );
}
```

- 빌드 시점에 Next.js가 app/blog3/[slug]/page.tsx 같은 동적 라우트를 찾으면 generateStaticParams()를 실행
- generateStaticParams()가 반환하는 값은 다음과 같은 형태
  ```tsx
  [{ slug: "hello" }, { slug: "world" }, { slug: "nextjs" }];
  ```
- 각 params에 대해 page.tsx를 실행하여, 정적 HTML 페이지를 생성

**# await 없어도 async를 붙여 두는 이유**

- Next.js 13+의 App Router에서 page.tsx 같은 Server Component는 비동기 렌더링을 전체로 하고 있음
- 즉, page.tsx 안에서 데이터를 fetch하는 경우가 많기 때문에 async를 기본으로 붙여도 전혀 문제가 없음

1. 일관성 유지: 같은 프로젝트 안에서 어떤 페이지는 async, 어떤 페이지는 일반 function이면 혼라스러울 수 있음
   - Next.js 공식 문서도 대부분 async function으로 예시를 작성
2. 확장성: 지금은 더미 데이터(posts.find(...))를 쓰지만, 나중에 DB나 API에서 데이터를 가져올 때 await fetch(...)같은 코드가 들어갈 수 있기 때문에, 미리 async를 붙여 두면 수정할 필요가 없음
3. React Server Component 호환성: Server Component는 Promise를 반환할 수 있어야 하고 Next.js는 내부적으로 async 함수 패턴에 맞춰 최적화된 렌더링파이프라인을 갖고 있어서 async가 붙어 있어도 불필요한 오버헤드가 거의 없음

**# generateStaticParams가 없는 경우와 있는 경우 비교**

- generateStaticParams가 없는 경우 NExt.js는 slug 값을 빌드 타임에는 모르는 상태
  - 따라서 slug 페이지에 접속하면 Next.js가 서버에서 요청할 때마다 해당 페이지를 동적으로 렌더링하며, 빌드의 결과물로 HTML 파일은 생성되지 않음
- generateStaticParams가 있는 경우 Next.js에 빌드 타임에 생성할 slug 목록을 알려줄 수 있음
  - 이 경우에는 지정한 slug에 대해서는 정적 HTML + JSON이 빌드 타임에 생성되어, 최초 접근 시 SSR이 필요 없이 미리 만들어진 페이지 제공

| 항목             | generateStaticParam 없음            | generateStaticParam 있음                  |
| ---------------- | ----------------------------------- | ----------------------------------------- |
| 페이지 생성 시점 | 요청 시 서버에서 생성(SSR/ISR)      | 빌드 타임에 생성(SSG)                     |
| 초기 로딩 속도   | 서버 렌더링 필요 -> 상대적으로 느림 | 적적 HTML 제공 -> 매우 빠름               |
| SEO              | 가능은 하나 요청 시 생성            | 매우 유리(검색엔진 즉시 HTML 크롤링 가능) |
| 유연성           | slug를 무한정 지원 가능(DB 조회 등) | slug를 미리 알아야 함(동적 slug는 제한적) |

**2-3. 느린 네트워크**

- 네트워크가 느리거나 불안정한 경우, 사용자가 링크를 클릭하기 전에 프리페칭이 완료되지 않을 수 있음
- 이 것은 정적 경로와 동적 경로 모두에 영향을 미칠 수 있음
- 이 경우, loading.tsx 파일이 아직 프리페칭되지 않았기 때문에 즉시 표시되지 않을 수 있음
- 체감 성능을 향상시키려면 전환이 진행되는 동안 즉각적인 피드백을 제공하는 useLinkStatus Hook을 사용할 수 있음
- 초기 애니메이션 지연 시간을 추가하고, 애니메이션을 보이지 않게 시작하면 로딩 표시기를 "디바운스"할 수 있음
- 즉 로딩 표시기는 내비게이션이 지정된 지연 시간보다 오래 걸리는 경우에만 표시
- 알아두면 좋은 점: 진행률 표시줄과 같은 다른 시각적 피드백 패턴을 사용할 수도 있음

**2-4. 프리페칭 비활성화**

- `<Link>`컴포넌트에서 prefetch prop을 false로 설정하여 프리페치를 사용하지 않도록 할 수 있음
- 이를 대량의 링크 목록(예: 무한 스크롤 테이블)을 렌더링할 때 불필요한 리소스 사용을 방지하는 데 유용
- 그러나 프리페칭을 비활성화하면 다음과 같은 단점이 있음
  - 정적 라우팅은 사용자가 링크를 클릭할 때만 가져옴
  - 동적 라우팅은 클라이언트가 해당 경로로 이동하기 전에 서버에서 먼저 렌더링 되어야 함
- 프리페치를 완전히 비활성화하지 않고 리소스 사용량을 줄이려면, 마우스 호버 시에만 프리페치를 사용하면 됨
- 이렇게 하면 뷰포트의 모든 링크가 아닌, 사용자가 방문할 가능성이 높은 경로로만 프리페치가 제한됨

**2-5. Hydration이 완료되지 않음**

- `<Link>`는 클라이언트 컴포넌트이기 때문에 라우팅 페이지를 프리페치하기 전에 하이드레이션해야 함
- 초기 방문 시 대용량 자바스크립트 번들로 인해 하이드레이션이 지연되어 프리페칭이 바로 시작되지 않을 수 있음
- React는 선택적 Hydration을 통해 이를 완화하며, 다음과 같은 방법으로 이를 더욱 개선할 수 있음
  - @next/bundle-analyzer 플러그인을 사용하면 대규모 종속성을 제거하여, 번들 크기를 식별하고 줄일 수 있음
  - 가능하다면 클라이언트에서 서버로 로직을 이동

**# Hydration이란 무엇인가**

- Hydration이란 서버에서 생성된 HTML에 JavaScript 로직을 추가하여 동적으로 상호작용이 가능하도록 만드는 과정을 의미

**3. Examples - 네이티브 히스토리 API**

- Next.js를 사용하면 기본 window.history.pushState 및 window.history.replaceState 메서드를 사용하여 페이지를 다시 로드하지 않고도 브라우저의 기본 스택을 업데이트할 수 있음
- pushState 및 replaceState 호출은 Next.js 라우터에 통합되어 usePathname 및 useSearchParams와 동기화할 수 있음
- window.history.pushState
  - 이 것을 사용하여 브라우저의 기록 스택에 새 항목을 추가할 수 있음
  - 사용자는 이전 상태로 돌아갈 수 있음
  - 예를 들어 제품 목록을 정렬할 수 있음
- window.history.replaceState
  - 브라우저의 기록 스택에서 현재 항목을 바꾸려면 이 기능을 사용
  - 사용자는 이전 상태로 돌아갈 수 없음
  - 예를 들어 애플리케이션의 '로케일(Locale)'을 전환하는 경우
- <small>Locale: 사용자의 언어, 지역, 날짜/시간 형식, 숫자 표기법 등 사용자 인터페이스에서 사용되는 다양한 설정을 정의하는 문자열</small>

### Server and Client Component

**Introduction**

- 기본적으로 layout과 page는 server component
- server에서 데이터를 가져와 UI의 일부를 렌더링할 수 있고, 선택적으로 결과를 cache한 후 client로 스트리밍할 수 있음
- 상호작용이나 브라우저 API가 필요한 경우 client component를 사용하여 기능을 계층화 할 수 있음
- 이번 장에서는 Next.js에서 server 및 client component가 작동하는 방식과 이를 사용하는 시기를 설명하고, 애플리케이션에서 이 컴포넌트를 사용하는 방법에 대한 예제를 소개

**1. server 및 client component를 언제 사용해야 하나**

- client 환경과 server 환경은 서로 다른 기능을 가지고 있음
- server 및 client component를 사용하면 사용하는 사례에 따라 각각의 환경에서 필요한 로직을 실행할 수 있음
- 다음과 같은 항목이 필요한 경우 client component를 사용
  - state 및 event handler에 onClick, onChange
  - LifeCycle logic, 예: useEffect
  - 브라우저 전용 API, 예: localStorage, window, Navigator.geolocation 등
  - 사용자 정의 Hook
- 다음과 같은 항목이 필요한 경우 server component를 사용
  - 서버의 데이터베이스 혹은 API에서 data를 가져오는 경우 사용
  - API key, token 및 기타 보안 데이터를 client에 노출하지 않고 사용
  - 브라우저로 전송되는 JavaScript의 양을 줄이고 싶을 때 사용
  - 콘텐츠가 포함된 첫 번째 페인트(First Contentful Paint-FCP)를 개선하고, 콘텐츠를 client에 점진적으로 스트리밍

---

## 9월 30일(5주차)

### Layout and Pages

Route 방식 비교

2. Next.js의 라우팅 방식: Pages Router vs App Router

| 항목          | Page Router                             | App Router                                            |
| ------------- | --------------------------------------- | ----------------------------------------------------- |
| 도입 시기     | 초기부터 존재                           | Next.js 13 부터 도입                                  |
| 루트 디렉토리 | pages/                                  | app/                                                  |
| 파일 기반     | pages/about.js -> /about                | app/about/page.tsx -> /about                          |
| 특징          | 간단하고 익숙함(기존 React 방식과 유사) | 더 유연하고 강력한 기능 지원                          |
| 대표 기능     | 동적 라우트, getStaticProps 등          | 레이아웃 중첩, 서버 컴포넌트, 로딩 UI, 병렬 라우트 등 |
| 추천 여부     | 유지보수 중(권장 X)                     | Next.js 15부터 기본 권장 방식                         |

- pages router
  - export default function Page() 형식으로 구성
  - 각 파일은 하나의 페이지 컴포넌트
  - SSR/SSG 함수는 getStaticProps, getServerSideProps 등으로 처리

- app router
  - page.js 각 세그먼트의 페이지
  - layout.js 해당 세그먼트 이하의 모든 페이지에 공통 레이아웃 적용
  - 추가 기능: loading.js, error.js, not-found.js, route groups, parallel routes 등

**App Router의 강력한 기능들**
기능 | 설명
|---|---|
중첩 레이아웃 | 여러 레벨의 layout.js 파일을 통해 레이아웃을 계층적으로 구성 가능
서버 컴포넌트(RSC) | 서버에서만 렌더링되는 컴포넌트로 성능 최적화 가능(React Server Component)
로딩 UI | 페이지 전환 중 보여 줄 loading.js 파일 제공
여러 UI | 특정 경로에서만 발생하는 에러를 처리할 error.js 제공
병렬 라우팅 | 하나의 경로 안에서 탭 같은 독립적인 뷰를 병렬로 렌더링 가능

**프로젝트 별 추천 방식**
상황 | 추천 방식
|---|---|
새 프로젝트 시작 | App Router (app 디렉토리 기반)
기존 프로젝트 유지보수 | pages/ 계속 사용 가능하지만, 점차 마이그레이션 필요
React처럼 수동 라우팅이 필요한 경우 | React + react-router-dom 사용 가능(Next.js는 자동 라우팅이 기본)

### Linking and Navigating

**Introduction**

- Next.js에서 경로(route)는 기본적으로 서버에서 렌더링 됨
- 따라서 클라이언트는 새 경로를 표시하기 전 서버의 응답을 기다려야 하는 경우가 많음
- Next.js에는 prefetching, streaming 그리고 client-side transitions(클라이언트 사이드 전환)기능이 기본 제공되어 네비게이션 속도가 빠르고 반응성이 뛰어남

**1. How navigation works(네비게이션 작동 방식)**

- Next.js에서 네비게잇녀이 어떻게 작동하는지 이해하려면 다음 개념에 익숙해지는 것이 좋음
  - Server Rendering(서버 렌더링)
  - Prefetching(프리페칭)
  - Streaming(스트리밍)
  - Client-side transitions(클라이언트 축 전환)

**1-1. Server Rendering(서버 렌더링)**

- Next.js에서 레이아웃과 페이지는 기본적으로 React 서버 컴포넌트
- 초기 네비게이션 및 후속 네비게이션 할 때, 서버 컴포넌트 페이로드는 클라이언트로 전송되기 전 서버에서 생성됨
- 서버 렌더링에는 발생 시점에 따라 두가지 유형이 있음
  - 정적 렌더링(또는 사전 렌더링)은 빌드 시점이나 재검증 중에 발생하며, 결과는 캐시(cache)됨 <small>#재검증을 사용하면 전체 애플리케이션을 다시 빌드하지 않고도 캐시 항목을 업데이트 할 수 있음</small>
  - 동적 렌더링은 클라이언트 요청에 대한 응답으로 요청 시점에 발생

- 서버 렌더링의 단점은 클라이언트가 새 경로를 표시하기 전에 서버의 응답을 기다려야 한다는 것
- Next.js는 사용자가 방문할 가능성이 높은 경로를 미리 가져오고(prefetching), 클라이언트 축 전환(client-side transitions)을 수행하여 지연 문제를 해결

**# 알아두면 좋은 점**

- 최초 방문을 위해 HTML이 생성됨
- 일반적인 React 앱은 클라이언트 사이드 렌더링(CSR)만 사용하면, 처음 페이지를 방문할 때는 빈 HTML + JAvaScript 파일만 내려주고, 브라우저가 JS를 실행해야 화면이 렌더링 됨
- 하지만 Next.js에서는:
  - 사용자가 특정 URL을 처음 방문하면(initial visit) 서버가 해당 페이지의 HTML을 미리 생성해서 브라우저에 전달
  - 따라서 브라우저는 JS 실행 전에도 즉시 보이는 HTML 뼈대 + 콘텐츠를 표시할 수 있음
  - 이후에 React가 하이드레이션(hydration) 과정을 거쳐 상호작용이 가능해짐
- 즉 "초기 방문 시에도 HTML을 생성해서 내려주기 때문에, 사용자 경험(UX)이 좋아지고 SEO(Search Engine Optimization:검색 엔진 최적화)에도 유리하다"는 의미

**1-2. Prefetching(프리페칭: 미리 가져오기)**

- 프리페칭은 사용자가 해당 경로로 이동하기 전에 백그라운드에서 해당 경로를 로드하는 프로세스
- 사용자가 링크를 클릭하기 전에 다음 경로를 렌더링하는 데 필요한 데이터가 클라이언트 측에 이미 준비되어 있기 때문에 애플리케이션에서 경로 간 이동이 즉각적으로 느껴짐
- Next.js는 `<Link>`컴포넌트와 연결된 경로를 자동으로 사용자 뷰포트에 미리가져옴
- `<a>`를 사용하면 프리페칭을 하지 않음

- 경로의 어느 정도를 프리페칭할지는 정적 경로인지 동적 경로인지에 따라 달라짐
  - 정적 경로: 전체 경로가 프리페칭
  - 동적 경로: 프리페치를 건너 뛰거나, loading.tsx가 있ㄴ느 경우 경로가 부분적으로 프리페칭됨

- Next.js는 동적 라우팅을 건너뛰거나 부분적으로 프리페칭하는 방법으로 사용자가 방문하지 않을 수도 있는 경로에 대한 서버의 불필요한 작업을 방지
- 그러나 네비게이션 전에 서버 응답을 기다리면 사용자에게 앱이 응답하지 않는다는 인상을 줄 수도 있음
- 동적 경로에 대한 네비게이션 환경을 개선하려면 스트리밍을 사용할 수 있음

**1-3. Streaming**

- 스트리밍을 사용하면 서버가 전체 경로가 렌더링될 때까지 기다리지 않고, 동적 경로의 일부가 준비되는 즛기 클라이언트에 전송할 수 있음
- 즉, 페이지의 일부가 아직 로드 중이더라도 사용자는 더 빨리 콘첸트를 볼 수 있음
- 동적 경로의 경우, 부분적으로 미리 가져올 수 있다는 뜻
- 즉, 공유 레이아웃과 로딩 스켈레톤을 미리 요청할 수 있음
- 스트리밍을 사용하려면 라우팅 폴더에 loading.tsx 파일을 생성

- Next.js는 내부적으로 page.tsx 콘텐츠를 `<Suspense>` 경계로 자동 래핑
- 미리 가져온 대체 UI는 경로가 로드되는 동안 표시되고, 준비가 되면 실제 콘텐츠로 대체됨

- 알아두면 좋은 점: `<Suspense>`를 사용하면 중첩된 컴포넌트에 대한 로딩 UI를 만들 수도 있음
- loading.tsx의 이점:
  - 사용자에게 즉각적인 네비게이션과 시각적 피드백을 제공
  - 공유 레이아웃은 상호 작용이 가능하며, 네비게이션은 중단할 수 있음
  - 개선된 핵심 웹 핵심 지표: TTFB, FCP, 및 TTI

- 네비게이션 환경을 더욱 개선하기 위해 Next.js는 `<Link>` 컴포넌트를 사용하여 클라이언트 축 전환을 수행

<small>
* Web Vitals: 웹사이트의 사용자 경험을 측정하고 개선하기 위한 구글의 핵심 성능 지표
* Core Web Vitals: 페이지 로딩 성능, 상호작용 반응성, 시각적 안정성을 측정하는 핵심 지표
</small>

**Core Web Vitals(웹 성능 지표)**

- Next.js 공식 문서에서 이야기하는 TTFB, FCP, TTI 과거에 주로 사용하던 레거시 지표
- "기본적인 준비가 되었는가?"를 측정
- 이 지표들은 웹페이지가 기술적으로 로드되는 순서대로 시간을 측정

- TTFB(Time To First Byte): 네트워크와 서버의 성능을 나타냄. 이 시간이 길면 서버가 느리거나 네트워크 연결에 문제가 있는 것
- FCP(First Contentful Paint): 사용자가 "아, 페이지가 로딩되기 시작하는구나"라고 인지하는 순간. 하얀 화면에서 무언가 처음 뜰 때까지의 시간
- TTI(Time To Interactive): 페이지가 완전히 똑똑해진 시점. 버튼을 눌렀을 때 버벅대지 않고 정상 작동할 수 있는 준비가 완료된 시간
- 참고: 최신 성능 측정에서는 TTI의 중요도가 낮아지고 TBT(Total Blocking Time)나 INP로 대체되는 추세

- LCP(Largest Contentful Paint): 뷰포트 내에서 가장 큰 페이지 요소(큰 텍스트 블록, 이미지 또는 비디오)를 표시하는 데 걸리는 시간 <small># 뷰포트: 웹페이지가 사용자가 별도의 스크롤 동작 없이 볼 수 있는 영역</small>
- FID(First Input Delay): 사용자가 웹페이지와 상호작용을 시도하는 첫 번째 순간부터 웹페이지가 응답하는 시간
- CLS(Cumulative Layout Shift): 방문자에게 콘텐츠가 얼마나 불안정한 지 측정한 값. 페이지에서 갑자기 발생하는 레이아웃의 변경이 얼마나 일어나는지를 측정. 즉, 레이아웃 이동(Layout Shift) 빈도를 측정

**# 레이아웃 이동이 발생하는 원인**

1. 치수가 없는 이미지
2. 크기가 정의되지 않은 광고, Embed 및 iframe
3. 동적 콘텐츠

**# Shared layout remain interactive and navigation is interruptible**
[Shared layouts remain interactive]

- Next.js App Router에서는 layout.tsx가 여러 페이지 간에 공유됨
  - 예: `/blog/page.tsx`와 `/blog/[slug]/page.tsx` 모두 `blog/layout.tsx`를 공유
- 페이지 이동 시 layout.tsx는 다시 리렌더링되지 않고 그대로 유지되기 때문에 사이드바, 네비게이션 메뉴, 음악 플레이어 같은 UI가 새 페이지 로딩 중에도 계속 동작

[navigation is interruptible]

- Next.js는 페이지 이동 시 새로운 데이터를 불러오는데, 그 사이에 사용자가 다른 네비게이션 동작을 하면 이전 로딩을 취소 해 줌
- 즉, 네트워크 요청이나 렌더링이 진행 중이라도 사용자가 다시 클릭하면 이전 요청은 중단되고 새로운 요청만 실행됨

즉 레이아웃은 페이지 전환 중에도 계속 동작하고, 페이지 이동이 진행 중이어도 다른 이동 요청이 들어오면 취소 가능하다는 의미

**1-4. Client-side transitions(클라이언트 축 전환)**

- 일반적으로 서버 렌더링 페이지로 이동하면 전체 페이지가 로드
  - 이로 인해 state가 삭제되고, 스크롤 위치가 재설정되며, 상호작용이 차단됨
- Next.js는 `<Link>` 컴포넌트를 사용하는 클라이언트 축 전환을 통해 이를 방지. 페이지를 다시 로딩하는 대신 다음과 같은 방법으로 콘텐츠를 동적으로 업데이트
  - 공유 레이아웃과 UI를 유지
  - 현재 페이지를 미리 가져온(prefetching) 로딩 상태 또는 사용 가능한 경우 새 페이지로 바꿈
- 클라이언트 축 전환은 서버에서 렌더링된 앱을 클라이언트에서 렌더링된 앱처럼 느껴지게 하는 요소
- 또한 프리페칭 및 스트리밍과 함께 사용하면 동적 경로에서도 빠른 전환이 가능

**2. 전환을 느리게 만드는 요인은 무엇인가**

- Next.js는 최적화를 통해 네비게이션 속도가 빠르고 반응성이 뛰어남
- 하지만 특정 조건에서는 전환 속도가 여전히 느릴 수 있음

**2-1. 동적 경로 없는 loading.tsx**

- 동적 경로로 이동할 때 클라이언트는 결과를 표시하기 전에 서버의 응답을 기다려야 함
  - 이로 인해 사용자는 앱이 응답하지 않는다는 인상을 받을 수 있음
- 부분 프리페칭을 활성화하고, 즉시 네비게이션을 트리고하고, 경로가 렌더링되는 동안 로딩 UI를 표시하려면 동적 경로에 loading.tsx를 추가하는 것이 좋음
- 알아두면 좋은 정보: 개발 모드에서 Next.js 개발자 도구를 사용하여 경로가 정적인지 동적인지 확인할 수 있음

**2-2. 동적 세그먼트 없는 generateStaticParams**

- 동적 세그먼트는 사전 렌더링될 수 있지만, generateStaticParams가 누락되어 사전 렌더링되지 않는 경우, 해당 경로는 요청 시점에 동적 렌더링으로 대체됨
- generateStaticParams를 추가하여 빌드 시점에 경로가 정적으로 생성되도록 함

**# generateStaticParams를 사용하지 않는 경우**

```tsx
// generateStaticParams가 없는 경우
// blog2의 동적 라우트로 각 포스트의 slug에 대응하는 페이지를 렌더링
// 이 라우트는 generateStaticParams를 사용하지 않으므로 빌드타임이 아닌 런타임에
// params가 전달됨. App Router에서는 params가 Promise로 전달될 수 있으니
// 안전하게 사용하려면 await params로 값을 해제해야 함

import { posts } from "../posts";

export default async function Posts({
  params,
}: {
  // 런타임에서 전달되는 params는 Promise 형태일 수 있음
  params: Promise<{ slug: string }>;
}) {
  // params를 await하여 실제 slug값을 얻음
  // (generateStaticParams가 없는 경우 런타임에서 슬러그를 해석하기 때문)
  const { slug } = await params; //params 해제
  const post = posts.find((p) => p.slug === slug);

  // 포스트를 찾지 못하면 간단한 404 메세지 반환
  // 실제 프로젝트에서는 Next.js의 notFound()를 호출하거나
  // 커스텀 404 컴포넌트를 렌더링하는 편이 좋음
  if (!post) {
    // 404 처리
    return <h1>게시글을 찾을 수 없습니다.</h1>;
  }

  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.content}</p>
    </article>
  );
}
```

---

## 9월 23일(4주차)

### Link Component

Link Component 기본 사용법

- API Reperence > Component > Link Component의 설명
- `<Link>`는 HTML `<a>` 요소를 확장하여 프리페칭(prefetching)과 라우트 간 클라이언트 사이드 네비게이션 기능을 제공하는 React 컴포넌트
- Next.js에서 라우트 간 이동을 위해 주로 사용되는 방법

```tsx
import Link from "next/link";

export default function Page() {
  return <Link href="/dashboard">Dashboard</Link>;
}
```

다음과 같은 prop을 <Link>컴포넌트에 전달할 수 있음
Prop | Example | Type | Required
|---|---|---|---|
href | href="/dashboard" | String or Objext | yes
replace | replace={false} | Boolean | -
scroll | scroll={false} | Boolean | -
prefetch | prefetch={false} | Boolean, "auto", or null | -
onNavigate | onNavigate={(e) => {}} | Function | -
transitionTypes | transitionTypes={['slide-in']} | string[] | -

이동할 경로 또는 URL을 prop으로 전달

### Layout and Pages

Creating a nested route(중첩 라우트 만들기)

- 중첩 라우트는 다중 URL 세그먼트로 구성된 라우트
- 예를 들어, /blog/[slug]경로는 세 개의 세그먼트로 구성
  - /(Root Segment)
  - blog(Segment)
  - [slug](Leaf Segment)

  [Next.js에서]
  - 폴더는 URL 세그먼트에 매핑되는 경로 세그먼트를 정의하는데 사용됨 #즉 폴더가 URL 세그먼트가 된다는 의미
  - 파일(예:page 및 layout)은 세그먼트에 표시되는 UI를 만드는 데 사용됨
  - 폴더를 중첩하면 중첩된 라우트를 만들 수 있음

- 예를 들어 /blog에 대한 경로를 추가하려면 app 디렉토리에 blog라는 폴더를 만들고
- /blog에 공개적으로 엑세스할 수 있도록 하려면 page.tsx 파일을 추가

- 폴더를 계속 중첩하여 중첩된 경로를 만들 수 있음
- 예를 들어 특정 블로그 게시물에 대한 경로를 만드려면 blog 안에 새 [slug] 폴더를 만들고 page 파일을 추가
- 폴더 이름을 대괄호(예:[slug])로 묶으면 데이터에서 여러 페이지를 생성하는데 사용되는 동적 경로 세그먼트가 생성됨

[slug]의 이해

- slug는 사이트의 특정 페이지를 쉽게 읽을 수 있는 형태로 식별하는 URL의 일부
- 문서의 경로 /blog/[slug]의 [slug] 부분은 불러올 데이터의 key를 말함
- 따라서 데이터에는 slug key가 반드시 있어야 함
- [slug]는 반드시 slug일 필요는 없음. 단, [foo]라고 했다면 데이터에 반드시 foo key(필드)가 있어야 함.

- async function: 함수를 async로 선언해야 내부에서 await을 쓸 수 있음
- await을 사용하는 이유는 서버의 데이터를 읽어올 때 타임 딜레이에 의한 오류를 방지하기 위해서
- 매개변수 구조({params}): Next.js가 페이지를 호출할 때는 props 객체로 {params, searchParams, ...} 같은 값을 넘겨주는데, 여기서 params 만 구조 분해로 받고 있음
- 타입{params: Promise<{slug:string}>}: TypeScript 타입 선언
- params가 Promise(비동기 값)임을 명시하고 있음
- await params는 params가 가리키는 Promise를 해제(reslove)해서 실제 객체 {slug: "..."}를 얻음

- 데이터 소스가 크다면 .find는 O(n)이므로 DB쿼리로 바꿔야 함
  - O(n)은 알고리즘의 시간 복잡도가 입력 데이터의 크기 n에 비례하여 시간이나 메모리 사용량이 선형적으로 증가하는 것을 의미

Nesting layouts(중첩 레이아웃)

- 기본적으로 폴더 계층 구조의 레이아웃도 중첩되어 있음
- 즉, 자식 prop을 통해 지식 레이아웃을 감싸게 됨
- 특정 경로 세그먼트(폴더) 안에 레이아웃을 추가하여 레이아웃을 중첩할 수 있음
- 예를 들어 /blog 경로에 대한 레이아웃을 만드려면 blog 폴더 안에 새 레이아웃 파일을 추가

Creating a dynamic segment(동적 세그먼트 만들기)

- 동적 세그먼트를 사용하면 데이터에서 생성된 경로를 만들 수 있음

Rendering with search params(검색 매개변수를 사용한 렌더링)

- 서버 컴포넌트 page에서는 searchParams prop을 사용하여 검색 매개변수에 엑세스할 수 있음

- 무엇을 언제 사용해야 하나
  - 페이지에 대한 데이터를 로드하기 위해 검색 매개변수가 필요한 경우(예: 페이지 매김, 데이터베이스에서 필터링) searchParams prop을 사용
  - 검색 매개변수가 클라이언트에서만 사용되는 경우(예: props를 통해 이미 로딩된 목록을 필터링하는 경우) useSearchParams를 사용
  - 콜백이나 이벤트 핸들러에서 new URLSearchParams(window.location.search)를 사용하여 리렌더링을 하지 않고도 검색 매개변수를 읽어올 수 있음

searchParams란

- URL의 쿼리 문자열을 읽는 방법
- 예시 URL: /product?category=shoes&page=2
- 여기서 category=shoes, page=2가 search parameters
- searchParams는 컴포넌트의 props로 전달되어, 내부적으로는 URLSearchParams 처럼 작동

왜 "동적 렌더링"이 되는가

- Next.js에서 페이지는 크게 정적 또는 동적으로 렌더링 될 수 있음
- searchParams는 요청이 들어와야만 값을 알 수 있기 때문에, Next.js는 이 페이지를 정적으로 미리 생성할 수 없고, 요청이 올 때마다 새로 렌더링해야 함
- 따라서 해당 페이지는 자동으로 동적 렌더링으로 처리됨
- 즉 searchParams를 사용하는 순간 Next.js는 "정적으로 미리 만들 수 없겠다" 라고 판단

동적 vs 정적 렌더링 비교
항목 | 동적 렌더링 | 정적 렌더링
|---|---|---|
예시 | /about, /blog (미리 생성됨) | /product?page=2 (요청 시 생성)
장점 | 빠름, 캐싱 가능 | 유연함, 쿼리나 요청 기반 응답 가능
searchParams 사용 | 불가능 | 가능

Route 방식 비교

1. React vs Next.js 라우팅 방식의 차이

| 항목             | React(기본)                                | Next.js                                                                             |
| ---------------- | ------------------------------------------ | ----------------------------------------------------------------------------------- |
| 라우팅 방식      | 수동(사용자가 직접 설정)                   | 자동(폴더/파일 기반)                                                                |
| 라우터 도구      | react-router-dom 같은 외부 라이브러리 필요 | 자체 내장된 파일 기반 라우팅 시스템                                                 |
| 라우트 정의 방식 | 코드에서 직접 `<Route>`로 정의             | 파일/폴더 이름으로 라우트가 자동 매핑됨                                             |
| 예시             | `<Route path="/about" element={<ABOUT/>}>` | pages/about.js -> about 경로 자동 생성, app/about/page.tsx -> /about 경로 자동 생성 |

- React는 기본적으로 라우팅 기능이 없기 때문에, 직접 라우터 라이브러리를 설치해 라우팅을 설정해야 함
- Next.js는 자체적으로 라우팅 시스템을 내장하고 있음

---

## 9월 16일(3주차)

[라우팅 그룹 및 비공개 폴더]

- 라우트 그룹을 사용하여 URL을 변경하지 않고 코드를 정리할 수 있음
- 라우팅되지 않는 파일들은 \_folder라는 비공개 디렉토리에 함께 저장

| Path                           | URL Pattern | Notes                                            |
| ------------------------------ | ----------- | ------------------------------------------------ |
| app(maketing)/page.tsx         | /           | URL에서 제외된 그룹                              |
| app(shop)/cart/page.tsx        | /cart       | (shop)내에서 레이아웃 공유                       |
| app/blog/\_components/Post.tsx | -           | 라우팅 대상 아님: UI 유틸리티를 위한 안전한 공간 |
| app/blog/data.ts               | -           | 라우팅 대상 아님: 유틸리티를 위한 안전한 공간    |

[병렬 및 가로채기 라우팅]

- 이러한 기능은 슬롯 기반 레이아웃이나 모달 라우팅과 같은 특정 UI 패턴에 적합
- 부모 레이아웃에서 렌더링되는 명명된 슬롯(named slots)에는 @slot을 사용
- 인터셉트 패턴을 사용하면 URL을 변경하지 않고도 현재 레이아웃 내에서 다른 경로를 렌더링할 수 있음
- 예를 들면 목록 위에 모달 형태로 상세 보기를 표시할 때 사용할 수 있음

| Pattern(docs)  | Meaning                       | 일반적인 사용 사례                   |
| -------------- | ----------------------------- | ------------------------------------ |
| @folder        | 명명된 슬롯 (Named slot)      | 사이드바 + 메인 콘텐츠               |
| (.)folder      | 동일 레벨 가로채기(Intercept) | 모달에서 형제 라우트 미리보기        |
| (..)folder     | 한 레벨 위에서 가로채기       | 부모의 자식 라우트를 오버레이로 열기 |
| (..)(..)folder | 두 레벨 위에서 가로채기       | 깊게 중첩한 오버레이                 |
| (...)folder    | 루트에서 가로채기             | 현재 뷰에 임의의 라우트 표시         |

Open Graph Protocol

- 웹사이트나 페이스북, 인스타그램, X, 카카오톡 등에 링크를 전달할 때 "미리보기"를 생성하는 프로토콜
- Open Graph Protocl이 대표적인 프로토콜
- 페이스북이 주도하는 표준화 규칙으로 대부분의 SNS 플랫폼에서 활용되고 있음
- 모든 플랫폼이 동일한 방식으로 오픈 그래프를 처리하는 것은 아님
- 웹페이지의 메타 태그에 선언

Organizing your project(프로젝트 구성하기)

- Next.js는 프로젝트 파일을 어떻게 구성하고 어디에 배치할지에 대한 제약이 없음
- 하지만 프로젝트를 체계적으로 구성하는데 도움이 되는 몇가지 기능을 제공

[component의 계층 구조]

- 특수 파일에 정의된 component는 특정 계층 구조로 렌더링 됨
  - layout.js
  - template.js
  - error,js(React 오류 경계)
  - loading.js(리엑트 서스펜스 경계)
  - not-found.js(React 오류 경계)
  - page.js 또는 중첩 layout.js
  ```
  <Layout>
    <Template>
      <ErrorBoundary fallback={<Error />}>
        <Suspense fallback={<Loading />}>
          <ErrorBoundary fallback={<NotFound />}>
            <Page />
          </ErrorBoundary>
        </Suspense>
      </ErrorBoundary>
    </Template>
  </Layout>
  ```

Layout과 template의 차이

- 유사한 기능을 갖고 있지만 동작 방식에 차이가 있음

| 파일         | 특징                  | 상태/DOM 유지  | 사용 사례                           |
| ------------ | --------------------- | -------------- | ----------------------------------- |
| layout.tsx   | 경로별 공유 레이아웃  | 유지됨(정적)   | 네비게이션, 사이드바, 공통 레이아웃 |
| template.tsx | 매번 새 인스턴스 생성 | 초기화됨(동적) | 페이지별로 초기화가 필요한 경우     |

[코로케이션] Colocation

- 파일 및 폴더를 기능별로 그룹화하여 프로젝트의 구조를 명확하게 정의하는 것
  - app 디렉토리에서 중첩된 폴더는 라우팅 구조를 정의
  - 각 폴더는 URL의 해당 세그먼트에 맵핑되는 라우팅 세그먼트를 나타냄
  - 그러나 폴더를 통해 라우트 구조가 정의되도 해당 라우트 세그먼트에 page.js 또는 route.js파일이 추가되기 전까지는 외부에서 해당 라우트에 접근할 수 없음.
- 경로가 공개적으로 접근 가능하게 설정되더라도 클라이언트에게는 반환 되거나 전송되는 콘텐츠만 전달됨
- 이것은 프로젝트 파일을 app 디렉토리의 라우팅 세그먼트 안에 안전하게 배치하여 실수로 라우팅 디지 않도록 할 수 있음

- 알아두면 좋은 점: 프로젝트 파일을 app 폴더에 함께 저장할 수는 있지만 꼭 그럴 필요는 없음, 원한다면 app 디렉터리 외부에 보관할 수도 있음
- 이런 문제들을 모두 경험하기 때문에 Next.js에서도 src 디렉토리 사용을 권장하고 있음

[비공개 폴더]

- 비공개 폴더는 폴더 앞에 밑줄을 붙여서 만들 수 있음 \_folderName
- 이 것은 해달 폴더가 비공개로 구현되는 세부 사항이기 때문에 라우팅 시스템에서 고려되어서는 안 되며, 따라서 해당 폴더와 모든 하위 폴더가 라우팅에서 제외됨을 나타냄

- app 디렉토리 파일은 기본적으로 안전하게 코로케이션 될 수 있으므로, 코로케이션에 비공개 폴더는 불필요,. 하지만 다음과 같은 경우에는 유용할 수 있음
  - UI 로직과 라우팅 로직을 분리
  - 프로젝트와 Next.js 생태계 전반에서 내부 파일을 일관되게 구성
  - 코드 편집기에서 파일을 정렬하고 그룹화
  - 향후 Next.js 파일 규칙과 관련된 잠재적인 이름 충돌을 방지
- 알아두면 좋은 점:
  - 프레임워크 규칙은 아니지만, 동일한 밑줄 패턴을 사용하여 비공개 폴더 외부의 파일을 "비공개"로 표현하는 것도 고려할 수 있음
  - 폴더 이름 앞에 %5F(밑줄로 URL 인코딩된 형태)를 접두사로 붙여 밑줄로 시작되는 URL 세그먼트를 만들 수 있음
  - 비공개 폴더를 사용하지 않는 경우, 예상치 못한 이름 충돌을 방지하기 위해 Next.js의 특수 파일 규칙을 아는 것이 좋음

[라우팅 그룹]

- 폴더를 괄호로 묶어 라우팅 그룹을 만들 수 있음(folderName)
- 이 것은 해당 폴더가 구성 목적으로 사용되는 것을 의미하며, 라우터의 URL 경로에 포함되지 않아야 함

- 라우팅 그룹은 다음과 같은 경우에 유용
  - 사이트 섹션, 목적 또는 팀별로 라우트를 구성
    - 예: 마케팅 페이지, 관리 페이지 등
  - 동일한 라우팅 세그먼트 수준에서 중첩 레이아웃 활성화:
    - 공통 세그먼트 안에 여러 개의 루트 레이아웃을 포함시켜 여러 개의 중첩 레이아웃 만들기
    - 공통 세그먼트의 라우팅 하위 그룹에 레이아웃 추가

[src 디렉토리]

- Next.js는 애플리케이션 코드(app 포함)을 옵션으로 선택하는 src폴더 내에 저장할 수 있도록 지원
- 이를 통해 애플리케이션 코드와 주로 프로젝트 루트에 위치하는 프로젝트 설정 파일을 분리할 수 있음

### Layouts and Pages

Creating a page

- Next.js는 파일 시스템 기반 라우팅을 사용하기 때문에 폴더와 파일을 사용하여 경로를 정의할 수 있음
- page는 특정 경로에서 렌더링되는 UI
- page를 생성하려면 app 디렉토리에 page파일을 추가하고, React 컴포넌트를 default export 해야함

Creating a layout

- layout은 여러 페이지에서 공유되는 UI
- layout은 네비게이션에서 state 및 상호작용을 유지, 다시 렌더링 되지는 않음
- layout 파일에서 React 컴포넌트의 default export를 사용하여 layout을 정의할 수 있음
- layout 컴포넌트는 page 또는 다른 layout이 될 수 있는 children prop을 허용해야 함

- children은 컴포넌트 안에 감싸진 요소(컴포넌트)를 의미
- layout 컴포넌트를 만들 때 그 안에 들어갈 콘텐츠(children)를 받을 수 있게 해야하고, 그 컨텐츠는 page또는 layout 컴포넌트가 될 수도 있다는 의미

- 예를 들어, index 페이지를 자식으로 허용하는 레이아웃을 만드려면, app 디렉토리에 layout 파일을 추가
- 루트 레이아웃은 필수이며, html 및 body 태그를 포함해야 함

---

## 9월 9일(2주차)

### Installation

[프로젝트 수동 생성]

- 새로운 Next.js 앱을 수동으로 생성하려면 필요한 패키지를 설치해야 함
  > pnpm i next@latest react@latest react-dom@latest

[package.json 파일에 스크립트 추가]

- 등록한 스크립트는 애플리케이션 개발의 다양한 명령을 참조함
  - next dev: 개발 서버를 시작
  - next build: 프로덕션을 위한 애플리케이션 빌드
  - next start: 프로덕션 서버를 시작
  - next lint: ESLint를 실행
- 이제 turbopack이 기본 번들러. Webpack을 사용하려면 next dev --webpack 또는 next build -webpack을 실행하면 됨

[app 디렉토리 생성]

- Next.js는 file-system Routing을 사용. 즉 애플리케이션의 Routing은 파일을 어떻게 구성되는가에 따라 결정됨
- app 디렉토리를 생성하고, 그 안에 layout.tsx 파일을 생성. 이 파일은 루트 레이아웃이 됨
- 이 파일은 필수 파일이며 <html>과 <body> 태그를 포함해야 함

- 초기 콘텐츠로 사용할 홈 페이지 "app/page.tsx"를 생성
- 사용자가 애플리케이션의 루트(/)를 방문하면 layout.tsx() 및 page.tsx 두 문서 모두 렌더링 됨

오류 처리

- 문서의 지시대로만 처리하면 오류 발생
- 타입스크립트 환경이 아니기 때문
- 타입스크립트 환경에서 react와 react-dom을 사용할 수 있도록 타입 정의를 제공하는 패키지를 설치해야 함
  > pnpm add -D @types/react @types/react-dom
- 일반 설치와 -D 설치의 차이점

| 구분      | 일반설치(pnpm add <pkg>)                        | 개발용 설치(pnpm add -D <pkg>)                       |
| --------- | ----------------------------------------------- | ---------------------------------------------------- |
| 등록위치  | package.json 내 dependencies                    | package.json 내 devDependencies                      |
| 용도      | 실제 서비스 구동에 반드시 필요한 패키지         | 코드 빌드, 테스트, 린팅 등 개발할 때만 필요한 패키지 |
| 배포 환경 | 빌드 결과물에 포함되거나 프로덕션 서버에 설치됨 | --production 옵션 등으로 빌드/배포 시 제외 됨        |
| 대표 예시 | React, Vue, Express, Axios, Lodash 등           | TypeScript, ESLint, Pretter, Vite, Jest 등           |

이전 버전의 Next.js 프로젝트로 인식

- js나 jsx로 프로젝트를 진행하려고 해도 오류 발생
- 이런 경우 추가로 react를 import 해야 함

[알아두면 좋은 정보]

- 루트 레이아웃을 만드는 것을 잊어버린 경우, Next.js는 개발 서버를 실행할 때 자동으로 이 파일을 생성
- 프로젝트 루트에 있는 src폴더 아래로 app 폴더 전체를 이동

[public 디렉토리 생성 (선택 사항)]

- 이미지, 글 꼴 등의 정적 리소스를 저장하기 위한 public 디렉토리를 프로젝트 루트에 생성
- public 디렉토리를 생성하면 기본 URL(/)로 public 디렉토리 내부의 리소스를 참조할 수 있음
- 예를 들어 public/profile.png는 /profile.png와 같이 참조 가능

[개발 서버 실행]

1. 개발 서버를 시자갛려면 다음 명령을 실행 > pnpm dev
2. 명령을 실행한 후 locallhost:3000로 접속하면 App을 확인 가능(수동으로 접속해야 함)
3. app/page.tsx 파일을 편집하고 저장하면, 브라우저를 통해 업데이트된 결과 확인 가능

[TypeScript 설정] 최소 typeScript 버전: v5.1.0

- Next.js는 TypeScript를 기본적으로 지원
- 프로젝트에 TypeScript를 추가하려면 파일 확장자를 .ts 또는 .tsx로 바꾸고 next dev명령을 실행

[IDE 플러그인]

- Next.js에는 사용자 정의 TypeScript 플러그인과 유형 검사기가 포함되어 있음
- VS Code와 다른 코드 편집기에서 고급 유형 검사 및 자동 완성에 사용 가능

[import 및 모듈의 절대 경로 별칭 설정]

- Next.js에는 tsconfig.json 및 jsconfig.json 파일의 "paths" 및 "baseUrl" 옵션을 기본적으로 지원
- 이 옵션을 사용하면 프로젝트 디렉토리를 절대 경로로 별칭하여 모듈을 더 쉽고 깔끔하게 가져올 수 있음
- 별칭으로 import를 구성하려면 tsconfig.json 또는 jsconfig.json 파일의 baseUrl에 구성 옵션을 추가

[Next.js 앱 업그레이드]

- Next.js 버전을 최신 상태로 유지하는 것이 좋음
- 각 릴리스에는 새로운 기능과 함꼐 보안 패치, 버그 수정 및 성능 최적화가 포함되어 있으므로 최신버전을 유지하는 것이 좋음

자동 생성되는 항목

- package.json 파일에 scripts 자동 추가 / public 디렉토리
- TypeScript 사용(선택): tsconfig.json 파일 생성
- ESLint 설정(선택): eslintsrc.json 대신 eslint.config.mjs 파일 생성
- Tailwind CSS 사용(선택)
- src 디렉토리 사용(선택)
- App Router(선택), app/layout.tsx 파일 및 app/page.tsx
- Turbopack 사용(선택)
- import alias 사용(선택): No로 해도 tsconfig.json에 "path" 자동 생성
- 수동으로 프로젝트를 생성할 때 추가적으로 해야하는 작업을 자동으로 처리해줌

### 프로젝트 구조 및 구성

용어 정의

- 원문에는 route라는 단어가 자주 등장하고, 사전적 의미는 "경로"
- route는 "경로"를 의미하고, routing은 "경로를 찾아가는 과정"을 의미
- segment는 routing과 관련이 있는 directory의 별칭 정도로 이해하면 됨

[최상위 폴더]

- 최상위 디렉토리는 애플리케이션의 코드와 정적 자산을 구성하는 데 사용 됨

[최상위 파일]

- 최상위 파일은 애플리케이션 구성, 종속성 관리, 프록시 실행, 모니터링 도구 통합, 환경 변수 정의에 사용됨

[라우팅 파일]

- 경로를 노출할 페이지를 추가하고, 헤더, 네비게이션, 푸터와 같은 공유 UI 레이아웃을 추가할 수 있음
- 이 밖에 스켈레톤 로딩 화면을 추가하고, 오류 경계를 표시하는 오류화면을 추가하고, API 경로를 추가할 수 있음

[중첩 라우팅]

- 디렉토리는 URL 세그먼트를 정의
- 디렉토리를 중첩하면 세그먼트도 중첩
- 모든 수준의 레이아웃은 하위 세그먼트를 감쌈
- 페이지나 경로 파일이 존재하면 해당 경로는 공개됨

[동적 라우팅]

- 대괄호를 사용하여 세그먼트를 매개변수화 할 수 있음
- 단일 매개변수의 경우 [segment]를 사용
- 모든 값을 포괄하는 매개변수(catch-all)의 경우 [[...segment]]를 사용
- 선택적 포괄 매개변수의 경우 [[...segment]]를 사용
- params 속성을 통해 값에 접근할 수 있음

Next.js의 동적 라우팅

- Next.js의 동적 라우팅은 3가지로 구분됨
- 핵심적인 차이는 "하위 경로(Depth)를 어디까지 허용할 것인가"와 "동적 세그먼트가 없는 기본 경로를 처리할 수 있는가"에 있음

1. 일반 동적 라우팅
   - 디렉토리 구조: [slug]
   - 작동 방식: 1개의 특정 경로 세그먼트만 동적으로 매칭
2. Catch-all 라우팅
   - 디렉토리 구조: [...slug]
   - 작동 방식: 해당 경로 아래에 오는 모든 하위 경로(무한 Depth)를 하나의 배열로 전달하여 매칭
3. Optical Catch-all 라우팅
   - 디렉토리 구조: [[...slug]]
   - 작동 방식: Catch-all 라우팅과 같지만, 동적 파라미터가 없는 기본 경로(/ports) 까지도 매칭해 줌

---

## 9월 2일(1주차)

### pnpm vs npm

pnpm

- pnpm은 Performant(효율적인) NPM의 약자로 고성능 Node 패키지 매니저
- npm, yan과 같은 목적의 패키지 관리자이지만, 디스크 공간 낭비, 복잡한 의존성 관리, 느린 설치 속도 문제 개선을 위해 개발되었음
- 대표적인 특징
  1. 하드 링크 기반의 효율적인 저장 공간 사용: 패키지를 한 번만 설치하여 글로벌 저장소에 저장하고, 각 프로젝트의 node modules 디렉토리에는 설치된 패키지에 대한 하드 링크(또는 심볼럭 링크)가 생성됨
  2. 빠른 패키지 설치 속도: 이미 설치된 패키지는 다시 다운로드하지 않고 재사용하므로, 초기 설치뿐 만 아니라 종속성 설치 및 업데이트 할 때도 더 빠른 속도를 경험할 수 있음
  3. 엄격하고 효율적이 종속성 환리
  4. 다른 패키지 매니저의 비효율성을 개선한 패키지 관리자

pnpm으로 Next.js 프로젝트 생성

- $ pnpm create next-app@latest
  - npm의 npx 대신 pnpm create 사용
  - next-app 명령어 실제로 실행되는 것은 create-next-app
- $ cd my-app
- 서버 실행: $ pnpm dev

### Hard link vs Soft link

Hard link vs Symbolic link(Soft link)

- pnpm의 특징 중에 하드 링크를 사용해서 디스크 공간을 효율적으로 사용할 수 있다고 함
- 탐색기에서 npm과 pnpm 프로젝트의 node module의 용량을 확인하면 동일

[하드링크]

- 우리가 "파일"이라고 부르는 것은 세 부분으로 나뉘어 있음
  1. Directory Entry: 파일 이름과 해당 inode 번호를 매핑 정보가 있는 특수 파일
  2. inode: 파일 또는 디렉토리에 대한 모든 메타데이터를 저장하는 구조체(권한, 소유자 크기, 데이터 블록 위치 등)
  3. data blocks: 실제 데이터가 존재하는 영역
- 하드 링크를 생성하면 디렉토리 엔트리에 매핑 정보가 추가되어, 동일한 inode를 가리키게 함
- 따라서 원본과 하드링크는 완전히 동일한 파일
- 원본과 사본의 개념이 아님

- 디렉토리 엔트리에 있는 원본과 하드링크는 같은 inode를 창조하므로 데이터 블록을 100% 공유
- 따라서 원본이나 하드링크 중에서 하나만 삭제하면 디렉토리 엔트리에서 이름만 삭제됨
- link count가 0이 되지 않는 한 데이터는 남아 있음
- pnpm sotre에 저장된 페키지나, node modules/pnpm에 저장된 패키지나 동일한 파일을 참조하고 있음

- 그런데 탐색기에서 node modules의 속성을 보면 npm의 경우와 디스크 용량이 같아 보임
- 이 것은 탐색기의 특성상 그렇게 표시하기 때문
- pnpm으로 패키지를 설치하면 전역 store에 한 번만 저장
- 따라서 실제 디스크 사용은 중복되지 않음

[심볼릭 링크 (소프트 링크)]

- inode를 공유하지 않고, 경로 문자열을 저장해 두는 특수 파일
- 따라서 심볼릭 링크를 열면 내부에 적힌 "경로"를 따라가서 원본 파일을 찾음
- 원본이 삭제되면 심볼릭 링크는 끊어진 경로가 되므로 더 이상 사용할 수 없음
- 윈도우의 바로가기 파일과 비슷하게 생각할 수 있음

### Installation

- 빠르게 Next.js 프로젝트를 생성하고, 실행하려면 다음 순서대로 진행
  1. my-app이라는 이름의 Next.js 앱을 새로 생성
  2. cd my-app으로 프로젝트로 들어가서 개발 서버 시작
  3. http://localhost:3000 주소로 앱을 실행(서버 중지: Ctrl + C)
  ```terminal
  pnpm create next-app@latest my-app --yes
  cd my-app
  pnpm dev
  ```
- --yes 옵션은 저장된 기본 설정이나 기본값을 사용하여 프롬프트를 건너 뜀
- 기본 설정에서는 TypeScript, Tailwind CSS, ESLint, App Router 및 Turbopack이 활성화되며, 가져오기 별칭(@/\*) 사용 그리고 AGENTS.md 파일(CLADE.md에서 참조)을 통해 코딩 에이전트가 최신 Next.js 코드를 작성하도록 안내함

[시스템 요구 사항]

- 시작하기 전에 시스템이 다음 요구 사항을 충족하는지 확인 - 최소 Node.js 버전: Node.js 20.9 이상 - 운영체제: maOS, Windows(WSL 포함) Linux
  [지원되는 브라우저]
- Next.js는 별도의 설정 없이 최신 브라우저를 지원
- VS Code에서는 정식 통합 브라우저를 지원하기 시작

[CUI를 사용한 프로젝트 생성]

- Next.js 앱을 가장 빠르게 생성하는 방법은 create-next-app을 사용하는 것
- create-next-app은 모든 설정을 자동으로 해줌
- 프로젝트를 생성하려면 pnpm create next-app 명령어 실행
