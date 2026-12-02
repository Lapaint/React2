# 김민우 (202230305) - React2

## [2026-12-02] 14주차: Fetching Data (마무리) & CSS & Image/Font Optimization & Deploying

### 0. 오늘 한 일

- 시험 전 **마지막 수업**이었고, **실습은 진행하지 않고 슬라이드(문서) 내용을 설명 위주로 학습**함. (아래 "실습" 슬라이드는 수업에서 제시된 내용을 정리한 것임.)
- **Fetching Data 마무리**: 중복된 요청 제거 및 데이터 캐시(Drizzle ORM, better-sqlite3), **스트리밍**(`loading.tsx`, `<Suspense>`), **순차적/병렬 데이터 fetch**와 **사전 로딩(preload)** 패턴을 학습함.
- **07. CSS**: Tailwind CSS, CSS Modules, Global CSS, 외부 스타일시트, CSS 순서 지정 및 병합, 권장 사항, 개발 vs 프로덕션 차이를 학습함.
- **09. Image and Font Optimization**: `next/image`(로컬/원격 이미지, WebP), `next/font`(Google/local 글꼴)를 학습함.
- **10. Deploying(배포)**: Node.js 서버, Docker, 정적 내보내기, Adapters, 그리고 Vercel 배포를 학습함.

---

### 1. 중복된 요청 제거 및 데이터 캐시 (이어서)

- 데이터베이스 쿼리를 캐싱하는 `cache()` 예제를 **정상적으로 테스트하려면 2가지 패키지가 필요**함.

#### 1-1. `drizzle-orm`

- SQL 데이터베이스를 위한 **TypeScript 기반 ORM(Object-Relational Mapping, 객체-관계형 매퍼)** 패키지임.
- 타입 안전성, 자동화된 마이그레이션, 커스텀 데이터 모델 정의 기능을 제공함.
- SQL을 직접 작성하는 대신 **타입스크립트 코드로 데이터베이스를 더 쉽고 안전하게** 다룰 수 있게 해 줌.

#### 1-2. `better-sqlite3`

- Node.js 환경에서 **SQLite 데이터베이스와 상호 작용**하기 위한 빠르고 사용하기 쉬운 **동기식 라이브러리**임.
- 기존의 다른 SQLite 라이브러리보다 더 높은 성능과 속도를 제공함.
- 비동기 함수 호출 없이 간단하게 데이터베이스 작업을 할 수 있도록 설계됨.

> 이 예제는 데이터베이스 연결 설정과 `posts` 테이블 정의가 있어야 동작하므로, 실행하지 않고 **설명만** 진행함.

---

### 2. 스트리밍 (Streaming)

#### 2-1. 개요와 주의사항

- **경고(Warning)**: 아래 내용은 애플리케이션에서 **`cacheComponents` config 옵션이 활성화되어 있다고 가정**함. 이 플래그는 Next.js 15 Canary에서 도입됨.
  - Next.js의 별칭은 `latest`와 `canary` 두 가지가 있음.
  - `latest`는 현재 가장 최신 **안정 버전**, `canary`는 안정화 직전의 **최신 개발 버전**을 의미함.
- 서버 컴포넌트에서 **`async`/`await`를 사용하는 경우 Next.js는 동적 렌더링을 선택**함.
  - 즉, 모든 사용자 요청에 대해 서버에서 데이터를 가져와서 렌더링함.
  - 데이터 요청 속도가 느린 경우, **모든 데이터를 가져올 때까지 전체 경로의 렌더링이 차단**됨.
- 초기 로드 시간과 사용자 경험을 개선하려면 **스트리밍**을 사용하여 페이지의 HTML을 더 작은 단위의 블록으로 나누고, 점진적으로 서버에서 클라이언트로 해당 블록을 전송할 수 있음.
- 애플리케이션에서 스트리밍을 구현하는 방법은 두 가지임.
  1. `loading.tsx` 파일로 페이지 감싸기
  2. `<Suspense>`로 컴포넌트 감싸기

#### 2-2. `loading.tsx`를 사용하는 방법

- 데이터를 가져오는 동안 **전체 페이지를 스트리밍**하려면, `page`와 **같은 디렉토리에 `loading.tsx` 파일을 생성**함.
- 예를 들어 `app/blog/page.tsx`를 스트리밍하려면 `app/blog` 디렉토리 안에 `loading.tsx`를 추가하면 됨.

```tsx
// app/blog/loading.tsx
export default function Loading() {
  // Define the Loading UI here
  return <div>Loading...</div>
}
```

- 사용자는 page가 렌더링되는 동안 **레이아웃과 로딩 상태를 즉시 확인**할 수 있고, 렌더링이 완료되면 **새 콘텐츠가 자동으로 교체**됨.
- `loading.tsx`는 `layout.tsx` 내부에 중첩되며, **`page.tsx` 파일과 그 아래의 모든 자식 파일들을 `<Suspense>`로 자동 래핑**함.

```tsx
// 컴포넌트 계층 구조 (자동으로 이렇게 감싸짐)
<Layout>
  <Header />
  <SideNav />
  <Suspense fallback={<Loading />}>
    <Page />
  </Suspense>
</Layout>
```

- 이 방법은 **경로 세그먼트(layout 및 page) 단위**에는 효과적이지만, **더 세분화된 스트리밍**을 위해서는 `<Suspense>`를 사용할 수 있음.

#### 2-3. `<Suspense>`를 사용하는 방법

- `<Suspense>`는 page의 **어떤 부분을 스트리밍할지 더욱 세부적으로 설정**할 수 있음.
- 예를 들어 `<Suspense>` 경계를 벗어나는 모든 페이지 콘텐츠는 **즉시 표시**하고, 경계 안에 있는 블로그 게시물 목록은 **스트리밍**할 수 있음.

```tsx
// app/blog/page.tsx (문서 예시)
import { Suspense } from 'react'
import BlogList from '@/components/BlogList'
import BlogListSkeleton from '@/components/BlogListSkeleton'

export default function BlogPage() {
  return (
    <div>
      {/* This content will be sent to the client immediately */}
      <header>
        <h1>Welcome to the Blog</h1>
        <p>Read the latest posts below.</p>
      </header>
      <main>
        {/* Any content wrapped in a <Suspense> boundary will be streamed */}
        <Suspense fallback={<BlogListSkeleton />}>
          <BlogList />
        </Suspense>
      </main>
    </div>
  )
}
```

- `blog` 페이지는 앞의 예제에서 사용했기 때문에, 이번 예제는 `blog2`로 작성해 보라고 안내됨.

#### 2-4. 의미 있는 로딩 상태 만들기

- **즉시 로딩 상태(instant loading state)** 는 탐색(접속) 후 사용자에게 즉시 표시되는 **대체 UI**임. `loading.jsx` 파일을 추가하여 폴더 내에 로딩 상태를 생성하는 것을 의미함.
- 최상의 사용자 경험을 위해 앱의 응답을 사용자가 쉽게 이해할 수 있도록 **의미 있는 로딩 상태를 디자인**하는 것이 좋음.
- 예를 들어 **스켈레톤과 스피너**를 사용하거나, 커버 사진·제목 등 향후 화면에 표시될 **작지만 의미 있는 요소**를 사용할 수 있음.
- 개발 중에는 **React Devtools**를 사용하여 컴포넌트의 로딩 상태를 미리 보고 검사할 수 있음.

| 구분 | 설명 (슬라이드 이미지 기준) |
|---|---|
| 스켈레톤 | 콘텐츠가 들어갈 **자리의 윤곽을 회색 막대(placeholder)** 로 먼저 보여주는 방식 |
| 스피너 | **빙글빙글 도는 원형/막대 등의 아이콘**(진행률 `0%` 표시 포함)으로 로딩 중임을 알려주는 방식 |

---

### 3. 데이터 fetch 예제 (순차 / 병렬 / 사전 로딩)

#### 3-1. 순차적 데이터 fetch

- 트리 구조 내 **중첩된 컴포넌트 각각이 자체 데이터를 가져올 때, 중복 요청이 제거되지 않으면 순차적 데이터 가져오기가 발생**하며 응답 시간이 길어짐.
- 슬라이드의 그림은 `RootLayout` → `DashboardLayout` → `SettingsPage`가 **Sequential(순차)** 일 때와 **Parallel(병렬)** 일 때의 시간 흐름을 비교한 것임. 순차는 앞의 요청이 끝나야 다음이 시작되어 총 시간이 길어지고, 병렬은 동시에 시작함.
- 한 번의 fetch가 **다른 하나의 fetch 결과에 따라 달라지는 경우** 이 패턴이 필요할 수 있음.
  - 예를 들어 `<Playlists>` 컴포넌트는 `<Artist>` 컴포넌트가 fetch를 완료한 후에 fetch를 시작함. `<Playlists>`가 `artistID` prop에 따라 달라지기 때문임.
- 사용자 경험을 개선하려면 React `<Suspense>`를 사용하여 **데이터를 가져오는 동안 fallback을 표시**해야 함. 이렇게 하면 스트리밍이 활성화되고, 순차적인 데이터 요청으로 인해 **전체 경로가 차단되는 것을 방지**할 수 있음.

```tsx
// app/artist/[username]/page.tsx (문서 예시)
export default async function Page({
  params,
}: {
  params: Promise<{ username: string }>
}) {
  const { username } = await params
  // Get artist information
  const artist = await getArtist(username)

  return (
    <>
      <h1>{artist.name}</h1>
      {/* Show fallback UI while the Playlists component is loading */}
      <Suspense fallback={<div>Loading...</div>}>
        {/* Pass the artist ID to the Playlists component */}
        <Playlists artistID={artist.id} />
      </Suspense>
    </>
  )
}

async function Playlists({ artistID }: { artistID: string }) {
  // Use the artist ID to fetch playlists
  const playlists = await getArtistPlaylists(artistID)

  return (
    <ul>
      {playlists.map((playlist) => (
        <li key={playlist.id}>{playlist.name}</li>
      ))}
    </ul>
  )
}
```

- 슬라이드에는 "**문서의 코드를 그대로 사용하면 오류가 발생하니 오류를 수정해 보라**"는 과제가 있었으나, 이번 시간에는 실습하지 않음.

#### 3-2. 병렬 데이터 fetch

- 경로 내의 데이터 요청이 **동시에 발생**할 때 병렬 데이터 가져오기가 발생함.
- 기본적으로 **레이아웃과 페이지는 병렬로 렌더링**되므로, 각 세그먼트는 가능한 한 빨리 데이터 fetch를 시작함.
- 그러나 **컴포넌트 내부에서 여러 개의 `async`/`await` 요청이 다른 요청 뒤에 배치되는 경우 순차적으로 처리**될 수 있음.
  - 예를 들어 `getAlbums`는 `getArtist`가 확인될 때까지 **차단**됨.

```tsx
// app/artist/[username]/page.tsx - 순차 처리되는 예
import { getArtist, getAlbums } from '@/app/lib/data'

export default async function Page({ params }) {
  // These requests will be sequential
  const { username } = await params
  const artist = await getArtist(username)
  const albums = await getAlbums(username)
  return <div>{artist.name}</div>
}
```

- **데이터를 사용하는 컴포넌트 외부에서 요청을 정의**하고, **`Promise.all` 등을 사용하여 함께 해결**함으로써 요청을 **병렬로 시작**할 수 있음.

```tsx
// app/artist/[username]/page.tsx - 병렬 처리
import Albums from './albums'

async function getArtist(username: string) {
  const res = await fetch(`https://api.example.com/artist/${username}`)
  return res.json()
}

async function getAlbums(username: string) {
  const res = await fetch(`https://api.example.com/artist/${username}/albums`)
  return res.json()
}

export default async function Page({
  params,
}: {
  params: Promise<{ username: string }>
}) {
  const { username } = await params
  const artistData = getArtist(username)
  const albumsData = getAlbums(username)

  // Initiate both requests in parallel
  const [artist, albums] = await Promise.all([artistData, albumsData])

  return (
    <>
      <h1>{artist.name}</h1>
      <Albums list={albums} />
    </>
  )
}
```

- 핵심은 `await`를 붙이지 않고 **먼저 두 요청(Promise)을 모두 시작**한 뒤, `Promise.all`로 한꺼번에 기다리는 것임.

> **알아두면 좋음**
> - `Promise.all`을 사용할 때 **하나의 요청이 실패하면 전체 작업이 실패**함.
> - 이 문제를 해결하려면 **`Promise.allSettled`** 메서드를 대신 사용할 수 있음.

#### 3-3. 데이터 사전 로딩 (preload)

- **차단 요청 전에 사전 로드(preload)하는 유틸리티 함수**를 만들어서 데이터를 미리 로드할 수 있음.
- `<Item>`은 `checkIsAvailable()` 함수에 따라 **조건부로 렌더링**됨.
- `checkIsAvailable()` 전에 `preload()`를 호출하면 `<Item />`의 **데이터 종속성을 미리 초기화**할 수 있음.
- `<Item />`이 렌더링될 때쯤이면 해당 데이터는 **이미 가져온 상태**임.

```tsx
// app/item/[id]/page.tsx
import { getItem, checkIsAvailable } from '@/lib/data'

export default async function Page({
  params,
}: {
  params: Promise<{ id: string }>
}) {
  const { id } = await params
  // starting loading item data
  preload(id)
  // perform another asynchronous task
  const isAvailable = await checkIsAvailable()

  return isAvailable ? <Item id={id} /> : null
}

export const preload = (id: string) => {
  // void evaluates the given expression and returns undefined
  // https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/void
  void getItem(id)
}

export async function Item({ id }: { id: string }) {
  const result = await getItem(id)
  // ...
}
```

- `void getItem(id)`는 `getItem(id)`를 **호출만 하고 결과(Promise)는 기다리지 않는** 방식임. 요청을 미리 출발시켜 두는 효과가 있음.

---

### 4. 07. CSS

#### 4-0. Introduction

- Next.js는 CSS를 사용하여 응용 프로그램의 스타일을 지정하는 여러 가지 방법을 제공함.
  - Tailwind CSS
  - CSS Modules
  - Global CSS
  - External Stylesheets
  - Sass (Guide)
  - CSS-in-JS (Guide)

#### 4-1. Tailwind CSS

- Tailwind CSS는 사용자 정의 디자인을 구축하기 위한 **저수준 유틸리티 클래스**를 제공하는 **유틸리티 우선(utility-first) CSS 프레임워크**임.
- 설치:

```bash
pnpm add -D tailwindcss @tailwindcss/postcss
```

- 프로젝트를 생성할 때 Tailwind CSS를 선택했으면 **별도의 설치는 필요 없음.**
- `postcss.config.mjs` 파일에 PostCSS 플러그인을 추가함. (이 파일도 이미 설정되어 있으므로 확인해 보라고 안내됨.)

```js
// postcss.config.mjs
export default {
  plugins: {
    '@tailwindcss/postcss': {},
  },
}
```

- 전역 CSS 파일에서 Tailwind를 가져옴.

```css
/* app/globals.css */
@import 'tailwindcss';
```

- 루트 레이아웃에서 CSS 파일을 가져옴.

```tsx
// app/layout.tsx
import './globals.css'

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  )
}
```

#### 4-2. CSS Modules

- CSS 모듈은 **고유한 클래스 이름을 생성하여 CSS의 범위를 로컬로 지정**함.
- 이를 통해 **이름 충돌에 대한 걱정 없이** 다른 파일에서 동일한 클래스를 사용할 수 있음.
- 사용을 시작하려면 **`.module.css` 확장자**가 있는 새 파일을 만들고, `app` 디렉토리의 컴포넌트로 가져옴.

```css
/* app/blog/blog.module.css */
.blog {
  padding: 24px;
}
```

```tsx
// app/blog/page.tsx
import styles from './blog.module.css'

export default function Page() {
  return <main className={styles.blog}></main>
}
```

#### 4-3. Global(전역) CSS

- 전역 CSS를 사용하여 **응용 프로그램 전체에 스타일을 적용**할 수 있음.
- `app/global.css` 파일을 만들고 루트 레이아웃으로 가져와 **애플리케이션의 모든 경로에 스타일을 적용**함. (RootLayout은 앞에서 작성한 것과 동일하고, `global.css`만 수정해 보라고 안내됨.)

```css
/* app/global.css */
body {
  padding: 20px 20px 60px;
  max-width: 680px;
  margin: 0 auto;
}
```

```tsx
// app/layout.tsx
// These styles apply to every route in the application
import './global.css'
```

> **알아두면 좋아요!**
> - 전역 app 스타일은 디렉토리 내의 모든 레이아웃, 페이지 또는 컴포넌트로 가져올 수 있음.
> - 그러나 Next.js는 스타일시트에 대한 React의 기본 제공 지원을 사용하여 `Suspense`와 통합하기 때문에, **현재 충돌로 이어질 수 있는 경로 사이를 탐색할 때 스타일시트가 제거되지 않음.**
> - 진정한 글로벌 CSS(예: Tailwind의 기본 스타일)에는 전역 스타일을 사용하고, 컴포넌트 스타일링에는 Tailwind CSS, 필요한 경우 사용자 정의 CSS에는 CSS 모듈을 사용하는 것이 좋음.

- 정리하면 다음과 같음.
  1. **전역적으로 한 번만 적용**되어야 하는 스타일은 `global.css`에 선언해서 사용함. (예: Tailwind의 기본 스타일 `tailwindcss`를 global에 import)
  2. **대부분의 컴포넌트 스타일은 Tailwind**로 처리함.
  3. Tailwind로 처리하기 어려운 **특정 컴포넌트에 한해서 CSS Modules**로 커스텀 스타일을 만들어 사용함.

#### Next.js에서 추천하는 스타일링 방법

- **Global Styles = 전체 앱에 공통 적용되는 스타일**임. 대표적인 예는 다음과 같음.
  1. `html`, `body` 기본 스타일
  2. reset 스타일
  3. 전역 폰트 import
  4. 전역 색상/레이아웃 규칙
  5. 공통 animation 정의 등
- **반드시 전역적으로 동작해야 하는 스타일만** `globals.css`에 선언해야 함. 즉, 앱 전체에 적용되어야 하는 **단 한 번의 스타일**을 `globals.css`에 정의하라는 의미임.
- Tailwind CSS 버전에 따라 import 방식이 다름.

```css
/* 변경 전 (Tailwind CSS 3.x) */
@tailwind base;
@tailwind components;
@tailwind utilities;

/* 변경 후 (Tailwind CSS 4.0) */
@import 'tailwindcss';
```

#### 4-4. 외부 스타일시트

- 외부 패키지로 제공되는 스타일시트는 `app` 디렉토리의 컴포넌트를 포함하여 **어느 곳에서나 import**해서 사용할 수 있음. (`src` 디렉토리를 사용하는 경우라면 `src` 디렉토리의 어느 곳에서나 사용할 수 있음.)

```tsx
// app/layout.tsx
import 'bootstrap/dist/css/bootstrap.css'

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en">
      <body className="container">{children}</body>
    </html>
  )
}
```

> **알아두면 좋아요!** React 19에서도 `<link rel="stylesheet" href="..." />`를 사용할 수 있음.

#### 4-5. 순서 지정 및 병합

- Next.js는 프로덕션 빌드 중에 스타일시트를 자동으로 **청크(병합)** 하여 CSS를 최적화함.
- CSS의 순서는 **코드에서 스타일을 가져오는 순서**에 따라 다름.
- 예를 들어 `<BaseButton>`이 `page.module.css`보다 먼저 import되기 때문에 `base-button.module.css`가 `page.module.css`보다 먼저 요청됨.

```tsx
// page.tsx
import { BaseButton } from './base-button'
import styles from './page.module.css'

export default function Page() {
  return <BaseButton className={styles.primary} />
}
```

```tsx
// base-button.tsx
import styles from './base-button.module.css'

export function BaseButton() {
  return <button className={styles.primary} />
}
```

> *Chunking(덩이 짓기)은 정보를 의미 있는 단위로 나누어 묶음으로 만드는 것을 말함. 예를 들어 자연어 처리(NLP)에서 문장을 품사 단위로 나누어 구(phrase) 단위로 묶는 작업을 청크라고 함.

##### 슬라이드 실습: `blog4` (수업에서는 진행하지 않음)

- 먼저 `base-button.module.css`와 `page.module.css`를 만듦. 스타일은 자유롭게 하고, 구분이 쉽게 `background-color` 정도만 다르게 선언함.

| 파일 | `.primary`의 `background-color` | `border-radius` |
|---|---|---|
| `base-button.module.css` | `#af4c4c` (붉은색) | `14px` |
| `page.module.css` | `#4CAF50` (초록색) | `4px` |

- 공통: `color: white; padding: 10px 20px; border: none; cursor: pointer;`
- 다음으로 `blog4` 페이지와 `BaseButton` 컴포넌트를 문서의 코드로 작성하는데, **문서의 코드를 그대로 이용하면 다음과 같은 오류가 발생**함.

```
Type '{ className: string; }' is not assignable to type 'IntrinsicAttributes'.
Property 'className' does not exist on type 'IntrinsicAttributes'. ts(2322)
```

- 원인은 `BaseButton()`이 **props를 받지 않도록 선언**되어 있는데 `page.tsx`에서 `className`을 넘기고 있기 때문임. (수정 방법은 이번 시간에 다루지 않음.)

##### "먼저 요청"과 "먼저 적용"은 다름

- 문서의 "`base-button.module.css`가 먼저 요청된다"는 설명은 **문서의 설명 부족에서 오는 오해**임. **"먼저 요청"한 것이지, "먼저 적용"된다는 의미가 아님.**
- CSS의 적용 순서가 기억나는지? **CSS는 HTML 태그에 가까울수록 먼저 적용**됨.
- 그렇다면 class에서는? class도 중복 선언이 가능함. 예를 들어 `class='foo bar'`처럼 여러 개의 class를 사용할 수 있고, `foo`와 `bar`가 다른 class이기 때문에 **두 가지 스타일이 모두 적용**됨.
- 그러나 예제에서는 **다른 스타일 파일에서 같은 이름의 `primary` class**를 가져옴.
  - 일반 HTML에서는 다른 스타일 파일에서 같은 이름의 `primary` class를 가져올 수 없음.
  - 그러나 Next.js에서는 class 이름이 중복되는 경우, 만드는 과정에서 **class 이름 앞에 파일 이름 등으로 구분**해 줌. 이런 기능 때문에 같은 이름의 class도 사용할 수 있음.
  - 이렇게 내용이 같은 class인 경우 **마지막 class의 스타일이 적용**됨.
- 개발자 도구로 확인하면 버튼의 class가 `base-button-module__(해시)__primary page-module__(해시)__primary`처럼 **파일 이름이 앞에 붙은 두 개의 class**로 생성되어 있고, 뒤쪽인 `page-module`의 `background-color`(`#4caf50`)가 적용되며 앞쪽 `base-button-module`의 속성은 취소선으로 표시됨.

#### 4-6. Recommendations (권장 사항)

**CSS 순서를 예측 가능하게 유지하려면**

- CSS import는 **하나의 JavaScript 또는 TypeScript entry 파일**에 포함시키도록 함.
- 글로벌 스타일과 Tailwind 스타일시트는 **애플리케이션 루트에서 import** 함.
- Tailwind CSS는 일반적인 디자인 패턴을 유틸리티 클래스로 지원하기 때문에 **대부분의 스타일링에 사용**하는 것이 좋음.
- Tailwind 유틸리티로 충분하지 않을 때는 **컴포넌트별 스타일에 CSS module**을 사용함.
- CSS 모듈에는 **일관된 명명 규칙**을 적용함. (예: `<name>.tsx` 컴포넌트에 `<name>.module.css`를 사용)
- 공유 스타일을 **공유 컴포넌트로 추출**하여 중복 import를 방지함.
- ESLint의 `sort-imports`와 같이 **import 순서를 자동 정렬하는 Lint나 포맷터를 비활성화**함. (자동 정렬되면 CSS 순서가 바뀔 수 있기 때문임.)
- CSS 분할(`cssChunking`) 방식을 제어하려면 `next.config.js`의 `cssChunking` 옵션을 사용함.

> - entry 파일: 번들링을 할 때 **최초로 진입하는 파일**
> - utility class: 미리 정의된 class를 HTML 요소에 직접 적용하여 스타일을 정의하는 방식

#### 4-7. 개발 vs 프로덕션

- 개발 중(`next dev`)에는 **Fast Refresh(빠른 새로 고침)** 로 CSS 업데이트가 즉시 적용됨.
- 프로덕션 환경(`next build`)에서는 모든 CSS 파일이 자동으로 **압축(minify / `*.min.css`)** 되고 **코드 분할된 `.css` 파일**로 연결되어, 각 경로에 **최소한의 CSS만 로드**되도록 보장함.
- 프로덕션 환경에서는 **자바스크립트가 비활성화된 상태에서도 CSS가 로드**되지만, 개발 환경에서는 Fast Refresh를 위해 자바스크립트가 필요함.
- 개발 환경에서는 CSS 순서가 다르게 동작할 수 있기 때문에, **최종 CSS 순서를 확인하려면 항상 빌드(`next build`)를 확인**함.

---

### 5. 09. Image Optimization (이미지 최적화)

#### 5-1. `<Image>` 컴포넌트

- Next.js의 `<Image>` 컴포넌트는 HTML `<img>` 요소를 **확장하여 제공**함.
  - **크기 최적화**: 각 기기에 맞게 자동으로 적절한 크기의 이미지를 제공하며, **WebP**와 같은 최신 이미지 형식을 사용함.
  - **시각적 안정성**: 이미지 로딩 시 **레이아웃 이동(layout shift)을 자동으로 방지**함.
  - **페이지 로딩 속도 향상**: 브라우저의 기본 지연 로딩(native browser lazy loading) 기능을 사용하여 **뷰포트에 들어갈 때만 이미지를 로드**하고, 흐림 효과를 적용한 placeholder를 제공함.
  - **자산(Asset) 관리의 유연성**: 원격 서버에 저장된 이미지도 원하는 대로 이미지 크기를 조정할 수 있음.
- `<Image>`를 사용하려면 `next/image`에서 import하여 컴포넌트 내에서 렌더링에 사용함.

```tsx
// app/page.tsx
import Image from 'next/image'

export default function Page() {
  return <Image src="" alt="" />
}
```

#### WebP 파일의 특징

- WebP는 **효율적인 압축으로 파일 크기가 작고**, 손실 및 무손실 압축을 지원하며, **투명도(알파 채널) 및 애니메이션 기능을 지원**함.
- 이러한 특징으로 웹 페이지 로딩 속도를 향상시키고 대역폭 사용량을 줄일 수 있으며, JPEG, PNG, GIF 등 기존 이미지 형식의 장점을 한 번에 포함할 수 있음.
- WebP의 장점
  - 파일 크기가 작아 웹사이트 로딩 속도를 개선함.
  - 데이터 전송 속도를 높이고 저장 공간을 절약할 수 있음.
  - 기존 이미지 형식의 단점을 보완하여 고품질 이미지를 효율적으로 표현할 수 있음.

#### 5-2. 로컬 이미지

- 정적 파일(이미지, 폰트 등)은 루트 디렉토리의 **`public` 디렉토리**에 저장할 수 있음.
- `public` 디렉토리 내의 파일은 **기본 URL(`/`)을 시작으로 코드에서 참조**할 수 있음.
- 로컬 이미지를 사용하는 방법은 두 가지임.

```tsx
// ① public 경로 문자열로 지정 (width, height를 직접 지정해야 함)
import Image from 'next/image'

export default function Page() {
  return (
    <Image
      src="/profile.png"
      alt="Picture of the author"
      width={500}
      height={500}
    />
  )
}
```

```tsx
// ② import 방식 (width, height, blurDataURL이 자동으로 제공됨)
import Image from 'next/image'
import ProfileImage from './profile.png'

export default function Page() {
  return (
    <Image
      src={ProfileImage}
      alt="Picture of the author"
      // width={500} automatically provided
      // height={500} automatically provided
      // blurDataURL="data:..." automatically provided
      // placeholder="blur" // Optional blur-up while loading
    />
  )
}
```

##### 슬라이드 실습 1: `blog` 이미지 (수업에서는 진행하지 않음)

- `blog` 라우팅 페이지를 만들고, 문서 코드에서 몇 가지만 수정해서 작성함.
- 현재 `public`에 있는 이미지 중에서 `profile.png`는 없으므로, 실습을 위해 공유된 png 파일을 다운받아 사용함. (슬라이드 코드에서는 `/nextjs.png`를 사용)
- 만일 브라우저를 **다크 모드**로 사용 중이라면 `dark:invert` 클래스를 추가해 줌.
- 그리고 **`width`와 `height` 프로퍼티는 반드시 입력**해 주어야 함. (Next.js v13 이상)
- `RootLayout`에 네비게이션도 추가함.

```tsx
// src/app/blog/page.tsx
import Image from 'next/image'

export default function Page() {
  return (
    <>
      <Image
        className="dark:invert"
        src="/nextjs.png"
        alt="Picture of the author"
        width={360}
        height={218}
      />
    </>
  )
}
```

#### import 이미지 vs public 이미지

- Next.js의 핵심 기능 중 하나인 **자동 이미지 최적화의 혜택을 최대한 누리려면 import 방식을 우선적으로 고려**해야 함. Next.js 공식 문서에서 가장 강력하게 권장하는 방식임.

**import 방식을 사용하는 경우** (대부분의 로컬 이미지)

- 컴포넌트 내에서 사용하는 모든 이미지: UI 요소, 배경 이미지, 로고 등
- **빌드 타임에 경로가 확정된 이미지**: 소스 코드와 함께 빌드되어야 하는 정적인 이미지 파일
- 최적화와 성능이 가장 중요한 이미지: Next.js가 **자동으로 WebP 변환, 지연 로딩, 다양한 화면 크기에 맞는 이미지 생성(`srcset`)** 등을 적용하여 **CLS(Cumulative Layout Shift)** 를 효과적으로 방지할 수 있음.

**public 디렉토리 방식을 사용하는 경우**

- 웹 루트에서 직접 접근해야 하는 파일
  - `favicon.ico`, `robots.txt`, `manifest.json` 등 메타 파일
  - 외부 스크립트나 서비스(예: 웹 크롤러, SEO 도구)가 웹 루트(`/`)에서 직접 접근해야 하는 파일
- 경로 문자열이 필요한 경우
  - 동적으로 경로를 구성해야 할 때 (예: 서버 API 응답에 따라 이미지 경로가 달라지는 경우)
  - 정적인 URL이 필요한 경우 (예: CMS나 데이터베이스에 저장된 이미지를 Next.js가 아닌 다른 곳에서 참조해야 할 때)
  - CSS 파일에서 **배경 이미지**로 사용할 때 (import 방식은 CSS에서 사용하기 어려움)
- `<Image>` 컴포넌트를 사용할 수 없는 경우: 일반 `<img>` 태그를 사용해야 하는 특수한 상황. 이 경우 **성능 최적화는 포기**해야 함.

**정리하면**

| 방식 | 사용 | 비고 |
|---|---|---|
| Static Import | **99%의 이미지** (로고, 아이콘, 포스트 썸네일, 상품 이미지, 히어로 이미지 등 앱 안에 표시되는 거의 모든 정적 이미지) | 성능 차이가 비교가 되지 않을 만큼 큼 |
| `public` 디렉토리 | **꼭 필요한 예외적인 경우에만** | `favicon.ico` / `robots.txt` / `manifest.json`, OG 이미지 / Twitter Card / 메타 이미지, 사용자 업로드 이미지나 CMS에서 런타임에 경로가 결정되는 이미지 |

#### 5-3. 원격 이미지

- 원격 이미지를 사용할 때 `src` 속성에 **URL 문자열**을 지정할 수 있음.

```tsx
// app/page.tsx
import Image from 'next/image'

export default function Page() {
  return (
    <Image
      src="https://s3.amazonaws.com/my-bucket/profile.png"
      alt="Picture of the author"
      width={500}
      height={500}
    />
  )
}
```

- Next.js는 **빌드 과정에서 원격 파일에 접근할 수 없기 때문에**, `width`, `height` 및 옵션인 `blurDataURL` 속성을 **수동으로 제공**해야 함.
- `width`와 `height`는 이미지의 **정확한 종횡비를 추론**하고, 이미지 로딩으로 인한 **레이아웃 변동(CLS)을 방지**하는 데 사용됨.
- 또는 **`fill` 속성**을 사용해서 이미지가 부모 요소의 크기를 채우도록 할 수도 있음.
- 원격 서버의 이미지를 **안전하게 허용**하려면 `next.config.js`에서 **허용되는 URL 패턴 목록을 정의**해야 함. 악의적인 사용을 방지하기 위해 **가능한 한 구체적으로 지정**함.
- 예를 들어 다음 구성은 특정 AWS S3 버킷의 이미지만 허용함.

```ts
// next.config.ts
import type { NextConfig } from 'next'

const config: NextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 's3.amazonaws.com',
        port: '',
        pathname: '/my-bucket/**',
        search: '',
      },
    ],
  },
}

export default config
```

- Next.js Image의 전체 기능 세트는 **API Reference**를 참고함. (`next/image` 컴포넌트를 사용하여 Next.js 애플리케이션에서 이미지를 최적화함.)

---

### 6. 09. Font Optimization (글꼴 최적화)

#### 6-1. 글꼴 최적화 (`next/font`)

- `next/font` 모듈은 **자동으로 글꼴을 최적화**하고, **외부 네트워크 요청을 제거**하여 개인 정보 보호와 성능을 향상시킴.
- 이 모듈은 모든 글꼴 파일에 대한 **자체 호스팅 기능이 내장**되어 있어서, 레이아웃 이동 없이 웹 글꼴을 최적의 상태로 로드할 수 있음.
- 사용 방법
  1. `next/font/local` 또는 `next/font/google`에서 import함.
  2. 적절한 옵션과 함께 **함수처럼 호출**하여 사용함.
  3. 글꼴을 적용할 때는 엘리먼트의 **`className`** 을 이용하여 설정함.
- 글꼴은 **글꼴이 사용되는 컴포넌트에만 적용**됨. 전체 애플리케이션에 폰트를 적용하려면 **Root Layout**에 글꼴을 추가함.

```tsx
// app/layout.tsx
import { Geist } from 'next/font/google'      // ① import

const geist = Geist({                          // ② 함수처럼 호출
  subsets: ['latin'],
})

export default function Layout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" className={geist.className}>   {/* ③ className으로 적용 */}
      <body>{children}</body>
    </html>
  )
}
```

#### 6-2. Google 글꼴

- **모든 Google 글꼴을 자동으로 자체 호스팅**할 수 있음. 즉, 사용자가 일일이 폰트 파일을 다운로드해 서버에 올릴 필요 없이, Next.js가 알아서 구글 폰트 파일을 자신의 서버로 복사하고 경로까지 자동으로 연결해 준다는 의미임.
- 글꼴은 **정적 assets으로 저장**되며, 배포와 동일한 도메인에서 제공되므로 사용자가 사이트를 방문할 때 **브라우저에서 Google에 요청을 보내지 않음.**
- Google 글꼴을 사용하려면 `next/font/google` 경로에서 원하는 글꼴을 가져옴.
- 최상의 성능과 유연성을 위해 **가변 폰트(variable fonts)** 사용을 권장함. 그러나 가변 글꼴을 사용할 수 없는 경우 **`weight`(글꼴 두께)를 지정**해야 함.

```tsx
// app/layout.tsx
import { Roboto } from 'next/font/google'

const roboto = Roboto({
  weight: '400',
  subsets: ['latin'],
})

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en" className={roboto.className}>
      <body>{children}</body>
    </html>
  )
}
```

**보충 설명 - `next/font/google`**

- `next/font/google`은 구글 폰트를 최적화해서 사용할 때 import 함. 폰트는 구글 폰트 사이트에서 마음에 드는 것을 고르면 되지만 한 가지 문제가 있음.
- 폰트의 이름이 **한 단어**로 되어 있는 경우라면 정상으로 동작함.
- 그러나 이름이 **여러 단어**로 되어 있는 경우는 **`snake_case`** 를 사용함. (예: `Nanum Pen Script` → `Nanum_Pen_Script`)
- 그럼에도 정상 동작을 하지 않을 때는 **다운로드 받아 local에서 사용**해야 함.

#### 6-3. 로컬 글꼴

- `localFont` 함수를 사용하려면 `next/font/local`에서 import한 후 로컬 글꼴 파일의 경로를 `src`에 지정함.
- 글꼴은 `public` 디렉토리에 저장하거나, `app` 디렉토리 내부에 함께 배치할 수 있다고 문서에 설명되어 있음.

```tsx
// app/layout.tsx
import localFont from 'next/font/local'

const myFont = localFont({
  src: './my-font.woff2',
})

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en" className={myFont.className}>
      <body>{children}</body>
    </html>
  )
}
```

- 다만 **문서의 설명은 `public` 디렉토리를 사용하라고 되어 있으나, 실제 테스트를 해 보면 오류가 있다**고 함.

**보충 설명 - `next/font/local`**

- `next/font/local`은 프로젝트 안에 저장된 **로컬 폰트 파일**을 사용할 때 import 함.
- **`public` 폴더 안의 폰트를 읽을 수 없음.**
  - 이유는 `next/font/local`은 **실제 파일 경로(파일 시스템 경로)** 를 필요로 하고, `public/`은 **URL 기반(static asset 위치)** 이기 때문에 서로 맞지 않아 오류가 나게 됨.
- 따라서 **로컬 폰트는 `src/` 아래에** 있어야 함.

```
src/
└── app/
    ├── page.tsx
    └── fonts/
        └── foo.woff2
```

- 로컬 폰트는 Next.js에서 최적화를 해주지 않기 때문에 **직접 `woff2`로 변환해서 사용**해야 함.
- 폰트를 `public`에 둬야 할 때는?
  - 폰트를 **CSS에서 직접 `@font-face`로 불러올 때**
  - **외부 리소스처럼 단순 제공만 할 때**
- 지원하는 폰트의 포맷은 `.woff2` / `.woff` / `.ttf` / `.otf` 등으로 다양하지만, **`woff2`를 추천**함.
  - 가장 가볍고, 압축 효율이 최고이고, 브라우저 지원율이 최고이며, Next.js도 자동 최적화 시 가장 잘 작동함.
- 다른 포맷의 폰트는 변환하여 사용함. (https://cloudconvert.com/)

##### 슬라이드 실습: 구글폰트 사용 (수업에서는 진행하지 않음)

- `font.google.com`에 방문하여 원하는 글꼴을 선택함. 다른 폰트와 구분을 확실히 하기 위해 **펜 글꼴(Nanum Pen Script)** 을 사용함.
- 여러 단어로 된 글꼴은 `snake_case`를 사용함.
- 문서에서는 `RootLayout` 파일에 구현하였으나, 실습에서는 **`blog2` 페이지**를 만들고 다음 코드를 작성함.

```tsx
// src/app/blog2/page.tsx
import { Nanum_Pen_Script } from 'next/font/google'

const geist = Nanum_Pen_Script({
  subsets: ['latin'],
  weight: '400',
})

export default function Blog2Page() {
  return (
    <main className="p-8">
      <h2 className="text-3xl font-semibold mb-4">Welcome to Blog2 Page</h2>
      <p className={`p-4 text-4xl ${geist.className}`}>
        한글 나눔 펜 스크립트 폰트가 적용된 블로그2 페이지입니다.
      </p>
    </main>
  )
}
```

- 폰트는 `<p>` 태그의 `className`에만 적용되었으므로, **`geist.className`을 넣은 요소에만 글꼴이 적용**됨. (`<h2>`는 기본 글꼴)

---

### 7. 10. Deploying (배포)

- Next.js는 **Node.js 서버, Docker 컨테이너, 정적 내보내기** 형태로 배포하거나, 다양한 플랫폼에서 실행되도록 조정할 수 있음.

| 배포 옵션 | 기능 지원 |
|---|---|
| Node.js 서버 | 모두 |
| 도커 컨테이너 | 모두 |
| 정적 내보내기 | 제한됨 |
| 어댑터 | 플랫폼별 |

#### 7-1. Node.js 서버

- Next.js는 **Node.js를 지원하는 모든 공급 업체**에 배포할 수 있음.
- `package.json` 파일에 `"build"` 및 `"start"` 스크립트가 포함되어 있는지 확인함.

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  }
}
```

- `pnpm build` 또는 `npm run build`를 실행하여 애플리케이션을 빌드하고, `pnpm start` 또는 `npm run start`를 실행하여 Node.js 서버를 시작함.
- Node.js 서버는 **모든 Next.js 기능을 지원**하며, 필요한 경우 사용자 지정 서버로 eject 할 수도 있음.
- 템플릿(Templates): Flightcontrol, Railway, Replit, Hostinger

#### 7-2. Docker

- Next.js는 **Docker 컨테이너를 지원하는 모든 제공업체**에 배포할 수 있음. Kubernetes와 같은 컨테이너 오케스트레이터나 Docker를 실행하는 클라우드 제공업체가 포함됨.
- Docker 배포는 **모든 Next.js 기능을 지원**함.
- **개발 참고사항**: Docker는 프로덕션 배포에 탁월하지만, Mac 및 Windows 환경에서 개발 시 성능 향상을 위해 Docker 대신 **로컬 개발(`npm run dev`)** 을 사용하는 것을 고려함.
- 템플릿(Templates): DigitalOcean, Fly.io, Google Cloud Run, Render, SST (링크는 문서를 참고)

#### 7-3. 정적 내보내기 (Static export)

- Next.js는 **정적 사이트 또는 SPA(Single-Page Application)** 로 시작할 수 있으며, 이후 서버가 필요한 기능을 사용하기 위해 선택적으로 업그레이드할 수 있음.
- 정적 내보내기를 지원하므로 HTML/CSS/JS 정적 자산을 제공할 수 있는 모든 웹 서버(AWS S3, Nginx 또는 Apache 등)에 배포 및 호스팅할 수 있음.
- 단, 정적 내보내기로 실행하는 경우 **서버가 필요한 Next.js 기능은 지원되지 않음.**
- 템플릿(Templates): GitHub Pages

#### 7-4. Adapters (Next.js 기능을 지원하는 호스팅)

- Next.js는 다양한 플랫폼에서 실행되도록 조정되어, **각 플랫폼의 인프라 기능을 지원**할 수 있음. 지원되는 Next.js 기능은 각 제공업체의 문서를 참조함.
- 문서에 소개된 플랫폼: Vercel, Bun, Appwrite Sites, AWS Amplify Hosting, Cloudflare, Deno Deploy, Firebase App Hosting, Netlify
- [참고] 모든 플랫폼에서 채택할 수 있는 **배포 어댑터 API**를 개발 중이며 Next.js에 포함될 예정임. 완료 후에는 자체 어댑터를 작성하는 방법에 대한 문서를 추가할 예정이라고 함.

#### 7-5. Vercel의 Next.js (Vercel 배포)

- Next.js는 **Vercel**에서 유지 관리하는 웹을 위한 풀스택 React 프레임워크임.
- Next.js는 **셀프 호스팅** 방식으로 작동하지만, **Vercel에 배포할 경우 구성이 전혀 필요 없으며** 확장성, 가용성, 성능을 전반적으로 향상시킴.
- **Getting started**
  - Next.js 프로젝트가 이미 있다면 **Vercel CLI**를 설치하고, 프로젝트 루트 디렉토리에서 `vercel` 명령어를 실행함.
  - 또는 문서의 "배포" 버튼을 사용하여 Next.js 예제 저장소 중 하나를 원하는 git 제공자로 복제한 후 Vercel에 배포할 수 있음.
- 문서에는 **우리가 한 학기 동안 학습한 내용**이 간단히 정리되어 있음.
  - 증분 정적 재생성(ISR), 서버 측 렌더링(SSR), 스트리밍(Streaming), 부분 사전 렌더링(Partial Prerendering), 이미지 최적화(Image Optimization), 글꼴 최적화(Font Optimization), 오픈 그래프 이미지(Open Graph Images)
- 그 밖의 Vercel 서비스는 다음과 같음.

| 서비스 | 설명 |
|---|---|
| 미들웨어(Middleware) | **요청이 처리되기 전에 실행**되는 코드. 캐시보다 먼저 실행되므로 정적으로 생성된 콘텐츠에 **개인화**를 제공하는 효과적인 방법 |
| 초안 모드(Draft Mode) | 프로덕션에서 정적으로 페이지를 생성하는 동시에 Headless CMS에서 **초안 콘텐츠를 즉시** 볼 수 있음 |
| 웹 분석(Web Analytics) | 시간 경과에 따른 애플리케이션 성능을 시각화하고 모니터링. 분석 탭에서 상위 페이지, 상위 참조자, 사용자 인구 통계 등의 지표 제공 |
| 속도 통찰력(Speed Insights) | 프로젝트의 **Core Web Vitals** 성능 데이터를 확인. 로딩 속도, 반응성, 시각적 안정성을 추적하여 사용자 경험 개선 |
| 서비스 통합(Service integrations) | MongoDB, Sanity 등 인기 서비스 제공업체와 파트너십을 맺고 Next.js와 쉽게 연동. 상거래, 데이터베이스, 로깅 등 다양한 분야에 걸쳐 제공 |

---

## [2026-11-25] 13주차: Fetching Data (이어서)

### 0. 오늘 한 일

- 지난주 `blog` 실습 코드(`Suspense` + `use` Hook)를 다시 정리함.
- **Fetch의 이해**: `fetch(url).then((res) => res.json())`의 동작을 `Promise`(`resolve`/`reject`)부터 차근차근 학습함.
- **Suspense Component**와 **`Promise<...>` 타입**이 무엇인지 학습함. (params, cookies 등이 Promise로 바뀐 이유 포함)
- 서버 컴포넌트에서 쓰던 fetch를 `getPosts()` 함수로 분리하고 `src/lib/getPosts.tsx` 라이브러리로 만들어 보고, 데이터의 전체 흐름을 정리함.
- 클라이언트 컴포넌트의 커뮤니티 라이브러리인 **SWR**을 설치하고 `blog2` 페이지를 실습함. (제네릭 `<T,>`와 옵셔널 체이닝 포함)
- **중복된 요청 제거 및 데이터 캐시**(요청 메모이제이션, `force-cache`, React `cache()`)의 개념을 학습함.

---

### 1. Fetching Data 복습: `blog` 페이지 코드 설명

- 지난주 `/blog/page.tsx`에서 `<Posts>` 컴포넌트는 `<Suspense>` 안에 싸여 있음.
  - 즉, **promise가 해결되는 동안 fallback이 표시됨.** (스트리밍)
- `posts.tsx` 코드 추가 설명
  - line 3: `use`를 import함.
  - line 10: Promise로부터 받은 객체를 사용하기 위해 `use(posts)`를 사용함.
- 클라이언트 컴포넌트(`posts.tsx`)는 문서에 있는 것을 그대로 사용해도 되지만, `src/`를 사용하는 경우 **라우팅 페이지를 제외한 일반 컴포넌트는 `src/components/` 아래에 모아 놓는 것**이 좋음.
  - 필요에 따라 `src/components/ui`처럼 서브 디렉토리를 만들어 관리함.
- 테스트를 위해 Navigator(`layout.tsx`의 `<nav>`)에 `/blog` 링크를 만들어 확인함. (지난주에 완료)

---

### 2. Fetch의 이해

- 실습한 코드에 `fetch(url).then((res) => res.json())`이라는 부분이 있었고, 이 부분을 좀 더 이해하고 넘어감.

#### 2-1. `fetch(url)`

- `fetch()` 함수는 **브라우저의 Fetch API**로, HTTP 요청을 보낼 때 사용함.
- 기본적으로 **GET 방식**으로 요청을 수행함.
- 첫 번째 인자로 요청(request)할 URL, 두 번째 인자로 요청 옵션을 전달함.
  - 옵션은 `method`, `headers`, `body` 등이 있음. (developer.mozilla.org 참고)
- **`Promise<Response>` 객체**를 반환함.
- 응답이 도착하면 `then()`을 통해 결과를 처리함.
- 성공적으로 응답이 도착하면 `resolve()` 함수가 호출됨. 즉 Promise는 **네트워크 요청이 완료되면 resolve(성공)** 됨.

> **주의**: HTTP 상태 코드가 **4xx/5xx여도 Promise는 reject(오류)되지 않음.**
> 네트워크 에러(통신 오류)가 아니라면 무조건 resolve가 되므로, 404/500 등의 오류를 처리하려면 **예외처리가 별도로 필요**함.

```tsx
function getPosts() {
  return fetch('https://jsonplaceholder.typicode.com/posts').then((res) =>
    res.json()
  )
}
```

#### 2-2. Promise의 기본 구조

```js
const promise = new Promise((resolve, reject) => {
  // 비동기 작업 수행
  if (성공) {
    resolve('성공 결과')
  } else {
    reject('에러 메시지')
  }
})
```

- `new Promise()`를 호출하면 Promise 객체가 생성됨.
- 생성자의 인자로 callback 함수가 들어가는데, 이 callback은 **두 개의 매개변수**를 받음.
  - `resolve`: 작업이 **성공했을 때** 호출하는 함수
  - `reject`: 작업이 **실패했을 때** 호출하는 함수

#### 2-3. `resolve()`의 기능

- `resolve(value)`는 Promise의 상태를 **"fulfilled(이행됨)"** 으로 바꾸고, 그 값(value)을 `.then()`으로 전달함.

```js
const promise = new Promise((resolve) => {
  resolve('완료!')
})

promise.then((result) => {
  console.log(result) // 출력: "완료!"
})
```

- 예에서는 `resolve('완료!')`를 호출한 순간, promise의 상태는 "fulfilled"로 바뀌고 `result`로 `'완료!'`가 전달됨.

#### 2-4. 자주 혼동하는 부분

- `resolve`는 Promise 안에서 **자동으로 전달되는 함수**임.
- 직접 정의하는 게 아니라 `new Promise` 내부 callback의 **첫 번째 매개변수**로 주어짐.

```js
// 다음과 같이 식으로 만드는 게 아닙니다. ( X )
const resolve = () => {}

// 다음과 같이 사용해야 합니다. ( O )
new Promise((resolve, reject) => { ... })
```

#### 2-5. 이미 존재하는 Promise를 resolve하는 경우

- 경우에 따라서 새 Promise를 만들지 않고, 이미 존재하는 값을 **"즉시 이행된 Promise"** 로 감싸고 싶을 때가 있음.
- 이런 경우 `Promise.resolve()`를 사용함.

```js
Promise.resolve('이미 완료된 값').then(console.log)
// 출력: "이미 완료된 값"
```

- 이것은 `new Promise((resolve) => resolve('이미 완료된 값'))`와 같은 의미임.

#### 2-6. `.then((res) => ...)`

- `fetch()`가 반환한 Promise 객체가 `.then()` 메서드를 가지고 있음.
- Promise 객체가 resolve(성공)되면, `.then()`의 callback 함수가 실행됨.
- 여기서 `res`는 서버에서 반환된 **Response 객체**임. (status, header, body 등 HTTP 응답 전체를 포함)
  - `res.ok`: 상태 코드가 200~299인지 불리언(Boolean)으로 알려줌.
  - `res.status`: 상태 코드를 숫자로 알려줌. (예: 200, 404)
- fetch와 마찬가지로 **예외처리는 별도로** 해야 함.

> 참고: MDN의 **Fetch API 사용하기**에는 POST 구현 예제(`postData`)가 있음.
> `method`(GET/POST/PUT/DELETE), `mode`, `cache`, `credentials`, `headers`, `redirect`, `referrerPolicy`, `body` 옵션을 설정할 수 있고, `body`의 데이터 유형은 반드시 `Content-Type` 헤더와 일치해야 함.

#### 2-7. `res.json()`

- `res.json()`은 이 Response 객체의 본문(body)을 **JSON으로 파싱하는 비동기 함수**임.
- 내부적으로 문자열 형태의 Response body를 읽고 `JSON.parse()`를 수행하여 자바스크립트 객체로 변환함. (`response stream → text → JSON.parse(text)`)
- 이 함수도 Promise를 반환하기 때문에 다시 `then()` 체이닝을 통해 파싱된 데이터를 사용할 수 있음.
- 파싱이 완료되면 resolve(성공)되고, 파싱에 실패(유효하지 않은 JSON)하면 reject(거부)됨. → JSON 파싱 에러의 예외 처리가 필요함.
- **Response body는 한 번만 읽을 수 있음.** `res.json()` 또는 `res.text()` 등 하나만 사용이 가능함.

#### 2-8. 정리

| 구성 요소 | 소속 | 설명 | 예시 |
| --- | --- | --- | --- |
| `fetch()` | 전역 함수(Web API) | HTTP 요청을 보내고 `Promise<Response>`를 반환 | `fetch(url)` |
| `.then()` | Promise 메서드 | Promise가 완료되면 callback 실행 | `fetch(url).then(...)` |
| `.json()` | Response 메서드 | Body를 JSON으로 변환하는 또 다른 Promise 반환 | `res.json()` |

```tsx
// src/app/blog/page.tsx (getPosts를 한 파일 안에 둔 형태)
import Posts from '@/components/posts';
import { Suspense } from 'react';

function getPosts() {
  return fetch('https://jsonplaceholder.typicode.com/posts').then((res) =>
    res.json()
  )
}

export default function Page() {
  // Don't await the data fetching function
  // await를 사용하지 않고 Promise를 반환합니다.
  const posts = getPosts()

  return (
    <Suspense fallback={<div>Loading...</div>}>
      <Posts posts={posts} />
    </Suspense>
  )
}
```

---

### 3. Suspense Component란 무엇인가?

- 비동기 작업 중에 UI의 일부를 **일시적으로 대체 UI(fallback)** 로 보여주어 사용자 경험을 향상시키는 React 기능임. (예: 데이터 로딩, 컴포넌트 동적 임포트)

**[Suspense의 핵심 기능]**

- 비동기 작업이 완료될 때까지 해당 컴포넌트 트리 렌더링을 **일시 중지**함.
- 작업이 완료되면 **실제 UI로 자동 전환**함.
- 비동기 로딩 중 보여 줄 **fallback UI**(로딩 인디케이터 등)를 지정할 수 있음.
- `import { Suspense } from 'react'`로 import하여 사용함.
- Suspense 내부에 여러 개의 컴포넌트가 있을 경우, 내부 컴포넌트 중 하나라도 로딩 중이면 fallback UI가 표시되고, **모든 작업이 완료되면 한 번에 실제 UI가 노출**됨.
- 이 기능을 활용하면 여러 비동기 컴포넌트를 독립적으로 대기하거나, 병렬 로딩 상태를 효과적으로 관리할 수 있음.

---

### 4. `Promise<...>`란 무엇인가?

- Next.js 15부터 주요 내부 API들이 **비동기(Promise 기반) 구조**로 변경되었음.
- 내부 API(예: `params`, `searchParams`, `headers`, `cookies`)가 즉시 사용 가능한 값이 아니라 **비동기적으로 처리되며 Promise를 반환**하게 됨.
- 즉 `Promise<...>`는 비동기 연산의 결과를 나타내는 객체 타입으로, 연산이 즉시 완료되지 않고 **미래의 어느 시점에서 결과가 결정될 때** 이를 표현한다는 의미임.
- `Promise<{ id: string }>`는 **미래에 `{ id: string }` 객체를 반환하겠다는 약속**임.
- 즉, 서버 컴포넌트로부터 `Promise<{ id: string }>` 객체를 받았다면, 클라이언트 컴포넌트에서는 **`use` Hook을 사용해서 개별 데이터에 접근**함.

| 항목 | 14 이하 | 15 이상 |
| --- | --- | --- |
| 구조 | `{ id: string }` | `Promise<{ id: string }>` |
| 사용 방식 | `params.id`로 바로 접근 | `const { id } = await params` 사용 필요 |
| 특징 | 동기 객체 | 비동기 객체 (`await` 필수) |

**[이런 변화가 도입된 이유는?]**

- Next.js의 렌더링 모델이 **RSC(React Server Components) 및 스트리밍 렌더링과 완전하게 통합**되면서, 모든 데이터 소스(params, headers, etc.)가 서버 렌더링 단계에서 지연(lazy) 방식으로 비동기 처리되도록 바뀌었음.
- 이를 통해 더 빠른 **요청 병렬 처리 및 효율적인 데이터 패칭**이 가능해졌음.
- 요약하면, `Promise<...>`는 단순히 **"나중에 제공될 비동기 결과"** 를 뜻하며, 라우트 관련 속성들(params, cookies 등)이 모두 Promise 타입으로 제공되어 `await`로 해제해야 정상 동작함.

---

### 5. 서버 컴포넌트에서 `getPosts()` 함수를 사용하려면

#### 5-1. fetch 부분만 별도의 함수로 선언 (1)

- 앞의 예제에서 `getPosts()` 함수를 사용하고 싶다면, **fetch 부분만 별도의 함수로 선언**하면 됨.
  - 기존: `const posts = fetch('...').then((res) => res.json())`
  - 변경: `function getPosts() { return fetch('...').then(...) }` 선언 후 `const posts = getPosts()`로 호출

#### 5-2. 라이브러리로 분리 (2)

- 위에서 `getPosts()`를 구현해 봤지만 실무에서 사용한다면 좀 더 복잡해짐.
  - 통신 방식의 설정, cache 설정, 요청 중단, API Key 사용여부, 예외 처리 등 (자세한 내용은 developer.mozilla.org 참고)
- 이런 경우라면 **별도의 컴포넌트나 라이브러리로 만들어 놓는 것이 재사용에 유리**함.
- 그래서 앞의 함수를 라이브러리로 분리해 봄.
  - `src/lib/` 디렉토리를 만들고, 그 안에 `getPosts.tsx` 파일을 생성함. (지난주에 이미 만든 파일을 다시 설명)
  - 설명을 위해 fetch는 두 개로 분할함.
  - 이 라이브러리는 **범용으로 재사용할 목적**으로 작성하기 때문에 URL이나 각종 설정은 **매개변수로 받아서 처리**함.

```tsx
// src/lib/getPosts.tsx
export default function getPosts(url: string) {
  const res = fetch(url);
  const json = res.then((r) => r.json());

  return json;
}
```

- blog 페이지에서 `getPosts` 함수를 호출하기 위해서 **import를 먼저** 해줌. (line 3)
- 함수를 호출할 때는 반드시 **URL을 string으로 전달**함. (line 7)

```tsx
// src/app/blog/page.tsx
import Posts from '@/components/posts';
import { Suspense } from 'react';
import getPosts from '@/lib/getPosts';

export default function Page() {
  // Don't await the data fetching function
  const posts = getPosts('https://jsonplaceholder.typicode.com/posts');

  return (
    <Suspense fallback={<div>Loading...</div>}>
      <Posts posts={posts} />
    </Suspense>
  );
}
```

#### 5-3. 데이터의 전체적인 흐름

1. `blog`에 접속하면 `getPosts` 라이브러리를 호출하여 fetch 정보(URL)를 전달함.
2. `getPosts`는 받은 정보를 이용하여 fetch 데이터를 가져온 후 **json 형태로 `blog`에 return**함.
3. `blog`는 `getPosts`로부터 받은 데이터를 **`Posts` 컴포넌트에 props로 전달**함.
4. 이때 `blog`는 `Posts`로부터 데이터를 받을 때까지 **`Suspense`로 fallback UI**를 실행함.
5. `Posts` 컴포넌트는 받은 props를 **`use` Hook**을 사용하여 데이터를 저장함.
6. 저장된 데이터는 `map` 함수를 사용하여 list를 만들고 그 결과를 `blog`로 return함.
7. list를 받으면 `blog`는 fallback UI 실행을 중지하고 **즉시 list를 렌더링**함.

---

### 6. 클라이언트 컴포넌트의 커뮤니티 라이브러리: SWR (`blog2`)

#### 6-1. SWR이란?

- 클라이언트 컴포넌트의 fetch data는 **SWR** 또는 **React Query**와 같은 커뮤니티(서드파티) 라이브러리를 사용할 수 있음.
- **SWR(Stale-While-Revalidate)**: Vercel에서 만든 라이브러리로, 먼저 캐시된(stale/오래된) 데이터를 빠르게 보여준 후, 백그라운드에서 최신 데이터(revalidate)를 다시 가져옴. 그리고 최신 데이터가 도착하면 자동으로 화면을 업데이트함.
- 이런 라이브러리는 캐싱, 스트리밍 및 기타 기능에 대한 자체적인 의미(semantics)를 가지고 있음.

```bash
pnpm add swr
```

- `package.json`의 `dependencies`에 `swr`이 추가됨.

#### 6-2. `url` 타입 오류

- SWR을 사용하려면 먼저 `import useSWR from 'swr'`로 import해야 함.
- import 후에도 `fetcher`의 `url`에서 다음과 같은 오류가 나옴.

```text
Parameter 'url' implicitly has an 'any' type. ts(7006)
```

- 이것은 **url의 type을 지정해 주지 않아서** 발생하는 오류임. → `(url: string)`으로 해결

```tsx
const fetcher = (url: string) => fetch(url).then((r) => r.json())
```

#### 6-3. 제네릭(T)을 사용하여 반환 값의 타입을 명시적으로 지정

- 이 경우 반환 타입을 타입스크립트가 추론함. `fetch(url).then((r) => r.json())`의 결과는 일반적으로 `Promise<any>` 또는 `Promise<unknown>`으로 추론됨.
- 문제는 `any`나 `unknown`으로 추론될 경우, 이 함수를 사용하는 쪽에서는 데이터의 실제 구조(`r.name`, `r.id` 등)를 알 수 없기 때문에, 사용할 때마다 타입을 명시하거나 별도의 타입 가드를 사용해야 한다는 점임.
- 결과적으로 **타입 안전성이 낮아져 런타임 오류의 가능성이 높아짐.**
- 이를 해결하기 위해서 TypeScript에서는 **Generic**을 제공함.
  - TypeScript의 제네릭(Generic)은 **타입을 매개변수처럼 사용**하여 컴포넌트(함수, 클래스 등)를 정의할 때 특정 타입에 종속되지 않도록 만드는 방법임.
  - 타입을 동적으로 지정하여 동일한 로직을 다양한 타입에 대해 재사용할 수 있음.
  - 즉, 타입 안정성을 유지하면서도 유연한 코드를 작성할 수 있게 해줌.

```tsx
// 수정 전
const fetcher = (url: string) => fetch(url).then((r) => r.json())

// 수정 후 (제네릭 적용)
const fetcher = <T,>(url: string): Promise<T> => fetch(url).then((r) => r.json())
```

- 제네릭 `<T,>`를 사용하여 **타입 변수 `T`를 도입**함.
- 콤마(`,`)는 **JSX 문법과의 충돌을 피하기 위해** 사용됨. (`.tsx`에서 `<T>`는 JSX 태그로 해석될 수 있음)
- 반환 타입은 `Promise<T>`로 명시적으로 지정함.
- 이렇게 하면 함수를 호출할 때 원하는 타입을 지정하여 타입 안전하게 사용할 수 있음.
- 다만 예제 코드에서 위와 같이 수정하면 `data`에서 오류가 발생함.

```text
'data' is of type 'unknown'. ts(18046)
```

#### 6-4. 오류의 원인과 해결: `useSWR<Photo[]>`

- `useSWR()` Hook은 기본적으로 **data의 타입을 자동으로 추론하지 않음.**
- 즉, `fetcher` 함수가 `<T>` 제네릭을 사용하더라도, `useSWR()` 쪽에서 어떤 타입을 `T`로 써야 하는지 알려주지 않으면, TypeScript는 `data`를 `any` 또는 `undefined`로 간주하게 됨.
- 따라서 `data.map(...)`처럼 배열 메서드를 호출하려고 하면 `'data' is of type 'unknown'` 혹은 `data`가 `any`라서 타입 경고가 뜨는 문제가 발생함.
- 이 문제를 해결하려면 **`useSWR`에 제네릭 타입을 명시**해 주면 됨.

```tsx
type Photo = {
  id: string
  title: string
}

const { data, error, isLoading } = useSWR<Photo[]>(url, fetcher)
```

- `useSWR<Photo[]>`는 `useSWR`의 제네릭 타입으로 **데이터 구조를 알려주는 부분**임. 즉, fetcher가 `Promise<Photo[]>`를 반환한다고 명시하는 것임.
- `data?.map(...)`에서 `data`는 처음에 `undefined`일 수 있으므로 **옵셔널 체이닝(Optional Chaining, `?.`)** 을 사용하면 안전함.
  - 옵셔널 체이닝은 객체의 속성이나 메서드에 접근할 때, 해당 속성이나 메서드가 `null` 또는 `undefined`일 가능성이 있을 경우 안전하게 접근할 수 있도록 도와주는 문법임.
- 타입을 명시하면 `data` 내부의 `post.id`와 `post.title`도 자동으로 타입 체크가 됨.

#### 6-5. `blog2` 최종 코드

```tsx
// src/app/blog2/page.tsx (Client Component)
'use client';
import useSWR from 'swr';

const fetcher = <T,>(url: string): Promise<T> => fetch(url).then((r) => r.json());
type Photo = {
  id: string;
  title: string;
};

export default function Blog2Page() {
  const { data, error, isLoading } = useSWR<Photo[]>(
    'https://jsonplaceholder.typicode.com/photos',
    fetcher,
  );

  if (isLoading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;

  return (
    <ul>
      {data?.map((post: { id: string; title: string }) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  );
}
```

- `'use client'`가 있는 **client component**이므로 `async`/`await`를 쓸 수 없고, 대신 SWR이 `isLoading`, `error`, `data` 상태를 관리해 줌.
- `Suspense` + `use` 방식(`blog`)은 서버에서 fetch한 Promise를 넘기는 방식이고, SWR 방식(`blog2`)은 **클라이언트에서 직접 fetch**하는 방식이라는 점이 다름.

---

### 7. 중복된 요청 제거 및 데이터 캐시

#### 7-1. 요청 메모이제이션(request memoization)

- 중복된 fetch 요청을 제거하는 한 가지 방법은 **요청 메모이제이션(request memoization)** 을 사용하는 것임.
  - 즉, 같은 데이터를 여러 번 요청하지 않게 하려면 '요청 메모이제이션'을 사용할 수 있다는 의미임.
- 이 메커니즘을 사용하면, 하나의 렌더링 과정(single render pass) 안에서 **같은 URL과 옵션을 가진 GET 또는 HEAD 방식의 fetch 호출들은 하나의 요청으로 결합**됨.
  - 즉, 렌더링 중에 같은 주소와 설정으로 여러 번 `fetch()`를 호출하더라도, Next.js는 그것들을 하나의 네트워크 요청으로 통합해서 처리함.
- 이 작업은 자동으로 수행되며, fetch에 Abort 신호를 전달하여 작업을 취소(opt out)할 수 있음.
- 요청 메모이제이션은 **요청의 수명에 따라 범위가 지정됨.**

#### 7-2. 데이터 캐시

- Next.js의 **데이터 캐시**를 사용하여 fetch 중복을 제거할 수도 있음. 예를 들어, fetch 옵션에서 `cache: 'force-cache'`를 설정함.
- 데이터 캐시를 사용하면 현재 렌더 패스와 수신 요청에서 데이터를 공유할 수 있음.
- fetch를 사용하지 않고 대신 **ORM이나 데이터베이스를 직접 사용하는 경우** React `cache` 함수로 데이터 액세스를 래핑할 수 있음.

#### 7-3. 문서 코드 리뷰: React `cache()`

```ts
// src/lib/data.tsx (문서 예시)
import { cache } from 'react'
import { db, posts, eq } from '@/lib/db'

export const getPost = cache(async (id: string) => {
  const post = await db.query.posts.findFirst({
    where: eq(posts.id, parseInt(id)),
  })
})
```

- React의 `cache()` 함수를 이용해서 `getPost()` 결과를 **메모이제이션(캐시)** 함. (line 4)
- `cache()` 내부에서 `db.query.posts.findFirst()`로 데이터베이스에서 특정 게시글을 가져오고 있음. (line 5)
- 즉, 이 코드는 **"데이터베이스 쿼리를 캐싱하는 함수"** 예제임.
- 그런데 이 코드가 동작하려면 `@/lib/db` 안에 **데이터베이스 연결 설정과 `posts` 테이블 정의, `eq` 조건문 함수**가 있어야 함.
- 문서의 예제를 실행해 보기 위해서는 데이터베이스 연결이 필요하므로, 이번 시간에는 코드 리뷰까지만 진행함.

---

## [2026-11-18] 12주차: Server and Client Components (마무리) & Fetching Data

### 0. 오늘 한 일

- `acme-carousel`을 설치(`pnpm add acme-carousel`)하고 지난주에 이어 실습을 마무리함. (`gallery.tsx` 오류 해결, autoplay 적용, `Slide` import 문제 정리, `carousel` 라우팅 페이지 완성)
- 3-6 외부(서드 파티) component 중 **라이브러리 작성자를 위한 조언**을 학습함.
- 3-7 **환경 변수 노출 예방**(`NEXT_PUBLIC_`, `server-only`, `client-only`)을 학습함.
- Fetching Data 장을 시작하여 서버 컴포넌트/클라이언트 컴포넌트에서 데이터를 가져오는 방법을 학습하고, `use` Hook과 `Suspense`를 이용한 **스트리밍 실습**(`blog` 페이지)을 진행함.

---

### 1. 외부(서드 파티) component 실습 마무리

#### 1-1. `acme-carousel` 설치와 `gallery.tsx` 오류 해결

- `acme-carousel` 모듈을 설치하지 않은 상태에서 `gallery.tsx`를 작성하면 4번째 줄(`import { Carousel } from 'acme-carousel'`)에서 모듈을 찾지 못하는 오류가 발생함.
- 오늘 `carousel` 페이지를 만들 때 **pnpm으로 모듈을 설치**함. (`package.json`의 `dependencies`에 `acme-carousel`이 추가됨)

```bash
pnpm add acme-carousel
```

- 설치 후에는 4번째 줄의 모듈 오류가 사라지고, 14번째 줄 `<Carousel />`에는 필수 prop `items`가 없다는 타입 오류만 남음.
- `items`를 만들어서 `<Carousel items={items} />`로 전달하면 `gallery.tsx`의 오류가 모두 해결됨. (최종 코드는 1-3 참고)

#### 1-2. `carousel` 라우팅 페이지

- 지난주 문서의 예제처럼 `./carousel`(`'use client'`로 `Carousel`을 re-export한 파일)을 import하면, 이번 프로젝트에는 그 파일이 없어서 모듈을 찾지 못함.
- 이번 실습에서는 `'use client'`를 선언한 `Gallery`(`src/components/gallery.tsx`)가 이미 `acme-carousel`을 감싸고 있으므로, **래퍼를 따로 만들지 않고 `Gallery`를 그대로 사용**함.
- `page.tsx`는 `'use client'`가 없는 server component이고, 그 안에서 client component인 `Gallery`를 불러 쓰는 구조임.

```tsx
// src/app/carousel/page.tsx (Server Component)
import Gallery from '@/components/gallery';

export default function Page() {
  return (
          <div>
            <p>View pictures</p>
            {/* Gallery is a Client Component, so it can be used directly here */}
            <Gallery />
          </div>
  );
}
```

#### 1-3. Autoplay Carousel 적용 (`Slide` 문제 정리)

- 수업에서는 좌우 버튼을 누르지 않아도 슬라이드가 자동으로 동작하도록 `Slide` 컴포넌트를 추가해 보았음.
- `Slide`는 named export가 아니라 default export이므로 `{ Carousel, Slide }`로 import하면 오류가 발생함. (11주차 6-5 참고)
- 직접 확인해 보니 `acme-carousel`의 **default export는 `Carousel` 자체**(`export default Carousel`)였음.
  - 즉 `import Slide from 'acme-carousel'`은 `Carousel`에 다른 이름을 붙인 것과 같아서 따로 import할 필요가 없음.
  - `{ Carousel, Slide }`와 `import Slide from ...`를 함께 쓰면 `Slide`가 **중복 선언**되어 오류가 발생함.
- 자동 전환은 `Carousel`의 **`autoplay` prop**으로 설정함. (`CarouselProps`의 `autoplay?: AutoplayConfig`)

| 옵션 | 의미 |
| --- | --- |
| `enabled` | autoplay 사용 여부 |
| `interval` | 자동 전환 간격(밀리초) |
| `pauseOnHover` | 마우스를 올리면 일시 정지 |
| `pauseOnFocus` | 포커스가 있으면 일시 정지 |

- 처음에는 `delay: 200`으로 작성했으나, `AutoplayConfig`에는 `delay`가 없고 **`interval`** 이 맞는 옵션 이름이었음.
- 이미지는 `https://picsum.photos/`에서 직접 가져온 주소로 교체하고, 크기는 `1200/1800`으로 키움. (원본 해상도가 작으면 크게 표시할 때 흐려짐)
- 지난주 6-3에서 복사한 `components/styles.css`는 `gallery.tsx`에서 `import './styles.css'`로 계속 사용함.

```tsx
// src/components/gallery.tsx (최종)
'use client';

import './styles.css';
import { Carousel } from 'acme-carousel';

export default function Gallery() {
  // 예제용 이미지 목록 (public/images에 파일을 두거나 외부 URL 사용)
  const items = [
    { id: '1', src: 'https://picsum.photos/id/237/1200/1800', alt: 'Landscape 1' },
    { id: '2', src: 'https://picsum.photos/seed/picsum/1200/1800', alt: 'Landscape 2' },
    { id: '3', src: 'https://picsum.photos/1200/1800?grayscale', alt: 'Landscape 3' },
  ];

  return <Carousel items={items} autoplay={{ enabled: true, interval: 3000, pauseOnHover: true }} />;
}
```

---

### 2. 3-6 외부(서드 파티) component: 라이브러리 작성자를 위한 조언

- component 라이브러리를 빌드하는 경우, **client 전용 기능에 의존하는 진입점에 `"use client"` 지시문을 추가**함.
- 이렇게 하면 사용자가 **래퍼를 만들 필요 없이** component를 server component로 가져올 수 있음.
  - 지난주 `acme-carousel`은 `"use client"`가 없어서 `Gallery` 같은 래퍼가 필요했음.
- 일부 번들러는 `"use client"` 지시어를 **제거**할 수 있음.
  - `React Wrap Balancer`와 `Vercel Analytics` 저장소에서 `"use client"` 지시어가 포함되도록 **esbuild를 구성하는 방법**의 예를 확인할 수 있음.

---

### 3. 3-7 환경 변수 노출 예방

#### 3-1. 문제 상황

- JavaScript 모듈은 server component와 client component 모듈 **사이에서 공유**될 수 있음.
- 따라서 **실수로 server 전용 코드를 client로 가져올 수도** 있음.
- 예를 들어 다음 함수에는 client에 노출되면 안 되는 `API_KEY`가 포함되어 있음.

```ts
// lib/data.ts
export async function getData() {
  const res = await fetch('https://external-service.com/data', {
    headers: {
      authorization: process.env.API_KEY,
    },
  })

  return res.json()
}
```

#### 3-2. Next.js의 동작

| 구분 | 동작 |
| --- | --- |
| `NEXT_PUBLIC_` 접두사가 붙은 환경 변수 | client 번들에 **포함됨** |
| 접두사가 붙지 않은 환경 변수 | Next.js에서 **빈 문자열로 대체됨** |

- 결과적으로 client에서 `getData()`를 가져와서 **실행할 수는 있지만 예상대로 작동하지 않음**. (`API_KEY`가 빈 문자열이 되므로 인증에 실패함)
- 오류 없이 실행되기 때문에 오히려 원인을 찾기 어려울 수 있음.

#### 3-3. `server-only` / `client-only` 패키지

- client component에서 실수로 사용되는 것을 막으려면 **`server-only` 패키지**를 사용할 수 있음.
- 반대로 **`client-only` 패키지**는 client 전용 로직이 포함된 모듈을 표시하는 데 사용할 수 있음. (예: `window` 객체에 접근하는 코드)

```bash
npm install server-only
```

- Next.js에서 `server-only` 또는 `client-only`를 설치하는 것은 **선택 사항**임.
  - 그러나 lint 규칙에서 불필요한 종속성을 표시하는 경우, 문제를 방지하기 위해 해당 종속성을 설치할 수 있음.
- Next.js는 `server-only`와 `client-only` 모듈의 import를 **내부적으로 처리**하여, 모듈이 잘못된 환경에서 사용될 경우 더 명확한 오류 메시지를 제공함.
  - 패키지 매니저(npm 등)에서 제공하는 해당 패키지의 내용 자체는 Next.js에서 사용되지 않음.
- 또한 Next.js는 `noUncheckedSideEffectImports` 옵션이 활성화된 TypeScript 환경을 위해, `server-only`와 `client-only`에 대한 **자체 타입 선언**을 제공함.

---

### 4. Fetching Data (데이터 가져오기)

#### 4-1. 개요

- 서버 및 클라이언트 컴포넌트에서 데이터를 fetch하는 방법과, 데이터에 따라 달라지는 컴포넌트를 **스트리밍**하는 방법을 학습함.

#### 4-2. 서버 컴포넌트에서 fetch하기

- 서버 컴포넌트에서 데이터를 fetch하는 방법은 두 가지임.
  1. fetch API
  2. ORM 또는 데이터베이스

**[1. fetch API 사용]**

- fetch API를 사용하여 컴포넌트를 **비동기식 함수(`async`)** 로 변환하고, 다음 fetch의 호출을 `await`로 기다림.

```tsx
// app/blog/page.tsx (문서 예시)
export default async function Page() {
  const data = await fetch('https://api.vercel.app/blog')
  const posts = await data.json()
  return (
          <ul>
            {posts.map((post) => (
                    <li key={post.id}>{post.title}</li>
            ))}
          </ul>
  )
}
```

**알아두면 좋은 정보**

- fetch 응답은 기본적으로 **캐싱되지 않음**.
- 그러나 Next.js는 라우팅 페이지를 **미리 렌더링**하고, 성능 향상을 위해 **출력은 캐싱**됨.
- **동적 렌더링**을 사용하려면 `{ cache: 'no-store' }` 옵션을 사용함.
- 개발 중에는 가시성과 디버깅을 개선하기 위해 fetch 호출을 기록할 수 있음. (logging API 참고)
- 서버 컴포넌트에서 `await` 없이 fetch의 Promise를 client component에 넘기고, client에서 `use`로 읽는 방식도 있음. (13주차 참고)

**[2. ORM 또는 데이터베이스를 사용]**

- 서버 컴포넌트는 서버에서 렌더링되기 때문에, ORM이나 데이터베이스 클라이언트를 사용해서 **안전하게 데이터베이스 쿼리를 실행**할 수 있음.
- 마찬가지로 컴포넌트를 비동기 함수로 변환하고 호출을 `await`하면 됨.

```tsx
// app/blog/page.tsx (문서 예시)
import { db, posts } from '@/lib/db'

export default async function Page() {
  const allPosts = await db.select().from(posts)
  return (
          <ul>
            {allPosts.map((post) => (
                    <li key={post.id}>{post.title}</li>
            ))}
          </ul>
  )
}
```

> ORM(Object-Relational Mapping): 객체 지향 프로그래밍 언어와 관계형 데이터베이스 간의 데이터를 자동으로 변환해 주는 기술임.

#### 4-3. 클라이언트 컴포넌트에서 fetch하기

- 클라이언트 컴포넌트에서 데이터를 fetch하는 방법도 두 가지임.
  1. React의 `use` Hook
  2. SWR 또는 React 쿼리와 같은 통신 라이브러리

**[1. `use` Hook을 사용한 스트리밍 데이터]**

- React의 `use` Hook을 사용하여 서버에서 클라이언트로 데이터를 **스트리밍**함.
- **서버 컴포넌트에서 데이터를 먼저 fetch하고, 그 결과(promise)를 클라이언트 컴포넌트에 prop으로 전달**함.

| 구분 | `async` / `await fetch()` |
| --- | --- |
| 서버 컴포넌트 | `async`가 가능하므로 `await fetch()` 사용 가능 |
| 클라이언트 컴포넌트 | `async`가 불가능하므로 **직접 fetch가 불가능**함. (렌더링 중 fetch 금지) |

- 이런 이유 때문에 **서버에서 fetch한 결과를 prop으로 넘기고, 클라이언트에서는 `use(promise)`를 써서 데이터를 가져옴.**

#### 4-4. 실습: `use` Hook을 사용한 스트리밍 (`blog` 페이지)

**[실습1] blog 라우팅 페이지 (server component)**

- 문서 예시의 `getPosts()` 자리에 fetch 함수를 사용하고, 주석(`Don't await the data fetching function`)처럼 **`await`를 쓰지 않음**.
  - `await`를 쓰지 않으므로 `posts`에는 데이터가 아니라 **Promise**가 담김.
- 우리 프로젝트에서는 fetch를 `src/lib/getPosts.tsx`로 분리하여 사용함. (함수에 `async`/`await`를 쓰지 않고 Promise를 그대로 반환)

```tsx
// src/lib/getPosts.tsx
export default function getPosts(url: string) {
  const res = fetch(url);
  const json = res.then((r) => r.json());

  return json;
}
```

```tsx
// src/app/blog/page.tsx (Server Component)
import Posts from '@/components/posts';
import { Suspense } from 'react';
import getPosts from '@/lib/getPosts';

export default function Page() {
  // Don't await the data fetching function
  const posts = getPosts('https://jsonplaceholder.typicode.com/posts');

  return (
          <Suspense fallback={<div>Loading...</div>}>
            <Posts posts={posts} />
          </Suspense>
  );
}
```

**[실습2] Posts 컴포넌트 (client component)**

- 클라이언트 컴포넌트(`posts.tsx`)는 문서에 있는 것을 그대로 사용해도 됨.
- 다만 `src/`를 사용하는 경우 **라우팅 페이지를 제외한 일반 컴포넌트는 `src/components/` 아래에 모아 놓는 것**이 좋음.
  - 필요에 따라 `src/components/ui`처럼 서브 디렉토리를 만들어 관리함. (슬라이드는 `@/ui/posts`지만 우리는 `@/components/posts`를 사용함)

```tsx
// src/components/posts.tsx (Client Component)
'use client';

import { use } from 'react';

export default function Posts({ posts }: { posts: Promise<{ id: string; title: string }[]> }) {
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

**[실습3] layout에 Blog 메뉴(Navigator) 추가**

- 테스트를 위해 `RootLayout`의 `<nav>`에 `/blog` 링크를 추가함.

```tsx
// src/app/layout.tsx (nav 일부)
<Link href="/carousel">Carousel</Link>&nbsp;|&nbsp;
<Link href="/blog">Blog</Link>
```

#### 4-5. 코드 설명

- 위의 예(`/blog/page.tsx`)에서 `<Posts>` 컴포넌트는 **`<Suspense>` 안에 싸여 있음**.
  - 즉, promise가 해결되는 동안 **fallback(`Loading...`)이 표시됨.**
- `posts.tsx`의 코드 설명
  - line 3: `use`를 import함.
  - line 10: Promise로부터 받은 객체를 사용하기 위해 `use(posts)`를 사용함.
  - `posts`의 타입은 `Promise<{ id: string; title: string }[]>`로, 데이터 배열이 아니라 **Promise**를 받는다는 점에 주의함.

**동작 순서**

1. 서버 컴포넌트(`Page`)가 `getPosts()`를 호출함. (`await` 없이 Promise만 만들어 둠)
2. `Page`가 Promise를 `Posts`(client component)에 prop으로 전달함.
3. Promise가 해결되기 전에는 `<Suspense>`의 `fallback`(`Loading...`)이 먼저 표시됨.
4. 클라이언트의 `Posts`가 `use(posts)`로 Promise를 읽음.
5. Promise가 해결되면 `Loading...` 대신 게시글 제목 목록(`<ul>`)이 렌더링됨.

---

## [2026-11-11] 11주차: Server and Client Components (이어서)

### 0. 오늘 한 일

- 지난주에 실습한 Context provider(`ThemeProvider`, `ThemeStatus`) 코드를 **한 줄씩 다시 설명**하며 복습함. (유니온 타입, `useEffect` 패턴, 속성 선택자 등)
- Context provider의 **실행 과정 리뷰, 동작 순서, 순서도 형식 정리**를 학습함.
- 3-6 외부(서드 파티) component의 이론을 학습하고, `acme-carousel`을 사용한 `Gallery` 실습을 진행함.

---

### 1. Context provider 실습 코드 설명 (복습)

#### 1-1. Context 생성 (`ThemeProvider.tsx`, client component)

- `createContext(...)`로 Context 객체를 생성하여 theme state를 공유함.
- `<{...}>` 부분은 **타입** 부분임.
  - `theme`: `'light'` 또는 `'dark'` 중 하나임.
  - `toggleTheme`: 아무 인자도 받지 않고, 반환값도 없는 함수라는 의미임.
- 초기값(default value)은 **provider가 없을 때 사용할 fallback value**임.
  - React에서는 `createContext()`를 호출할 때 기본값이 반드시 있어야 함.
  - 보통은 실제 동작하지 않는 빈 함수(`() => {}`)를 기본으로 넣어 둠.
  - 실제 동작은 `ThemeProvider` 컴포넌트에서 설정함.

```tsx
export const ThemeContext = createContext<{
  theme: 'light' | 'dark';
  toggleTheme: () => void;
}>({
  theme: 'light',
  toggleTheme: () => {},
});
```

#### 1-2. `useState`와 유니온 타입

- `useState<'light' | 'dark'>('light')`에서 `<'light' | 'dark'>`는 TypeScript의 **유니온 타입(Union Type)** 이며, 초기값은 `'light'`라는 의미임.

```tsx
const [theme, setTheme] = useState<'light' | 'dark'>('light');
```

**TypeScript의 유니온 타입(Union Type)이란?**

- `|`(파이프)로 여러 타입을 연결해서 "이 값은 각각의 타입 중 하나가 될 수 있다"는 것을 지정함.
- 문자열 리터럴 유니온 타입의 경우 state 값으로 `'light'` 또는 `'dark'`만 설정할 수 있어, **코드 자동완성과 타입 안정성이 향상**됨.

#### 1-3. `useEffect`로 테마를 HTML 문서 전체에 적용하기

- 아주 전형적인 패턴이며, `useEffect` Hook은 컴포넌트가 렌더링된 **후** 부수 효과(side effect)를 실행하기 위한 함수임.

```tsx
useEffect(() => {
  if (typeof window !== 'undefined') {
    document.documentElement.dataset.theme = theme;
  }
}, [theme]);
```

**① if문의 조건절: "현재 실행 환경이 브라우저인지 확인"**

- 서버 사이드 렌더링(SSR) 단계에서는 `window` 객체가 없음.
- 만약 서버에서 `window`를 참조하면 오류가 발생함. (`ReferenceError: window is not defined`)
- 따라서 `typeof window !== 'undefined'`는 "클라이언트(브라우저) 환경일 때만 실행하라"는 뜻임.

**② `document.documentElement.dataset.theme = theme`의 의미**

- `document.documentElement`는 HTML 문서의 `<html>` 요소를 가리킴.
- `.dataset.theme = theme`은 `<html>` 태그에 `data-theme` 속성을 추가하는 코드임.
- 예를 들어 theme state 값이 `"dark"`라면 `<html data-theme="dark">`가 됨.

**③ 두 번째 인자 `[theme]` = 의존성 배열(dependency array)**

- `theme` 값이 변경될 때마다 `useEffect` 안의 코드가 **다시 실행**됨.
- 즉, 테마가 바뀔 때마다 HTML의 `data-theme` 속성도 업데이트됨.

#### 1-4. CSS 속성 선택자(Attribute Selector)

- 위 방법을 사용하면 CSS에서 **속성을 조건으로** 스타일을 다르게 지정할 수 있음.

```css
html[data-theme='light'] {
  background-color: white;
  color: black;
}

html[data-theme='dark'] {
  background-color: black;
  color: white;
}
```

- `html[data-theme='light']`는 **속성 선택자**로, CSS에서 클래스(`.class`)나 아이디(`#id`)처럼 요소를 선택하는 또 다른 방법임.
- 속성 선택자는 class를 여러 개 붙이는 경우보다 **스타일 충돌을 줄일 수 있음**.

#### 1-5. `toggleTheme`과 `ThemeContext.Provider`

```tsx
const toggleTheme = () => { setTheme((t) => (t === 'dark' ? 'light' : 'dark')) }
return (
        <ThemeContext.Provider value={{ theme, toggleTheme }}>
          {children}
        </ThemeContext.Provider>
)
```

- theme state를 **삼항 연산자**로 토글하여 `setTheme` 함수를 이용해 `toggleTheme`에 저장함.
- `ThemeContext.Provider`는 무엇일까?
  - `createContext` 함수를 호출하면 React가 Context 객체 하나를 만들어 줌.
  - 이 객체 안에는 여러 속성이 있는데, 대표적인 것이 `ThemeContext.Provider`, `ThemeContext.Consumer`임.
  - 즉, **Provider는 `createContext()`를 호출하면 자동으로 생성되는 React 컴포넌트**임.
- 따라서 `ThemeContext.Provider` 컴포넌트에 현재 theme state와 함께 `toggleTheme` 함수도 함께 props(`value`)로 전달함.
  - 하위 컴포넌트에서는 현재 theme state를 알 수 없기 때문에, 버튼 쪽으로 `toggleTheme` 함수와 theme state를 함께 전달하는 것임.

#### 1-6. 테마 토글 버튼 (`ThemeStatus.tsx`, client component)

- `ThemeContext`를 사용하기 위해 `ThemeProvider` 파일에서 import함.
- `useContext` 함수를 이용해서 `ThemeContext`에서 전달받은 `theme`와 `toggleTheme`를 추출함.
- 클릭 이벤트가 발생하면 추출된 `toggleTheme` 함수가 실행되고, 버튼 내의 삼항 연산자를 사용하여 버튼의 모양을 교체함.

```tsx
const { theme, toggleTheme } = useContext(ThemeContext)
// ...
<button onClick={toggleTheme} aria-label="toggle theme">
        Theme: {theme === 'dark' ? '🌑 Dark' : '☀️ Light'}
</button>
```

- `aria-label` 속성: 텍스트가 없거나 불분명할 때, 화면 낭독기 등 보조 기술이 버튼의 역할을 설명하도록 **접근성 이름**을 제공함.
- `aria`: Accessible Rich Internet Applications(접근 가능한 풍부한 인터넷 애플리케이션)의 약자임.

#### 1-7. RootLayout 수정 (server component)

- `ThemeProvider`와 `ThemeStatus`(버튼) 컴포넌트 사용을 위해 import를 추가함.
- `ThemeStatus`는 출력을 원하는 곳에 삽입함. (`<header>` 안)
- `ThemeProvider`는 `<header>`, `<main>`, `<footer>`를 감싸 줌.

**`{children}`만 감싸면 최적화된다는 문서 설명은 우리의 경우에 동작하지 않음**

- 문서에서는 `{children}`을 감싸면 최적화할 수 있다고 되어 있지만, 우리의 경우에는 동작하지 않음.
- 왜냐하면 우리는 **CSS의 속성 선택자로 `html`을 사용**했기 때문임. (`html[data-theme=...]`)

**그런데 `<body>`를 감싸도, `<html>`을 감싸도 동작하는 이유는?**

- `RootLayout` 컴포넌트의 `return` 내부를 보면 일반 HTML처럼 보이지만, 실제로 Next.js에서는 `<html>`과 `<body>`도 **React의 JSX 엘리먼트로 렌더링**됨.
- 즉, 렌더링 트리 상으로는 다르게 보여도, `useEffect`에서 **직접 DOM을 조작**하기 때문에 결과적으로 똑같이 보이는 것임.
- 코드가 완성되면 브라우저의 개발자 도구로 테마가 변할 때의 엘리먼트(`<html data-theme="...">`) 상태를 관찰해 볼 것.

---

### 2. Context provider의 실행 과정 리뷰

**① Context 생성 (`ThemeProvider.tsx`)**

- `createContext(...)`로 Context 객체를 만듦. 초기값(default value)은 provider가 없을 때 사용할 fallback값임. (여기서는 `theme: 'light'`, `toggleTheme: () => {}`)
- 이 파일 내부에서 `ThemeProvider` 컴포넌트를 정의함.
  - `useState`로 theme 상태를 관리함. (예: `'light' | 'dark'`)
  - `toggleTheme` 함수는 `setTheme`을 호출해 상태를 변경함.
  - `useEffect`로 상태 변경 시 `document.documentElement.dataset.theme`에 값을 기록함. (전역 스타일 적용 용도)
  - `ThemeContext.Provider`에 `value={{ theme, toggleTheme }}`를 넣고 `children`을 감싸 줌.
- **[요약]** 상태(state)와 상태를 바꾸는 함수(toggle)를 만든 뒤 Provider의 `value`로 내려 줌. 상태는 Provider 내부에 보관됨.

**② Provider 배치 (`RootLayout`)**

- `RootLayout`에서 `ThemeProvider`로 루트(또는 필요한 하위 트리)를 감싸 줌.
- 이렇게 하면 Provider 하위에 렌더링되는 모든 컴포넌트들이 `ThemeContext`에 접근할 수 있음.
- `children`은 `RootLayout`으로 전달된 자식 컴포넌트들을 의미하고, Provider가 그들을 감싸므로 자식들이 Context에 접근 가능해짐.

**③ Consumer 사용 (`ThemeStatus.tsx`)**

- `ThemeStatus`는 `'use client'`로 클라이언트 컴포넌트이며, `useContext(ThemeContext)`를 사용해 `value`를 읽어 들임.
- UI에서는 theme 값을 표시하고, 버튼 클릭 시 `toggleTheme()`을 호출함.

---

### 3. Context provider의 동작 순서 (버튼 클릭 시 흐름)

1. 사용자가 `ThemeStatus`의 버튼을 클릭함.
2. `toggleTheme()` 호출. (`ThemeStatus`가 Provider의 함수를 호출)
3. Provider 내부의 `setTheme`이 실행되어 theme 상태가 변경됨.
4. 상태 변경으로 Provider와 그 하위 컴포넌트들이 **리렌더링**되어 theme 값이 최신으로 반영됨.
5. `useEffect`가 실행되어 `document.documentElement.dataset.theme` 값도 갱신됨. (글로벌 스타일 반영)

---

### 4. Context provider 순서도 형식으로 정리

- Theme Context의 동작 흐름을 순서도 형식으로 정리한 것이며, 각 단계에 대응하는 파일/위치를 괄호 안에 표기함.

| 단계 | 내용 | 파일/위치 |
| --- | --- | --- |
| 1. 앱 시작 / RootLayout 렌더 | `RootLayout`이 렌더되고 `ThemeProvider`로 `children`을 감쌈 | `layout.tsx` → `ThemeProvider` 사용 |
| 2. Context 생성(초기화) | `ThemeContext = createContext(...)`가 정의되어 있음 (기본값 제공) | `src/components/ThemeProvider.tsx` |
| 3. Provider 인스턴스 생성 | `ThemeProvider`가 실행되어 내부 state(`theme`, `setTheme`) 생성(`useState`), Provider의 `value = { theme, toggleTheme }`로 설정 | `src/components/ThemeProvider.tsx` |
| 4. 하위 트리 렌더링 | Provider로 감싼 `children`(페이지/컴포넌트)이 렌더됨. 이 하위 트리는 Context에 접근 가능 | `layout.tsx` → `children` |
| 5. Consumer 사용: `ThemeStatus` 렌더 | `useContext(ThemeContext)`로 `{ theme, toggleTheme }`를 가져옴 | `src/components/ThemeStatus.tsx` |
| 6. 사용자 상호작용: 버튼 클릭 | 버튼을 클릭하면 `toggleTheme()` 호출 | `ThemeStatus.tsx` 클릭 → `ThemeProvider`의 `toggleTheme` 실행 |
| 7. 상태 변경 내부 처리 | `toggleTheme`가 `setTheme`을 호출하여 theme 상태를 변경 (예: `'light'` → `'dark'`) | `ThemeProvider.tsx` |
| 8. 부수효과 실행(`useEffect`) | theme 변경으로 `useEffect`가 실행되어 `document.documentElement.dataset.theme = theme`로 설정 | `ThemeProvider.tsx`의 `useEffect` |
| 9. 리렌더링 전파 | state 변경으로 Provider와 그 하위 Consumer들이 최신 `value`를 받아 리렌더링됨. `ThemeStatus`는 새 theme 값을 받아 UI(아이콘/텍스트)를 갱신 | - |
| 10. 결과: 레이아웃/스타일 반영 | `data-theme` 속성 변경을 바탕으로 CSS(`[data-theme="dark"]` 등)가 적용되면 실제 시각적 테마 변경이 화면에 반영됨 | 전역 CSS(`globals.css`) |

**Flowchart**

```text
RootLayout 렌더
      ↓
ThemeProvider 생성 (useState: theme)
      ↓
Provider value 제공 -> children 렌더
      ↓
ThemeStatus(useContext) 읽음
      ↓
사용자 클릭 -> toggleTheme() 호출
      ↓
setTheme(newTheme) 실행 (state 변경)
      ↓
useEffect 실행 -> document.dataset.theme 업데이트
      ↓
Provider & Consumer 리렌더 -> UI 갱신
```

---

### 5. 3-6 외부(서드 파티) component

> 이 절은 **이론 위주**로 학습함. (실습은 6장 참고)

#### 5-1. 문서 내용

- client 전용 기능에 의존하는 외부 component를 사용하는 경우, 해당 component를 **client component에 래핑**하여 예상대로 작동하는지 확인할 수 있음.
- 예를 들어 `<Carousel />`은 `acme-carousel` 패키지에서 가져올 수 있음.
- 이 component는 `useState`를 사용하지만 `"use client"` 지시문은 없음.
- 그렇다면 `"use client"` 지시문 없이 어떻게 사용할 수 있을까?
  - **client component 내에서** `<Carousel />`을 사용하면 예상대로 작동함.

```tsx
// app/gallery.tsx
'use client'

import { useState } from 'react'
import { Carousel } from 'acme-carousel'

export default function Gallery() {
  const [isOpen, setIsOpen] = useState(false)

  return (
          <div>
            <button onClick={() => setIsOpen(true)}>View pictures</button>
            {/* Works, since Carousel is used within a Client Component */}
            {isOpen && <Carousel />}
          </div>
  )
}
```

- 그러나 **server component 내에서 직접 사용하려고 하면 오류가 발생**함.
  - Next.js가 `<Carousel />`이 client 전용 기능을 사용하고 있다는 것을 알지 못하기 때문임.
- 이 문제를 해결하려면 client 전용 기능에 의존하는 외부 component를 **자체 client component로 래핑**할 수 있음.

```tsx
// app/carousel.tsx
'use client'

import { Carousel } from 'acme-carousel'

export default Carousel
```

- 이제 server component 내에서 `<Carousel />`을 직접 사용할 수 있음.

```tsx
// app/page.tsx (Server Component)
import Carousel from './carousel'

export default function Page() {
  return (
          <div>
            <p>View pictures</p>
            {/* Works, since Carousel is a Client Component */}
            <Carousel />
          </div>
  )
}
```

| 사용 위치 | `"use client"` 없는 외부 component 직접 사용 | 해결 방법 |
| --- | --- | --- |
| client component 내부 | 가능함 | - |
| server component 내부 | **오류 발생** | `'use client'`를 선언한 파일에서 re-export하여 래핑 |

---

### 6. 외부(서드 파티) component 실습

#### 6-1. 문서대로 `gallery.tsx`를 작성하면 발생하는 오류

**① 모듈 미설치 오류**

```text
Cannot find module 'acme-carousel' or its corresponding type declarations. ts(2307)
```

- 먼저 모듈을 설치하면 오류를 해결할 수 있음.

**② 모듈 설치 후 `<Carousel />` 사용 시 오류**

```text
Property 'items' is missing in type '{}' but required in type 'CarouselProps'. ts(2741)
```

- `Carousel` 컴포넌트의 타입 정의(`CarouselProps`)에 **필수 prop인 `items`가 정의**되어 있어서, `<Carousel />`를 props 없이 렌더링해서 발생하는 타입 에러임.
- `items`에서 사용할 이미지는 `https://picsum.photos/`의 더미를 사용함.

#### 6-2. 문서의 코드를 수정한 `gallery.tsx`

- 문서의 코드를 다음과 같이 수정함. (`items` 배열을 추가하고 `<Carousel items={items} />`로 전달)

```tsx
// src/components/gallery.tsx
'use client'

import { Carousel } from 'acme-carousel'

export default function Gallery() {
  // 예제용 이미지 목록 (public/images에 파일을 두거나 외부 URL 사용)
  const items = [
    { id: '1', src: 'https://picsum.photos/id/1015/800/600', alt: 'Landscape 1' },
    { id: '2', src: 'https://picsum.photos/id/1016/800/600', alt: 'Landscape 2' },
    { id: '3', src: 'https://picsum.photos/id/1018/800/600', alt: 'Landscape 3' },
  ]

  return (
          <Carousel
                  items={items}
          />
  )
}
```

#### 6-3. 스타일 적용 문제

- 오류 수정 후에도 동작은 하지만 **이미지가 첫 페이지에 모두 출력**되어 정상 동작이라고 할 수는 없음.
- 이유는 `acme-carousel`에서 제공하는 **style이 적용되지 않아서**임.
- style은 `node_modules/acme-carousel/dist/styles.css` 경로에 있지만, 이렇게 특정 모듈에 있는 스타일을 사용할 경우 `global.css`에 import해서 사용하는 것이 일반적임.

```css
@import 'acme-carousel/dist/styles.css';
```

- 하지만 이번 경우에는 `acme-carousel`의 특성 때문에 **오류가 발생**함.
- 이런 경우라면 스타일을 `components/`에 **복사해서** 사용함. (위치는 다른 곳이라도 상관 없음)
  - `gallery.tsx`에 `import './styles.css'`를 추가함.

> Carousel: 웹사이트나 앱에서 여러 개의 이미지, 비디오, 텍스트 등의 콘텐츠를 일정한 간격으로 순서대로 보여주는 UI 요소임.

#### 6-4. `acme-carousel`의 주요 옵션 및 기능

- 자동 전환(autoplay)
- 반응형(responsive)
- 지원 터치/스와이프 제어(touch/swipe)
- 가상화(virtualization) 및 지연 로딩(lazy loading)
- 접근성(accessibility) 기능
- 고급 애니메이션 및 3D 효과 등
- 자세한 설명은 https://www.npmjs.com/package/acme-carousel 에서 확인할 수 있음.

#### 6-5. Autoplay Carousel 적용

- 먼저 테스트를 위해서 `RootLayout`에 carousel 메뉴를 추가함.
- `gallery.tsx` 수정: 좌우 버튼을 누르지 않아도 슬라이드가 **자동으로 동작**하도록 `Slide` 컴포넌트를 추가함.
- 그런데 `Slide`는 named export가 아니라 **default export**이기 때문에 `{ Carousel, Slide }`처럼 import하면 오류가 발생함.

```text
Module '"acme-carousel"' has no exported member 'Slide'. Did you mean to use 'import Slide from "acme-carousel"' instead? ts(2614)
```

- 따라서 default export로 import함.

```tsx
import { useState } from 'react'
import { Carousel } from 'acme-carousel'
import Slide from 'acme-carousel'
```

- 사용하던 line 7의 state 구문(`useState`)을 삭제함.

<!-- TODO: 이후 Slide 적용 코드와 carousel 페이지 실습 내용은 스크린샷에 없어 작성하지 않음. 실습을 마치면 추가할 것 -->

---

## [2026-11-04] 10주차: Server and Client Components (이어서)

### 0. 오늘 한 일

- 3-3 server에서 client component로 데이터 전달의 나머지(`use` Hook, 직렬화)를 학습함.
- 3-4 server 및 client component 인터리빙(interleaving) 실습(`ClientLayout`, `ServerContent`, `interleaved` 페이지)을 완료함.
- Context의 개념과 Next.js에서 사용할 때의 고려사항을 학습함.
- 3-5 Context provider 실습(`ThemeProvider`, `ThemeStatus`로 light/dark 테마 토글)을 완료함.

---

### 1. 3-3 server에서 client component로 데이터 전달 (이어서)

- 다른 방법으로는 `use` Hook을 사용해 server component에서 client component로 데이터를 **스트리밍**할 수도 있음. (Fetching Data 장에서 소개함)
- client component에 전달되는 props는 React로 **직렬화(serialization)가 가능**해야 함.

**직렬화(serialization)란?**

- 메모리에 있는 복잡한 데이터를 **바이트의 연속 형태로 변환**하는 과정임.
- 자바스크립트의 객체나 배열처럼 구조가 있는 데이터를 파일로 저장하거나 네트워크로 전송하기 쉽게 만드는 과정임.
- React나 Next.js 같은 프레임워크는 컴포넌트의 상태나 트리 구조를 **서버에서 직렬화**하여 클라이언트로 전송하고, **클라이언트에서 역직렬화**하는 과정을 자주 수행함.

---

### 2. 3-4 server 및 client component 인터리빙

#### 2-1. 개념

- 인터리빙(Interleaving)은 여러 데이터 블록이나 비트를 섞어서 전송/처리하여 오류 발생 시 영향을 최소화하는 기술임.
- 문서에서는 server component와 client component가 **섞여서(interleaved)** 동작할 때 자주 등장하는 패턴을 말함.
- server component의 props를 client component에 전달할 수 있고, 이를 통해 client component 안에서 server에서 렌더링된 UI를 시각적으로 중첩할 수 있음.
- `<ClientComponent>`에 **공간(slot)** 을 만들고 `children`을 끼워 넣는 패턴이 일반적임.

```tsx
// app/ui/modal.tsx (문서 예시)
'use client'

export default function Modal({ children }: { children: React.ReactNode }) {
  return <div>{children}</div>
}
```

- 예를 들어 client의 state로 표시 여부를 toggle하는 `<Modal>` 안에, server에서 데이터를 가져오는 `<Cart>`가 있는 경우임.
- 부모 server component(`<Page>`)가 `<Modal>`의 자식으로 `<Cart>`를 전달함. (Modal을 불러오는 곳이 Page이므로 Page가 parent가 됨)

```tsx
// app/page.tsx (문서 예시)
import Modal from './ui/modal'
import Cart from './ui/cart'

export default function Page() {
  return (
          <Modal>
            <Cart />
          </Modal>
  )
}
```

- 이 패턴에서는 모든 server component(props 포함)가 server에서 **미리 렌더링**됨.
- 생성된 RSC 페이로드에는 component 트리 안에서 client component가 렌더링되어야 하는 위치에 대한 **참조**가 포함됨.

**실습 전 정리**

- 클라이언트 컴포넌트가 **껍데기** 역할을 하고, 서버 컴포넌트가 그 안의 내용(`children`)으로 들어오는 구조임.
- Next.js 기본 동작
  - Server Component → 서버에서 렌더링됨. (데이터 패칭 가능)
  - Client Component → 브라우저에서 렌더링됨. (상호작용 가능)
- 즉 **서버 컴포넌트 안에 클라이언트 컴포넌트를 넣을 수는 있지만, 반대는 직접적으로는 불가능**함.
- 그래서 클라이언트 컴포넌트 안에 만든 `children` 슬롯에 서버 컴포넌트를 **끼워 넣는** 방식으로 둘을 섞어 쓰자는 아이디어가 interleaving임.

#### 2-2. 실습

**[실습1] ClientLayout 컴포넌트 (client)**

- `children`을 받는 껍데기 역할이며, `{children}` 자리가 slot임.

```tsx
// src/components/ClientLayout.tsx (Client Component)
'use client';

export default function ClientLayout({ children }: { children: React.ReactNode }) {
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

**[실습2] ServerContent 컴포넌트 (server)**

- `'use client'`가 없으므로 server component이고, `async` 함수라서 컴포넌트 안에서 바로 `await fetch`를 사용할 수 있음.
- 데이터는 `jsonplaceholder.typicode.com`(테스트용 가짜 API 사이트)에서 가져옴.
- 슬라이드는 `https://`를 사용하지만 우리 코드는 `http://`로 작성되어 있음.

```tsx
// src/components/ServerContent.tsx (Server Component)
export default async function ServerContent() {
  const data = await fetch('http://jsonplaceholder.typicode.com/posts/1').then((r) => r.json());
  return <p>서버에서 가져온 제목: {data.title}</p>;
}
```

**[실습3] interleaved 라우팅 페이지 (server)**

- 일반적인 라우팅 페이지와 동일하며, 작성한 두 컴포넌트를 섞어서 렌더링함.
- `/interleaved` 주소로 접근함. (현재 `layout.tsx`의 nav에는 이 페이지의 링크를 추가하지 않았고, 주소창에 직접 입력해서 확인함)

```tsx
// src/app/interleaved/page.tsx (Server Component)
import ClientLayout from '@/components/ClientLayout';
import ServerContent from '@/components/ServerContent';

export default function Page() {
  return (
          <ClientLayout>
            <ServerContent />
          </ClientLayout>
  );
}
```

**동작 과정**

1. Next.js는 먼저 `ServerContent`를 서버에서 렌더링 → HTML로 변환함.
2. 이 HTML을 `ClientLayout`의 `{children}` 자리에 **끼워 넣음**.
3. 그 다음 클라이언트에서는 `ClientLayout`만 hydration(JS 연결)함.
4. 결국 서버 데이터는 이미 들어와 있고, 버튼이나 이벤트 등은 클라이언트 컴포넌트에서 처리가 가능해짐.
   → 이렇게 둘이 섞여(interleaved) 있는 패턴이 되는 것임.

---

### 3. Context란 무엇인가?

- Next.js에서 Context는 **React의 Context API**를 사용하여 컴포넌트 사이에 데이터를 공유하는 메커니즘임.
- 부모 컴포넌트에서 자식 컴포넌트로 직접 props를 전달하지 않고도, 특정 데이터를 필요한 컴포넌트에서 쉽게 접근하고 사용할 수 있게 해 줌.

#### 3-1. Context의 주요 특징

| 특징 | 설명 |
| --- | --- |
| 전역 상태 관리 | 애플리케이션 전체에서 공유해야 하는 데이터를 중앙 집중적으로 관리함. (예: 사용자 정보, 테마 설정 등) |
| props drilling 문제 해결 | 컴포넌트 트리가 깊어질수록 props를 계속 전달해야 하는 번거로움을 줄여 주고, 코드의 가독성과 유지 보수성을 높임 |
| React 컴포넌트에서 사용 | Context는 React에서 제공하는 기능이므로 Next.js에서도 React 컴포넌트를 사용하여 구현함 |

#### 3-2. Next.js에서 Context 사용 시 고려사항

| 구분 | 내용 |
| --- | --- |
| 클라이언트 컴포넌트 | Next.js 13부터 client component 안에서 Context를 자유롭게 사용할 수 있음 |
| 서버 컴포넌트 | server component에서는 직접 Context를 생성하거나 사용할 수 없고, client component로 데이터를 전달하여 **간접적으로** 사용함 |
| 성능 | Context를 과도하게 사용하면 렌더링 성능에 영향을 줄 수 있으므로 필요한 경우에만 신중하게 사용해야 함 |

#### 3-3. 설명을 위한 예시 (React)

- `MyContext`는 Context 객체를 나타내고, `MyContext.Provider`는 `MyComponent`에 데이터를 제공함.
- `useContext(MyContext)`를 통해 `MyComponent`는 `"Hello from Context"` 값을 가져와서 렌더링함.

```tsx
// Context 생성
const MyContext = React.createContext();

function MyComponent() {
  const value = useContext(MyContext);
  return <div>{value}</div>;
}

function App() {
  return (
          <MyContext.Provider value="Hello from Context">
            <MyComponent />
          </MyContext.Provider>
  );
}
```

- 추가 정보: React Context API 공식 문서, Next.js 공식 문서를 참고함. Next.js에서도 제공하지만 React에서 제공하는 기능이므로 React 문서에 더 자세한 설명이 있음.

---

### 4. 3-5 Context provider (컨텍스트 제공자)

#### 4-1. 문서 내용

- React Context는 일반적으로 테마처럼 **전역 상태를 공유**하는 데 사용됨.
- 그러나 **server component에서는 React Context가 지원되지 않음.**
- 따라서 Context를 사용하려면 `children`을 허용하는 **client component**로 만들어야 함.

```tsx
// app/theme-provider.tsx (문서 예시)
'use client'

import { createContext } from 'react'

export const ThemeContext = createContext({})

export default function ThemeProvider({
                                        children,
                                      }: {
  children: React.ReactNode
}) {
  return <ThemeContext.Provider value="dark">{children}</ThemeContext.Provider>
}
```

- 문서 예시는 오류는 없으나 육안으로 변화를 느낄 수 없기 때문에, 별도의 예제로 확인함.

**알아두면 좋은 정보**

- Provider component는 트리에서 **가능한 한 깊숙이** 렌더링해야 함.
- `ThemeProvider`가 전체 `<html>` 문서 대신 `{children}`만 래핑하는 방식에 주목함.
- 이렇게 하면 Next.js가 server component의 정적 부분을 더 쉽게 최적화할 수 있음.

#### 4-2. 실습: 테마(light/dark) 토글

**변경 사항 요약**

- `ThemeProvider`가 theme state와 toggle 함수를 제공하고, `document`에 `data-theme`을 설정함. (`ThemeProvider.tsx`)
- `ThemeStatus`에 toggle 버튼을 구현함. (새로 추가, `ThemeStatus.tsx`)
- `RootLayout`이 `ThemeProvider`로 body 안쪽을 감싸고, `header`에 `ThemeStatus`(client component)를 추가함. (`layout.tsx`)
- `globals.css`에 `data-theme` 값에 따른 light/dark 스타일을 작성함.

**[실습1] ThemeProvider (Context 생성 + Provider)**

```tsx
// src/components/ThemeProvider.tsx
'use client';

import { createContext, useEffect, useState } from 'react';

export const ThemeContext = createContext<{
  theme: 'light' | 'dark';
  toggleTheme: () => void;
}>({
  theme: 'light',
  toggleTheme: () => {},
});

export default function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<'light' | 'dark'>('light');

  useEffect(() => {
    if (typeof window !== 'undefined') {
      document.documentElement.dataset.theme = theme;
    }
  }, [theme]);

  const toggleTheme = () => {
    setTheme((t) => (t === 'dark' ? 'light' : 'dark'));
  };
  return <ThemeContext.Provider value={{ theme, toggleTheme }}>{children}</ThemeContext.Provider>;
}
```

**[실습2] ThemeStatus (Context 사용 + toggle 버튼)**

- `useContext(ThemeContext)`로 `theme`과 `toggleTheme`을 가져와 버튼으로 표시함.

```tsx
// src/components/ThemeStatus.tsx
'use client';

import { useContext } from 'react';
import { ThemeContext } from './ThemeProvider';

export default function ThemeStatus() {
  const { theme, toggleTheme } = useContext(ThemeContext);
  return (
          <div style={{ display: 'inline-block', marginLeft: 12 }}>
            <button onClick={toggleTheme} aria-label="toggle theme">
              Theme: {theme === 'dark' ? '🌑 Dark' : '☀️ Light'}
            </button>
          </div>
  );
}
```

**[실습3] RootLayout 수정**

- `ThemeProvider`로 `<header>`, `<main>`, `<footer>`를 감싸고, `<header>` 안에 `<ThemeStatus />`를 추가함.
- `layout.tsx` 자체는 server component를 유지하고, client component(`ThemeProvider`, `ThemeStatus`)만 가져다 씀. (3-2 JS bundle 줄이기 원칙)

```tsx
// src/app/layout.tsx
import Link from 'next/link';
import './globals.css';
import ThemeStatus from '@/components/ThemeStatus';
import ThemeProvider from '@/components/ThemeProvider';

export default function RootLayout({
                                     children,
                                   }: Readonly<{
  children: React.ReactNode;
}>) {
  return (
          <html lang="ko">
          <body>
          <ThemeProvider>
            <header>
              <p>=== Root Layout Header ===</p>
              <nav>
                <Link href="/">Home</Link> | <Link href="/counter">Counter</Link>
                {/* ... Slug Page Menu 링크 ... */}
              </nav>
              <ThemeStatus />
            </header>
            <main>{children}</main>
            <footer>=== Root Layout Footer ===</footer>
          </ThemeProvider>
          </body>
          </html>
  );
}
```

**[실습4] globals.css**

- 기존 tailwind import와 기본 변수를 지우고, `html`의 `data-theme` 값에 따라 배경/글자색이 바뀌도록 작성함.
- `transition`으로 색 변화가 0.3초 동안 부드럽게 일어남.

```css
/* src/app/globals.css */
html[data-theme='light'] {
  background-color: white;
  color: black;
  transition: background-color 0.3s, color 0.3s;
}

html[data-theme='dark'] {
  background-color: #121212;
  color: white;
  transition: background-color 0.3s, color 0.3s;
}
```

#### 4-3. 코드 설명

**① Context 생성 (ThemeProvider.tsx, client component)**

- context를 사용하면 props를 사용하지 않고도 전역적으로 사용할 theme, 언어 설정, 로그인 정보 등을 하위 컴포넌트에 전달할 수 있음.
- `createContext()`는 React 컴포넌트 트리 전체에 값을 공유할 수 있도록 하는 역할을 함.
- `createContext<{...}>(...)`로 Context 객체를 생성하여 theme state를 공유함.
- `<{...}>` 부분은 **타입** 부분임.
  - `theme`: `'light'` 또는 `'dark'` 중 하나임.
  - `toggleTheme`: 아무 인자도 받지 않고, 반환값도 없는 함수라는 의미임.
- 초기값(default value)은 **provider가 없을 때 사용할 fallback value**임.
  - React에서는 `createContext()`를 호출할 때 기본값이 반드시 있어야 함.
  - 보통은 실제 동작하지 않는 빈 함수(`() => {}`)를 기본으로 넣어 둠.
  - 실제 동작은 `ThemeProvider` 컴포넌트에서 설정함. (`theme: 'light'`, `toggleTheme: () => {}`)

**② ThemeProvider 컴포넌트**

- `useState<'light' | 'dark'>('light')`로 현재 theme state를 만들고, 초기값은 `'light'`임.
- `useEffect`는 `theme`이 바뀔 때마다 `document.documentElement.dataset.theme = theme`을 실행해 `<html data-theme="...">` 속성을 바꿈. 이 속성을 `globals.css`의 선택자(`html[data-theme='dark']`)가 읽어서 색이 바뀜.
  - `typeof window !== 'undefined'`는 브라우저 환경인지 확인하는 안전장치임. (`document`는 브라우저에만 있음)
- `toggleTheme`은 `setTheme`에 함수형 업데이트를 사용해 `dark`이면 `light`로, 아니면 `dark`로 바꿈.
- `ThemeContext.Provider value={{ theme, toggleTheme }}`으로 하위 컴포넌트 전체에 theme 값과 toggle 함수를 제공함.

**③ ThemeStatus 컴포넌트**

- `useContext(ThemeContext)`로 Provider가 제공한 `theme`, `toggleTheme`을 **props 없이** 바로 꺼내 씀.
- 버튼을 클릭하면 `toggleTheme`이 실행되어 state가 바뀌고, 버튼 문구와 페이지 색이 함께 바뀜.
- `ThemeStatus`는 `useContext`와 `onClick`을 사용하므로 `'use client'`가 필요함.

**④ 동작 흐름**

1. 버튼 클릭 → `toggleTheme()` 실행 → `theme` state 변경
2. `theme`이 바뀌어 `ThemeProvider`가 리렌더링되고, `useEffect`가 실행됨
3. `<html>`의 `data-theme` 속성 변경 → `globals.css`의 light/dark 스타일이 적용됨
4. Context를 사용하는 `ThemeStatus`도 새 `theme` 값으로 리렌더링되어 버튼 문구가 바뀜

---

## [2026-10-28] 9주차: Server and Client Components (이어서)

### 0. 오늘 한 일

- 3-1 client component 실습(Counter 컴포넌트, counter 페이지, layout 메뉴)을 완료함.
- 3-2 JS bundle 크기 줄이기, 3-3 server에서 client component로 데이터 전달을 학습함.
- 사용자 정의 component/library는 `src/app` 밖(`src/components`, `src/ui`, `src/lib`)에서 관리함.

---

### 1. 3-1 client component 사용 (실습)

- 파일 맨 위에 `'use client'`를 선언하면 해당 파일이 server와 client 모듈 트리의 **경계**가 됨.
- Counter 컴포넌트를 작성하는 이유는 **사용할 목적**이 있기 때문임. 대표적인 목적은 두 가지임.
  - 다른 component의 완성을 위해 사용함.
  - 라우팅 페이지의 렌더링을 위해 사용함.

**[실습1] Counter 컴포넌트**

- `src/components` 디렉토리를 만들고 `Counter` 컴포넌트를 작성함.
- `useState`를 사용하므로 `'use client'`가 필요함.

```tsx
// src/components/Counter.tsx
'use client';

import { useState } from 'react';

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

**[실습2] counter 라우팅 페이지**

- 라우팅 페이지를 만들고 `Counter` 컴포넌트를 호출함.
- 이 page는 `'use client'`가 없으므로 **server component**이고, 그 안에서 client component인 `Counter`를 불러 쓰는 구조임.

```tsx
// src/app/counter/page.tsx
import Counter from '@/components/Counter';

export default function CounterPage() {
  return (
          <div>
            <h1>Counter Page</h1>
            <Counter />
          </div>
  );
}
```

**[실습3] layout에 링크 메뉴 추가**

- slug page(like-button)와 counter page를 **모든 라우팅 페이지에서** 확인하기 위해 메뉴를 작성함.
- 모든 페이지에서 공통으로 보여야 하므로 `src/app/layout.tsx`(root layout)의 `<header>` > `<nav>` 안에 `Link`로 작성함.

```tsx
// src/app/layout.tsx
import Link from 'next/link';

export default function RootLayout({
                                     children,
                                   }: Readonly<{
  children: React.ReactNode;
}>) {
  return (
          <html lang="ko">
          <body>
          <header>
            <p>=== Root Layout Header ===</p>
            <nav>
              <Link href="/">Home</Link> | <Link href="/counter">Counter</Link>
              <br />
              <br />
              Slug Page Menu :&nbsp;
              <Link href="/nextjs">nextjs</Link>&nbsp;|&nbsp;
              <Link href="/routing">routing</Link>&nbsp;|&nbsp;
              <Link href="/ssr-ssg">ssr-ssg</Link>&nbsp;|&nbsp;
              <Link href="/dynamic-routes">dynamic-routes</Link>
              <br />
            </nav>
            <br />
            <br />
          </header>
          <main>{children}</main>
          <footer>=== Root Layout Footer ===</footer>
          </body>
          </html>
  );
}
```

---

### 2. 3-2 JS bundle 크기 줄이기

- client JavaScript 번들 크기를 줄이려면 UI의 큰 부분을 client component로 표시하는 대신, **특정 대화형 component에만** `'use client'`를 추가함.
- 예를 들어 `<Layout>`은 로고, 탐색 링크 같은 **정적 요소**가 대부분이지만 **대화형 검색창**이 포함되어 있음.
- `<Search />`는 대화형이므로 client component가 되어야 하지만, **나머지 layout은 server component로 유지**해야 함.

| component | 종류 | 이유 |
| --- | --- | --- |
| `<Search />` | client component | 사용자와의 상호작용이 바로 이루어질 가능성이 있음 |
| `<Logo />` | server component | 상대적으로 중요하지 않고, 이미지 등 용량이 클 수 있음 |
| `Layout` | server component (기본값) | 정적 요소가 대부분이므로 server로 유지함 |

```tsx
// app/layout.tsx (Layout은 기본적으로 Server Component)
import Search from './search'; // Client Component
import Logo from './logo'; // Server Component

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
// app/ui/search.tsx
'use client';

export default function Search() {
  // ...
}
```

---

### 3. 3-3 server에서 client component로 데이터 전달

- **props**를 사용해 server component에서 client component로 데이터를 전달할 수 있음.
- 앞에서 작성한 `PostPage`(`src/app/[id]/page.tsx`, server component)가 client component인 `LikeButton`으로 `likes` props를 전달함.
- 슬라이드는 `getPost(params.id)`를 사용하지만, 우리 코드는 `posts.find()`로 `id`를 직접 비교하고 없으면 `notFound()`를 호출함.

```tsx
// src/app/[id]/page.tsx (server component)
import LikeButton from '@/ui/LikeButton';
import { posts } from '@/lib/data';
import { notFound } from 'next/navigation';

export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const post = posts.find((p) => p.id === id);

  if (!post) {
    notFound();
  }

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
// src/ui/LikeButton.tsx (client component)
'use client';

import { useState } from 'react';

export default function LikeButton({ likes }: { likes: number }) {
  // Optimistic Updates(낙관적 업데이트)
  // 서버에 저장하지 않고 단순히 UI 상에서 좋아요 수를 증가시키는 역할을 함.
  const [count, setCount] = useState<number>(likes ?? 0);
  const [isLiking, setIsLiking] = useState(false);

  const handleLike = async () => {
    setIsLiking(true);
    setCount((c) => c + 1);
    // 예제에서는 짧은 지연 후 버튼 상태만 해제함.
    setTimeout(() => setIsLiking(false), 300);
  };

  return (
          <button onClick={handleLike} disabled={isLiking} aria-pressed={false}>
            따봉 {count}
          </button>
  );
}
```

- 전달된 props는 RSC Payload에 포함되어 client로 넘어가고, client component가 이를 초기값(`useState(likes ?? 0)`)으로 사용함.

---

## [2026-10-14] 7주차: Server and Client Components

### 0. Introduction

- 기본적으로 `layout`과 `page`는 **server component**임.
- server에서 데이터를 가져와 UI 일부를 렌더링하고, 선택적으로 결과를 cache한 뒤 client로 스트리밍할 수 있음.
- 상호작용이나 브라우저 API가 필요하면 **client component**를 사용해 기능을 계층화함.
- 이번 장에서는 server/client component가 작동하는 방식, 사용하는 시기, 적용 예제를 다룸.

---

### 1. server 및 client component를 언제 사용해야 하나요?

#### 1-1. 사용 기준

| client component를 사용하는 경우 | server component를 사용하는 경우 |
| --- | --- |
| state, event handler (`onClick`, `onChange`) | 서버의 DB 또는 API에서 data를 가져올 때 |
| Lifecycle logic (`useEffect`) | API key, token 등 보안 데이터를 client에 노출하지 않고 사용할 때 |
| 브라우저 전용 API (`localStorage`, `window`, `Navigator.geolocation` 등) | 브라우저로 전송되는 JavaScript 양을 줄이고 싶을 때 |
| 사용자 정의 Hook | FCP(First Contentful Paint)를 개선하고 콘텐츠를 점진적으로 스트리밍할 때 |

#### 1-2. 예시: Page(server) + LikeButton(client)

- `<Page>`는 게시물 데이터를 가져와 `<LikeButton>`에 props로 전달하는 **server component**임.
- `@/ui/LikeButton`은 상호작용(state)이 필요하므로 파일 맨 위에 `'use client'`를 선언함.

#### 1-3. 문서의 코드를 완성해 보기

**① data.tsx (더미 데이터)**
- 4장에서 사용한 더미 데이터를 사용하되, slug로 쓸 필드명을 `id`로 변경하고 `likes` 필드를 추가함.

```tsx
// src/lib/data.tsx
export const posts = [
  { id: "nextjs", title: "Next.js 소개", content: "Next.js는 React 기반의 풀스택 프레임워크입니다.", likes: 5 },
  { id: "routing", title: "App Router 알아보기", content: "Next.js 13부터는 App Router가 도입되었습니다.", likes: 3 },
  { id: "ssr-ssg", title: "SSR vs SSG", content: "서버사이드 렌더링과 정적 사이트 생성의 차이를 알아봅니다.", likes: 0 },
  { id: "dynamic-routes", title: "동적 라우팅", content: "Next.js에서 [slug]를 활용한 라우팅 방식입니다.", likes: 0 },
];
```

**② slug page**
- 문서의 `getPost`는 별도로 구현하지 않고, slug에 포함된 `id` 값을 `posts`에서 직접 비교해 가져옴.
- 해당 post가 없으면 `notFound()`를 호출함.

```tsx
// src/app/[id]/page.tsx
import LikeButton from '@/ui/LikeButton'
import { posts } from '@/lib/data'
import { notFound } from 'next/navigation'

export default async function PostPage({
                                         params
                                       }: {
  params: Promise<{ id: string }>
}) {
  const { id } = await params;
  const post = posts.find((p) => p.id === id);

  if (!post) {
    notFound();
  }

  return (
          <div>
            <main>
              <h1>{post.title}</h1>
              {/* ... */}
              <LikeButton likes={post.likes} />
            </main>
          </div>
  )
}
```

**③ (참고) getPost를 문서처럼 쓰려면**
- 좋은 방법은 아니지만, `data.tsx`에 더미 데이터와 함께 `getPosts()`(data 반환) → `getPost(id)`(id 비교 후 post 반환) 함수를 정의해야 함.

**④ LikeButton 컴포넌트**

```tsx
// src/ui/LikeButton.tsx
'use client'

import { useState } from 'react'

export default function LikeButton({ likes }: { likes: number }) {
  const [count, setCount] = useState<number>(likes ?? 0)
  const [isLiking, setIsLiking] = useState(false)

  const handleClick = async () => {
    // 낙관적 업데이트
    setIsLiking(true)
    setCount((c) => c + 1)

    // 실제 저장 로직(API 호출 등)이 있다면 이곳에서 호출
    setTimeout(() => setIsLiking(false), 300)
  }

  return (
          <button onClick={handleClick} disabled={isLiking} aria-pressed={false}>
            👍 {count}
          </button>
  )
}
```

- `count`: like 버튼을 클릭한 횟수 (초기값: data의 `likes` 필드)
- `isLiking`: "서버에 요청이 진행 중인지"를 나타내는 state (초기값: `false`)
- `handleClick`: `isLiking`을 `true`로, `count`를 +1 함. `setTimeout`은 **네트워크 지연 시뮬레이션**이며, 테스트할 때는 300ms보다 3000ms 정도로 늘려야 확인하기 쉬움 (3초 동안 클릭해도 반응 없음).

**⑤ Optimistic Update vs Pessimistic Update**

| 구분 | 낙관적 업데이트 (Optimistic) | 비관적 업데이트 (Pessimistic) |
| --- | --- | --- |
| UI 업데이트 시점 | 요청 직후 즉시 | 서버 응답을 받은 후 |
| 응답 실패 시 | 원래 상태로 롤백 | UI 변경 없음 |
| 속도 및 반응성 | 빠름 | 상대적으로 느림 |
| 장점 | 즉각적인 피드백, 네트워크가 느려도 체감 속도가 빠름 | 서버 응답 기반이라 데이터 일관성 보장, 잘못된 정보 표시 염려 없음 |
| 단점 | 오류 발생 시 잠시 잘못된 정보가 표시될 수 있고, 복구 로직이 필요함 | 응답이 늦어지면 사용자 경험 저하 |
| 적용 예시 | 좋아요 버튼, 댓글 작성 | 데이터 조회 후 렌더링 |

- LikeButton은 **낙관적 업데이트** 방식임 (서버 응답을 기다리지 않고 UI를 먼저 변경).

**⑥ `isLiking` state의 역할**
- **중복 클릭 방지**: `true`인 동안 버튼을 `disabled`로 만들어 중복 요청(중복 낙관적 업데이트)을 막음.
- **UI 피드백**: 로딩 상태 표시(스피너나 문구)에 사용 가능.
- **상태 안정화**: 요청이 끝날 때까지 추가 상태 변경을 잠시 멈추게 해 일관된 동작을 보장함.

**⑦ `likes ?? 0` (Null 병합 연산자) vs `||` (or 연산자)**
- `??`: 왼쪽이 `null` 또는 `undefined`일 때만 오른쪽 값을 반환함. 값이 있으면 그대로 반환함.
- `||`: **falsy 값** 전부를 오른쪽 값으로 대체함.

| Falsy 값 | 설명 |
| --- | --- |
| `false` | 불리언 false 값 그 자체 |
| `0` | 숫자 0은 false로 취급 |
| `''` | 빈 문자열 |
| `null` | 값이 없음을 의도적으로 명시 (개발자가 할당) |
| `undefined` | 값이 할당되지 않았을 때 (시스템에 의해 자동 부여) |
| `NaN` | Not-a-Number, 숫자가 아님 |

- **테스트 결과**
  - `data.tsx`의 `likes` 값 중 하나를 `false`로 바꾸고 `??`로 테스트 → `{count}` 부분에 아무것도 표시되지 않음 (정상).
  - `??`를 `||`로 바꿔서 테스트 → `false`, 빈 문자열(`''`) 모두 `0`이 반환됨. `||`는 falsy 값이 적용되기 때문임.

---

### 2. Next.js에서 server와 client component는 어떻게 작동합니까?

#### 2-1. server component의 작동

- Next.js는 server에서 React의 API를 사용해 렌더링을 조정함.
- 렌더링 작업은 개별 라우팅 세그먼트 별 묶음(Chunk)으로 나뉨. (`layout` 및 `page`)
- server component는 **RSC Payload**(React Server Component Payload)라는 특수한 데이터 형식으로 렌더링됨.
- client component와 RSC Payload는 HTML을 **미리 렌더링(prerender)** 하는 데 사용됨.

**RSC Payload란?**
- 렌더링된 React Server Components 트리를 직렬화하여 표현한 컴팩트한 형태이며, client에서 React가 브라우저의 DOM을 업데이트하는 데 사용됨.
- 포함 내용: server component의 렌더링 결과 / client component가 렌더링될 위치 및 JavaScript 파일 참조를 위한 자리 표시자(Placeholder) / server → client component로 전달되는 모든 props

**RSC Payload는 JSON인가, 바이너리인가?**
- 과거에는 JSON 문자열로 전달했음. (예: `{ type: "component", props: { title: "Hello" } }`)
- 현재 최신 React, 특히 Next.js App Router는 **compact binary format**(React 전용 이진 포맷)을 스트림으로 전달함.

| 비교 항목 | JSON | Binary (RSC) |
| --- | --- | --- |
| 크기 | 크다 | 작다 (compact) |
| 파싱 속도 | 느리다 (문자열 파싱) | 빠르다 (스트림 + 이진 파싱) |
| 구조 표현력 | 제한적 (문자만) | 더 복잡한 참조 및 내부 구조 표현 가능 |
| RSC 최적화 | - | 최적화됨 |

- 동작 흐름: React가 server에서 만든 UI 트리를 바이너리 스트림으로 client에 전달 → client 측 React가 해석해 UI를 재구성함. Next.js가 이 작업을 자동으로 처리하므로 개발자는 신경 쓰지 않아도 됨.

#### 2-2. client component의 작동 (첫 번째 load)

1. **HTML**: 사용자에게 경로(라우팅 페이지)의 비대화형(정적) 미리보기를 즉시 보여주는 데 사용됨.
2. **RSC 페이로드**: client와 server component 트리를 조정하는 데 사용됨.
3. **JavaScript**: client component를 hydration하고, 애플리케이션을 대화형으로 만드는 데 사용됨.

**Hydration이란?**
- 이벤트 핸들러를 DOM에 연결하여 정적 HTML을 인터랙티브하게 만드는 React의 프로세스임.

#### 2-3. 후속 네비게이션

- RSC 페이로드는 즉시 탐색할 수 있도록 **prefetch 및 cache**됨.
- client component는 server에서 렌더링된 HTML 없이 **전적으로 client에서 렌더링**됨.

---

### 3. Example

#### 3-1. client component 사용

- 파일의 맨 위(import문 위)에 `"use client"` 지시문을 추가해 client component를 생성함.
- `"use client"`는 server와 client 모듈 트리 사이의 **경계**를 선언하는 데 사용됨.
- 파일에 `"use client"`가 표시되면 해당 파일의 모든 import와 자식 component는 client 번들의 일부로 간주됨.
- 따라서 client를 대상으로 하는 모든 component에 이 지시문을 추가할 필요가 없음.

> 3-1 실습(Counter 컴포넌트, counter 페이지, layout 메뉴)은 [2026-10-28] 8주차에서 진행함.

---

## [2026-10-07] 6주차: Linking and Navigating (이어서) & Server and Client Components

### 1. 일반 함수와 객체 구조 분해 할당 매개변수 처리

- 일반 함수는 `props` 전체를 받고, 구조 분해 할당은 필요한 값(`params`)만 바로 꺼내 씀.
- `function Page({ params })`는 `const params = props.params`를 축약한 것 → **Next.js가 넘겨준 객체 중에서 `params`를 받아 사용**한다는 의미.

```tsx
export default async function Page({
                                     params,
                                   }: {
  params: Promise<{ slug: string }>
}) {
  const { slug } = await params
  // ...
}
```

| 부분 | 의미 |
| --- | --- |
| `{ params, }` | 실제로 받을 값을 구조 분해 할당하는 부분 |
| `{ params: Promise<{ slug: string }> }` | TypeScript에서 `params`의 타입을 설명하는 부분 |
| `slug: string` | 객체 중 `slug`의 값이 문자열이라는 의미 |
| `Promise<...>` | 나중에 이런 형태로 prop을 전달하겠다는 의미 |
| `await params` | `params`가 Promise이기 때문에 이렇게 받을 수 있음 |

---

### 2. generateStaticParams 실습 (blog3)

- `blog2` 디렉토리를 복사해서 사용하면 빠르게 실습 가능, 테스트 편의를 위해 메뉴에 `Blog3` 추가.

```text
src/app/(marketing)/
└─ blog3/
   ├─ page.tsx     // 블로그 목록
   ├─ posts.tsx    // 더미 데이터
   └─ [slug]/
      └─ page.tsx  // 개별 포스트
```

```tsx
// src/app/(marketing)/blog3/[slug]/page.tsx
import { notFound } from 'next/navigation';
import { posts } from '../posts';

// 빌드 시점에 미리 생성할 slug 목록 반환 → 각 slug마다 정적 페이지 생성
export async function generateStaticParams() {
  return posts.map((post) => ({
    slug: post.slug,
  }));
}

// params는 Promise이므로 await로 값을 꺼낸 뒤 사용
export default async function PostPage({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;

  // posts에서 slug에 해당하는 포스트 찾기
  const post = posts.find((p) => p.slug === slug);

  // 일치하는 포스트가 없으면 404 페이지 렌더링
  if (!post) {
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

- 목록 페이지는 `<Link href={`/blog3/${post.slug}`}>`로 각 포스트에 연결 (`posts.map()` 사용).
- 리스트의 링크를 통해 슬러그에 접근하면 오류가 나지 않지만, **직접 링크로 접근하면 오류가 발생**함 (슬라이드 설명).

#### 빌드 시 동작 흐름

1. 빌드 시점에 Next.js가 `src/app/(marketing)/blog3/[slug]/page.tsx` 같은 **동적 라우트**를 찾으면 `generateStaticParams()`를 실행.
2. 반환값은 `[{ slug: "hello" }, { slug: "world" }, { slug: "nextjs" }]` 형태.
3. 각 `params`에 대해 `page.tsx`를 실행하여 **정적 HTML** 생성 (예: `/blog/hello/index.html`).

- `generateStaticParams()` 자체는 **slug 배열만 반환**함.
- Next.js 빌드 프로세스가 배열을 순회 → 각 slug에 대해 `page.tsx` 실행 → 정적 HTML 생성.
- `map` 함수는 HTML을 작성해야 할 리스트를 Next.js에게 전달하는 역할.

#### generateStaticParams 없음 vs 있음

| 항목 | generateStaticParams 없음 | generateStaticParams 있음 |
| --- | --- | --- |
| 페이지 생성 시점 | 요청 시 서버에서 생성 (SSR/ISR) | 빌드 타임에 생성 (SSG) |
| 초기 로딩 속도 | 서버 렌더링 필요 → 상대적으로 느림 | 정적 HTML 제공 → 매우 빠름 |
| SEO | 가능하긴 함, 하지만 요청 시 생성 | 매우 유리 (검색엔진 즉시 HTML 크롤링 가능) |
| 유연성 | slug를 무한정 지원 가능 (DB 조회 등) | slug를 미리 알아야 함 (동적 slug는 제한적) |

#### await이 없어도 async를 붙여 두는 이유

- Next.js 13+ App Router의 `page.tsx` 같은 Server Component는 **비동기 렌더링을 전제**로 함 (데이터를 fetch하는 경우가 많음).

| 이유 | 설명 |
| --- | --- |
| 일관성 유지 | 어떤 페이지는 async, 어떤 페이지는 일반 function이면 혼란스러움 (공식 문서도 대부분 async function으로 예시 작성) |
| 확장성 | 지금은 더미 데이터지만 나중에 DB/API에서 `await fetch(...)`가 들어갈 수 있으므로 미리 붙여 두면 수정 불필요 |
| React Server Component 호환성 | Server Component는 Promise를 반환할 수 있어야 하고, Next.js는 async 패턴에 맞춰 최적화된 렌더링 파이프라인을 가짐 → 오버헤드 거의 없음 |

---

### 3. Linking and Navigating (이어서)

#### 2-3. 느린 네트워크

- 네트워크가 느리거나 불안정하면 링크 클릭 전에 **프리페칭이 완료되지 않을 수 있음** (정적/동적 경로 모두 영향).
- 이 경우 `loading.tsx`가 아직 프리페칭되지 않아 즉시 표시되지 않을 수 있음.
- 체감 성능 개선: **`useLinkStatus` Hook**으로 전환 중 인라인 시각적 피드백(스피너, 텍스트 글리머 등) 표시.

```tsx
'use client'
import { useLinkStatus } from 'next/link'

export default function LoadingIndicator() {
  const { pending } = useLinkStatus()
  return pending ? (
          <div role="status" aria-label="Loading" className="spinner" />
  ) : null
}
```

- 초기 애니메이션 지연(예: 100ms) + `opacity: 0`으로 시작하면 로딩 표시기를 **디바운스**할 수 있음 → 내비게이션이 지정된 지연 시간보다 오래 걸릴 때만 표시.
- ※ debounce: 연속적으로 발생하는 이벤트를 그룹화하여 특정 시간 간격 이후에 한 번만 처리하는 기술 (과도한 이벤트 방지, 성능 최적화).

#### 2-4. 프리페칭 비활성화

- `<Link prefetch={false} href="/blog">`로 프리페치를 끌 수 있음 → 대량의 링크 목록(예: 무한 스크롤 테이블) 렌더링 시 불필요한 리소스 사용 방지.

| 라우팅 | 프리페칭 비활성화 시 |
| --- | --- |
| 정적 라우팅 | 사용자가 링크를 클릭할 때만 가져옴 |
| 동적 라우팅 | 클라이언트가 이동하기 전에 서버에서 먼저 렌더링되어야 함 |

- 완전히 끄지 않고 리소스를 줄이려면 **마우스 호버 시에만 프리페치**하면 됨 → 방문 가능성이 높은 경로로만 제한.

```tsx
// app/ui/hover-prefetch-link.tsx
'use client'
import Link from 'next/link'
import { useState } from 'react'

function HoverPrefetchLink({ href, children }: {
  href: string
  children: React.ReactNode
}) {
  const [active, setActive] = useState(false)

  return (
          <Link
                  href={href}
                  prefetch={active ? null : false}
                  onMouseEnter={() => setActive(true)}
          >
            {children}
          </Link>
  )
}
```

- 실습 (`layout.tsx`): `Home`, `Blog`, `Blog2`, `Blog3`는 `<Link>` (링크가 호버되거나 뷰포트에 들어오면 프리페치), `Contact`는 일반 `<a>` 태그라서 프리페치 없음.

#### 2-5. Hydration이 완료되지 않음

- `<Link>`는 클라이언트 컴포넌트이므로 라우팅 페이지를 프리페치하기 전에 **하이드레이션이 먼저 되어야** 함.
- 초기 방문 시 대용량 JavaScript 번들 때문에 하이드레이션이 지연되어 프리페칭이 바로 시작되지 않을 수 있음.
- React는 선택적 Hydration으로 완화하며, 추가 개선 방법:
  - `@next/bundle-analyzer` 플러그인으로 대규모 종속성을 제거하고 번들 크기를 식별/축소.
  - 가능하면 클라이언트에서 서버로 로직을 이동 (서버 및 클라이언트 컴포넌트 문서 참조).

```bash
pnpm add @next/bundle-analyzer
```

```js
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {}

const withBundleAnalyzer = require('@next/bundle-analyzer')({
  enabled: process.env.ANALYZE === 'true',
})

module.exports = withBundleAnalyzer(nextConfig)
```

```bash
ANALYZE=true npm run build   # 또는 yarn / pnpm
```

- 실행하면 브라우저에 **리포트 탭 3개**가 새로 열려 번들 크기를 확인할 수 있음.

#### Hydration이란?

- 서버에서 생성된 HTML에 JavaScript 로직을 추가하여 **동적으로 상호작용이 가능하도록 만드는 과정**.
- SSR은 서버에서 미리 HTML을 만들어 전달 → 초기 로딩은 빠르지만 HTML이 정적인 상태라 상호작용에는 추가 작업이 필요함.
- Hydration은 SSR로 생성된 정적 HTML에 클라이언트 측 JavaScript(이벤트 리스너, 상태 관리 등)를 연결하여 로드 후에도 사용자와 상호작용이 가능하게 만듦.

#### 3. Examples - 네이티브 히스토리 API

- Next.js에서는 `window.history.pushState`, `window.history.replaceState`로 **페이지를 다시 로드하지 않고** 브라우저 기록 스택을 업데이트할 수 있음.
- 두 호출은 Next.js 라우터와 통합되어 `usePathname`, `useSearchParams`와 동기화 가능.

| 메서드 | 동작 | 이전 상태로 | 예시 |
| --- | --- | --- | --- |
| `pushState` | 기록 스택에 새 항목 **추가** | 돌아갈 수 있음 | 제품 목록 정렬 |
| `replaceState` | 기록 스택의 현재 항목을 **교체** | 돌아갈 수 없음 | 애플리케이션 로케일(Locale) 전환 |

- ※ Locale: 사용자의 언어, 지역, 날짜/시간 형식, 숫자 표기법 등 UI에서 사용되는 다양한 설정을 정의하는 문자열.

#### 복습: How navigation works

- 알아야 할 4가지 개념: **Server Rendering / Prefetching / Streaming / Client-side transitions**
- Server Rendering: 레이아웃(layout)과 페이지(page)는 기본적으로 React 서버 컴포넌트이며, 초기/후속 내비게이션 모두 서버 컴포넌트 페이로드(Server Component Payload)가 클라이언트로 전송되기 전에 서버에서 생성됨.
- Client-side transitions: 일반적인 서버 렌더링 페이지 이동은 전체 페이지를 로드해서 state 삭제, 스크롤 위치 초기화, 상호작용 차단이 발생함 → `<Link>`를 통한 클라이언트 측 전환으로 방지.
  - 공유 레이아웃과 UI 유지
  - 현재 페이지를 미리 가져온(prefetch) 로딩 상태 또는 새 페이지로 교체
  - 프리페칭 및 스트리밍과 함께 사용하면 동적 경로에서도 빠른 전환 가능

---

### 4. Server and Client Components (05장)

#### 4-1. Introduction

- 기본적으로 `layout`과 `page`는 **server component**.
- 서버에서 데이터를 가져와 UI 일부를 렌더링하고, 선택적으로 결과를 cache한 후 client로 스트리밍 가능.
- 상호작용이나 브라우저 API가 필요한 경우 **client component**로 기능을 계층화.

#### 4-2. server 및 client component를 언제 사용해야 하나요?

| 구분 | 이럴 때 사용 |
| --- | --- |
| **client component** | state 및 event handler (`onClick`, `onChange`) / Lifecycle logic (`useEffect`) / 브라우저 전용 API (`localStorage`, `window`, `Navigator.geolocation` 등) / 사용자 정의 Hook |
| **server component** | 서버의 DB 또는 API에서 data를 가져올 때 / API key, token 등 보안 데이터를 client에 노출하지 않고 사용할 때 / 브라우저로 전송되는 JavaScript 양을 줄이고 싶을 때 / 첫 번째 콘텐츠 페인트(FCP)를 개선하고 콘텐츠를 client에 점진적으로 스트리밍할 때 |

---

## [2026-09-30] 5주차: Route 방식 비교 & Linking and Navigating

### 1. Route 방식 비교 (React vs Next.js)

- React는 기본적으로 라우팅 기능이 없어 **라우터 라이브러리를 직접 설치**해서 설정해야 함.
- Next.js는 **라우팅 시스템을 자체적으로 내장**하고 있음.

| 항목 | React (기본) | Next.js |
| --- | --- | --- |
| 라우팅 방식 | **수동** (사용자가 직접 설정) | **자동** (폴더/파일 기반) |
| 라우터 도구 | react-router-dom 같은 외부 라이브러리 필요 | 자체 내장된 파일 기반 라우팅 시스템 |
| 라우트 정의 방식 | 코드에서 직접 `<Route>`로 정의 | 파일/폴더 이름으로 라우트가 자동 매핑됨 |
| 예시 | `<Route path="/about" element={<About />} />` | `pages/about.js` 또는 `app/about/page.tsx` → `/about` 경로 자동 생성 |

#### App Router의 강력한 기능들

| 기능 | 설명 |
| --- | --- |
| 중첩 레이아웃 | 여러 레벨의 `layout.js` 파일을 통해 레이아웃을 계층적으로 구성 가능 |
| 서버 컴포넌트 (RSC) | 서버에서만 렌더링되는 컴포넌트로 성능 최적화 가능 (React Server Component) |
| 로딩 UI | 페이지 전환 중 보여줄 `loading.js` 파일 제공 |
| 에러 UI | 특정 경로에서만 발생하는 에러를 처리할 `error.js` 제공 |
| 병렬 라우팅 | 하나의 경로 안에서 탭 같은 독립적인 뷰를 병렬로 렌더링 가능 |

#### 프로젝트별 추천 방식

| 상황 | 추천 방식 |
| --- | --- |
| 새 프로젝트 시작 | **App Router** (app 디렉토리 기반) |
| 기존 프로젝트 유지보수 | `pages/` 계속 사용 가능하지만, 점차 마이그레이션 필요 |
| React처럼 수동 라우팅이 필요한 경우 | React + react-router-dom 사용 가능 (Next.js는 자동 라우팅이 기본) |

---

### 2. Linking and Navigating (05장)

#### Introduction

- Next.js에서 경로(route)는 기본적으로 **서버에서 렌더링**되므로, 클라이언트는 새 경로를 표시하기 전에 서버의 응답을 기다려야 하는 경우가 많음.
- Next.js는 **prefetching, streaming, client-side transitions(클라이언트 사이드 전환)** 기능을 기본 제공하여 네비게이션 속도가 빠르고 반응성이 뛰어남.
- 이번 장에서는 네비게이션이 작동하는 방식, 동적 라우트와 느린 네트워크에 맞게 네비게이션을 최적화하는 방법을 다룸.

---

### 3. How navigation works (네비게이션 작동 방식)

- 다음 4가지 개념에 익숙해지는 것이 좋음: **Server Rendering / Prefetching / Streaming / Client-side transitions**

#### 3-1. Server Rendering (서버 렌더링)

- Next.js에서 **레이아웃(layout)과 페이지(page)는 기본적으로 React 서버 컴포넌트**임.
- 초기 네비게이션 및 후속 네비게이션 시, **서버 컴포넌트 페이로드(Server Component Payload)** 는 클라이언트로 전송되기 전에 서버에서 생성됨.
- 서버 렌더링은 발생 시점에 따라 두 가지 유형이 있음.

| 유형 | 발생 시점 | 특징 |
| --- | --- | --- |
| 정적 렌더링 (사전 렌더링) | 빌드 시점 또는 재검증(revalidation) 중 | 결과가 **캐시**됨. 재검증을 사용하면 전체 앱을 다시 빌드하지 않고 캐시 항목을 업데이트 가능 |
| 동적 렌더링 | 클라이언트 요청 시점 | 요청에 대한 응답으로 렌더링됨 |

- 서버 렌더링의 단점은 클라이언트가 새 경로를 표시하기 전에 **서버의 응답을 기다려야 한다는 것**임.
- Next.js는 방문 가능성이 높은 경로를 **미리 가져오고(prefetching)**, **클라이언트 측 전환(client-side transitions)** 을 수행하여 이 지연 문제를 해결함.

**알아두면 좋습니다: 최초 방문을 위해서 HTML이 생성됩니다.**

- 일반적인 React 앱(CSR만 사용)은 처음 방문 시 **빈 HTML + JavaScript 파일**만 내려주고, 브라우저가 JS를 실행해야 화면이 렌더링됨.
- Next.js는 특정 URL을 처음 방문하면 서버가 **해당 페이지의 HTML을 미리 생성**해서 전달함.
  - 브라우저는 JS 실행 전에도 즉시 HTML 뼈대와 콘텐츠를 표시할 수 있음.
  - 이후 React가 **하이드레이션(hydration)** 과정을 거쳐 상호작용이 가능해짐.
- 즉, 초기 방문 시에도 HTML을 생성해 내려주기 때문에 **UX가 좋아지고 SEO에도 유리**함.

#### 3-2. Prefetching (프리페칭: 미리 가져오기)

- 사용자가 해당 경로로 이동하기 **전에 백그라운드에서 해당 경로를 로드**하는 프로세스.
- 링크를 클릭하기 전에 다음 경로 렌더링에 필요한 데이터가 준비되어 있어 경로 간 이동이 즉각적으로 느껴짐.
- Next.js는 **`<Link>` 컴포넌트**와 연결된 경로를 자동으로 사용자 뷰포트에 미리 가져옴.
- `<a>` 태그를 사용하면 **프리페칭을 하지 않음**.

```tsx
// app/layout.tsx
import Link from 'next/link'

export default function Layout({ children }: { children: React.ReactNode }) {
  return (
          <html>
          <body>
          <nav>
            {/* Prefetched when the link is hovered or enters the viewport */}
            <Link href="/blog">Blog</Link>
            {/* No prefetching */}
            <a href="/contact">Contact</a>
          </nav>
          {children}
          </body>
          </html>
  )
}
```

- 경로의 어느 정도를 프리페칭할지는 정적 경로인지 동적 경로인지에 따라 달라짐.

| 경로 유형 | 프리페칭 범위 |
| --- | --- |
| 정적 경로 | **전체 경로**가 프리페치됨 |
| 동적 경로 | 프리페치를 건너뛰거나, `loading.tsx`가 있는 경우 **부분적으로** 프리페칭됨 |

- 동적 라우팅을 건너뛰거나 부분적으로 프리페칭하여 사용자가 방문하지 않을 수도 있는 경로에 대한 **서버의 불필요한 작업을 방지**함.
- 다만 네비게이션 전에 서버 응답을 기다리면 앱이 응답하지 않는다는 인상을 줄 수 있으며, 동적 경로의 네비게이션 환경을 개선하려면 **스트리밍**을 사용할 수 있음.

#### 3-3. Streaming (스트리밍)

- 서버가 전체 경로가 렌더링될 때까지 기다리지 않고, **동적 경로의 일부가 준비되는 즉시 클라이언트에 전송**할 수 있음.
- 페이지의 일부가 아직 로드 중이더라도 사용자는 더 빨리 콘텐츠를 볼 수 있음. (공유 레이아웃과 로딩 스켈레톤을 미리 요청 가능)
- Next.js는 내부적으로 `page.tsx` 콘텐츠를 **`<Suspense>` 경계로 자동 래핑**함.
  - 미리 가져온 대체 UI는 경로가 로드되는 동안 표시되고, 준비가 되면 실제 콘텐츠로 대체됨.
  - `<Suspense>`를 사용하여 중첩된 컴포넌트에 대한 로딩 UI를 만들 수도 있음.
- **loading skeletons**: 웹/앱에서 콘텐츠가 로드되는 동안 사용자에게 보여지는 빈 화면의 일종.

**`loading.tsx`의 이점**

- 사용자에게 즉각적인 네비게이션과 시각적 피드백을 제공함.
- 공유 레이아웃은 상호작용이 가능하며, 네비게이션은 중단할 수 있음.
- 핵심 웹 지표(TTFB, FCP, TTI)가 개선됨.

**Core Web Vitals (웹 성능 지표)**

- Next.js 공식 문서에서 이야기하는 TTFB, FCP, TTI는 과거에 주로 사용하던 **레거시 지표**이며, 웹페이지가 기술적으로 로드되는 순서대로 시간을 측정함.

| 지표 | 의미 |
| --- | --- |
| TTFB (Time to First Byte) | 네트워크와 서버의 성능. 시간이 길면 서버가 느리거나 네트워크 연결에 문제가 있는 것 |
| FCP (First Contentful Paint) | 하얀 화면에서 무언가 처음 뜰 때까지의 시간 (페이지가 로딩되기 시작했다고 인지하는 순간) |
| TTI (Time to Interactive) | 페이지가 완전히 똑똑해진 시점. 버튼을 눌렀을 때 정상 작동할 수 있는 준비가 완료된 시간 |

- 최신 성능 측정에서는 TTI의 중요도가 낮아지고 **TBT(Total Blocking Time)나 INP**로 대체되는 추세.

**Shared layouts remain interactive and navigation is interruptible**

- **Shared layouts remain interactive**
  - App Router에서는 `layout.tsx`가 여러 페이지 간에 공유됨. (예: `/blog/page.tsx`와 `/blog/[slug]/page.tsx` 모두 `blog/layout.tsx`를 공유)
  - 페이지 이동 시 `layout.tsx`는 다시 리렌더링되지 않고 유지되므로, 사이드바·네비게이션 메뉴·음악 플레이어 같은 UI가 새 페이지 로딩 중에도 계속 동작함.
- **navigation is interruptible**
  - 페이지 이동 중 사용자가 다른 네비게이션 동작을 하면 **이전 로딩을 취소(cancel)** 해 줌.
  - 네트워크 요청이나 렌더링이 진행 중이라도 다시 클릭하면 이전 요청은 중단되고 새 요청만 실행됨.

#### 3-4. Client-side transitions (클라이언트 측 전환)

- 일반적으로 서버 렌더링 페이지로 이동하면 전체 페이지가 로드되어 **state가 삭제되고, 스크롤 위치가 재설정되며, 상호작용이 차단**됨.
- Next.js는 `<Link>` 컴포넌트를 사용하는 **클라이언트 측 전환**으로 이를 방지함. 페이지를 다시 로딩하는 대신 콘텐츠를 동적으로 업데이트함.
  - 공유 레이아웃과 UI를 유지함.
  - 현재 페이지를 미리 가져온(prefetching) 로딩 상태 또는 사용 가능한 경우 새 페이지로 바꿈.
- 서버에서 렌더링된 앱을 클라이언트에서 렌더링된 앱처럼 느껴지게 하며, 프리페칭 및 스트리밍과 함께 사용하면 동적 경로에서도 빠른 전환이 가능함.

#### 3절 실습: 네비게이션 작동 방식

- 디렉토리 구조 (디렉토리 이름 `blog`는 다른 것으로 해도 됨)

```text
app/
  ├── page.tsx        // Root Page
  ├── layout.tsx      // RootLayout
  └── blog/
      ├── page.tsx    // 블로그 목록
      └── loading.tsx // 로딩 스켈레톤
```

- Root Page를 간단히 작성하고, blog 디렉토리에 간단한 page와 로딩 스켈레톤을 만듦.
- RootLayout에 `Link` 컴포넌트를 이용해서 blog 네비게이션을 만듦.
- 로딩 스켈레톤의 동작을 확인하기 위해 blog page에 **time delay**를 줌.
- 참고: 공식 문서에는 RootLayout에 `<a>` 태그로 blog 네비게이션을 만드는 예제가 있음.

---

### 4. 전환을 느리게 만드는 요인

- Next.js는 최적화를 통해 네비게이션 속도가 빠르지만, 특정 조건에서는 전환 속도가 여전히 느릴 수 있음.

#### 4-1. 동적 경로 없는 `loading.tsx`

- 동적 경로로 이동할 때 클라이언트는 서버 응답을 기다려야 해서 **앱이 응답하지 않는다는 인상**을 받을 수 있음.
- **부분 프리페칭을 활성화**하고, 즉시 네비게이션을 트리거하고, 경로가 렌더링되는 동안 로딩 UI를 표시하려면 **동적 경로에 `loading.tsx`를 추가**하는 것이 좋음.

```tsx
// app/blog/[slug]/loading.tsx
export default function Loading() {
  return <LoadingSkeleton />
}
```

**알아두면 좋은 정보: devIndicators**

- 개발 모드에서 Next.js 개발자 도구(Devtools)를 사용하여 경로가 정적인지 동적인지 확인할 수 있음. (보통 좌측 하단에 N자 아이콘으로 표시)
- Next.js 15.2.0부터 `position` 옵션이 새롭게 추가되었고, `appIsrStatus`, `buildActivity`, `buildActivityPosition` 옵션은 더 이상 사용되지 않음.
- 아이콘이 보이지 않으면 `next.config.ts`에 `devIndicators`를 추가하고, 위치를 바꾸고 싶다면 인디케이터 설정에서 변경함. (아직은 라우팅 결과 정도만 확인 가능)

```ts
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  devIndicators: { position: 'bottom-left' },
};

export default nextConfig;
```

#### 4-2. 동적 세그먼트 없는 `generateStaticParams`

- 동적 세그먼트는 사전 렌더링될 수 있지만, `generateStaticParams`가 누락되어 사전 렌더링되지 않으면 해당 경로는 **요청 시점에 동적 렌더링**으로 대체됨.
- `generateStaticParams`를 추가하여 **빌드 시점에 경로가 정적으로 생성**되도록 함.

```tsx
// app/blog/[slug]/page.tsx
export async function generateStaticParams() {
  const posts = await fetch('https://.../posts').then((res) => res.json())

  return posts.map((post) => ({
    slug: post.slug,
  }))
}

export default async function Page({
                                     params,
                                   }: {
  params: Promise<{ slug: string }>
}) {
  const { slug } = await params
  // ...
}
```

#### 실습 1: `generateStaticParams`가 없는 경우 (blog2)

- 디렉토리 구조 (더미 데이터는 3장에서 사용했던 것을 사용, 테스트가 편하게 blog2 메뉴를 만듦)

```text
src/app/(marketing)/
  └── blog2/
      ├── page.tsx    // 블로그 목록
      ├── posts.tsx   // 더미 데이터
      └── [slug]/
          └── page.tsx // 개별 포스트
```

```tsx
// src/app/(marketing)/blog2/[slug]/page.tsx
import { posts } from "../posts";

export default async function PostPage({
                                         params,
                                       }: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params; // generateStaticParams가 없으므로 런타임에서 처리
  const post = posts.find((p) => p.slug === slug);

  if (!post) {
    return <h1>포스트를 찾을 수 없습니다.</h1>;
  }

  return (
          <article>
            <h1>{post.title}</h1>
            <p>{post.content}</p>
          </article>
  );
}
```

- `generateStaticParams`를 안 쓰면 **요청할 때마다 서버에서 동적으로 처리**함.
- 자주 변하지 않는 페이지는 `generateStaticParams` 사용을 권장함. (정적 사이트처럼 빠르기 때문)
- 사용자 입력, DB 조회 등이 필요한 경우는 `generateStaticParams` 없이 **런타임 처리**를 하는 것이 좋음.

#### 실습 2: `generateStaticParams`를 사용하는 경우 (blog3)

- blog2 디렉토리를 복사해서 blog3로 만들면 실습을 빠르게 진행할 수 있음.
- 아래처럼 `params`를 `await` 없이 바로 사용하면, 리스트에서 링크를 통해 슬러그에 접근할 때는 오류가 나지 않지만 **직접 링크로 접근하면 오류가 발생**함.

```tsx
// (오류 발생) params를 바로 사용
export default async function PostPage({ params }: { params: { slug: string } }) {
  const post = posts.find((p) => p.slug === params.slug);
  // ...
}
```

- 오류를 수정하기 위해서는 **`async`, `await`를 사용**해야 함.

```tsx
// src/app/(marketing)/blog3/[slug]/page.tsx
import { notFound } from "next/navigation";
import { posts } from "../posts";

// 빌드 시점에 미리 생성할 slug 목록을 반환
export async function generateStaticParams() {
  return posts.map((post) => ({
    slug: post.slug,
  }));
}

// params는 Promise일 수 있으므로 await params로 값을 해제(unwrap)한 후 접근
export default async function PostPage({
                                         params,
                                       }: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;

  const post = posts.find((p) => p.slug === slug);

  // 일치하는 포스트가 없으면 404 처리 (실무에서는 notFound() 호출이나 커스텀 404 컴포넌트 사용)
  if (!post) {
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

**`generateStaticParams` 동작 흐름**

- 빌드 시점에 Next.js가 `src/app/(marketing)/blog3/[slug]/page.tsx` 같은 동적 라우트를 찾으면 `generateStaticParams()`를 실행함.
- 반환값은 `[{ slug: "hello" }, { slug: "world" }, { slug: "nextjs" }]` 같은 **slug 객체 배열** 형태임.
- 각 params에 대해 `page.tsx`를 실행하여 **정적 HTML을 생성**함.

| params | 빌드 후 생성되는 파일 |
| --- | --- |
| `{ slug: "hello" }` | `/blog/hello/index.html` |
| `{ slug: "world" }` | `/blog/world/index.html` |
| `{ slug: "nextjs" }` | `/blog/nextjs/index.html` |

- 정리
  - `generateStaticParams()` 자체는 **slug 배열만 반환**함.
  - Next.js 빌드 프로세스가 이 배열을 순회하며 → 각 slug에 대해 `page.tsx` 실행 → 정적 HTML 생성.
  - `map` 함수는 **HTML을 작성해야 할 리스트를 Next.js에게 전달**하는 역할을 함.

---

## [2026-09-23] 4주차: 동적 라우팅 심화 & 페이지 연결

### 1. Link Component (API Reference 복습)

- `<Link>`는 HTML `<a>` 요소를 확장하여 프리페칭(prefetching)과 라우트 간 클라이언트 사이드 내비게이션 기능을 제공하는 React 컴포넌트임. Next.js에서 라우트 간 이동을 위해 주로 사용됨.
- 주요 prop

| Prop | 예시 | 타입 |
| --- | --- | --- |
| `href` (필수) | `href="/dashboard"` | String or Object |
| `replace` | `replace={false}` | Boolean |
| `scroll` | `scroll={false}` | Boolean |
| `prefetch` | `prefetch={false}` | Boolean, "auto", or null |
| `onNavigate` | `onNavigate={(e) => {}}` | Function |
| `transitionTypes` | `transitionTypes={['slide-in']}` | string[] |

- `href`는 문자열뿐 아니라 `{ pathname, query }` 형태의 객체로도 전달 가능함(예: `/about?name=test`).
- `className`이나 `target="_blank"`와 같은 `<a>` 태그 속성을 `<Link>`에 props로 추가하면, 내부의 `<a>` 요소로 그대로 전달됨.

### 2. Creating a layout (복습)

- subpage의 layout은 없어도 되지만, **RootLayout 컴포넌트는 반드시 있어야 함**.
- 문서에서는 root layout의 이름을 `DashboardLayout`이라고 했지만, layout은 결국 routing page를 위한 것이기 때문에 특별한 이유가 없다면 `RootLayout`으로 명명하는 것이 좋음.

### 3. Creating a nested route (중첩 라우트 만들기)

- 중첩 라우트는 다중 URL 세그먼트로 구성된 라우트임. 예를 들어 `/blog/[slug]` 경로는 `/`(Root Segment), `blog`(Segment), `[slug]`(Leaf Segment) 세 개의 세그먼트로 구성됨.
- 폴더는 URL 세그먼트에 매핑되는 경로 세그먼트를 정의하는 데 사용되고, 파일(`page`, `layout` 등)은 세그먼트에 표시되는 UI를 만드는 데 사용됨. 폴더를 중첩하면 중첩된 라우트를 만들 수 있음.
- `/blog`에 대한 경로를 추가하려면 `app` 디렉토리에 `blog` 폴더를 만들고, 공개적으로 액세스할 수 있도록 `page.tsx` 파일을 추가함.
  - 문서 예제 코드(`@/lib/posts`, `@/ui/post` import)를 그대로 복사하면 해당 모듈이 없어 오류가 발생함. 실습에서는 `<li>Post 1</li>` 같은 더미 리스트를 바로 출력하는 방식으로 대체함.
- 폴더 이름을 대괄호(예: `[slug]`)로 묶으면 데이터에서 여러 페이지를 생성하는 데 사용되는 **동적 경로 세그먼트**가 생성됨(예: 블로그 게시물, 제품 페이지 등). 특정 블로그 게시물 경로를 만들려면 `blog` 안에 새 `[slug]` 폴더를 만들고 `page` 파일을 추가함.

### 4. Dynamic Segment - [slug]의 이해

- **슬러그(Slug)**: 신문·잡지 제목처럼 핵심 의미를 포함한 단어만 조합해 간단명료하게 작성한 경로 표현에서 유래함.
- 경로 `/blog/[slug]`의 `[slug]` 부분은 불러올 데이터의 key를 의미하므로, 데이터에는 `slug` key가 반드시 있어야 함(`[foo]`라면 데이터에 `foo` key가 있어야 함).
- 디렉토리 구조: `app/blog/page.tsx`(블로그 메인/목록), `app/blog/[slug]/page.tsx`(블로그 상세 페이지).

```tsx
// app/blog/[slug]/page.tsx
import { posts } from "../posts"

export default async function Posts({ params }: { params: { slug: string } }) {
  const { slug } = await params
  const post = posts.find((p) => p.slug === slug)

  if (!post) {
    return <h1>게시글을 찾을 수 없습니다!</h1>
  }

  return (
          <article>
            <h1>{post.title}</h1>
            <p>{post.content}</p>
          </article>
  )
}
```

- **오류**: `Route "/blog/[slug]" used params.slug. params should be awaited before using its properties.`
  - Next.js 15부터 `params`와 `searchParams`는 Promise 기반 객체이므로, 바로 쓰면 안 되고 `await`하거나 props의 구조 분해에서 미리 `await`해야 함. 서버를 재실행해야 정상 동작할 수도 있음.
  - `async function`: 함수를 `async`로 선언해야 내부에서 `await`를 쓸 수 있음.
  - `const { slug } = await params;`: `await params`는 params가 가리키는 Promise를 해제(resolve)해서 실제 객체 `{ slug: "..." }`를 얻고, `const { slug } = ...`로 그 객체에서 `slug` 프로퍼티만 꺼내 오는 구조 분해 할당임(`const resolved = await params; const slug = resolved.slug;`와 동일).
  - `const post = posts.find((p) => p.slug === slug)`: `posts`는 배열(더미 데이터나 DB 조회 결과)이고, `.find()`는 조건에 맞는 첫 번째 요소를 반환, 못 찾으면 `undefined`를 반환함. 찾는 게 없는데 `post.title` 같은 접근을 하면 런타임 에러가 나므로 `if (!post)` 존재 검사가 필요함(문서에는 없어서 추가한 부분).
  - 데이터 소스가 크다면 `.find()`는 O(n)이므로 DB 쿼리로 바꿔야 함. O(n)은 입력 데이터 크기 n에 비례해 시간/메모리 사용량이 선형적으로 증가한다는 의미.
  - `Promise<{ slug: string }>` 타입을 명시하지 않아도 오류 없이 동작하지만, params가 비동기식이라는 것을 명확히 하고 코드 가독성을 높이며 `await`을 깜빡했을 때 TypeScript가 잡아줄 수 있으므로 Promise 명시를 권장함.

- `/blog/page.tsx`도 더미 데이터를 `map` 함수(구조 분해 할당)로 출력하도록 수정함. 보통 `/blog/page.tsx`는 포스팅 리스트를, `/blog/[slug]/page.tsx`는 상세 페이지를 출력하는 역할을 함.

### 5. Nesting layouts (중첩 레이아웃)

- 기본적으로 폴더 계층 구조의 레이아웃도 중첩되어 있음. 즉, 자식 prop을 통해 자식 레이아웃을 감싸게 됨. 특정 경로 세그먼트(폴더) 안에 레이아웃을 추가하여 레이아웃을 중첩할 수 있음.
- 예를 들어 `/blog` 경로에 대한 레이아웃을 만들려면 `blog` 폴더 안에 새 `layout` 파일을 추가함(`app/blog/layout.tsx`). `[slug]`에도 동일하게 레이아웃을 추가해볼 수 있음(`app/blog/[slug]/layout.tsx`).
- 위 레이아웃들을 결합하면 루트 레이아웃(`app/layout.tsx`)이 blog 레이아웃(`app/blog/layout.tsx`)을 감싸고, blog 레이아웃은 blog page와 블로그 게시물 페이지(`[slug]`)를 감쌈.
- 실습: RootLayout / BlogLayout / SlugLayout 각각에 구분되는 header·footer 문구를 추가한 뒤 렌더링 결과를 확인하면, `Root Layout Header` → `Blog Layout Header` → `Slug Layout Header` → 페이지 콘텐츠 → `Slug Layout Footer` → `Blog Layout Footer` → `Root Layout Footer` 순서로 계층적으로 중첩되어 출력됨을 확인함.

### 6. Rendering with search params (검색 매개변수를 사용한 렌더링)

- 서버 컴포넌트 `page`에서는 `searchParams` prop(타입: `Promise<{ [key: string]: string | string[] | undefined }>`)을 사용하여 검색 매개변수에 접근할 수 있음.
- `searchParams`를 사용하면 해당 페이지는 **동적 렌더링(dynamic rendering)**으로 처리됨. URL의 쿼리 파라미터를 읽기 위해서는 요청(request)이 필요하기 때문에, Next.js는 이 페이지를 정적으로 미리 생성할 수 없고 요청이 올 때마다 새로 렌더링함.
- 클라이언트 컴포넌트는 `useSearchParams` Hook을 사용하여 검색 매개변수를 읽을 수 있음.
- **언제 무엇을 사용하나**
  - 페이지 데이터 로드를 위해 검색 매개변수가 필요한 경우(페이지 매김, DB 필터링 등) → `searchParams` prop
  - 검색 매개변수가 클라이언트에서만 사용되는 경우(이미 로딩된 목록 필터링 등) → `useSearchParams`
  - 콜백이나 이벤트 핸들러에서 리랜더링 없이 읽고 싶은 경우 → `new URLSearchParams(window.location.search)`
- **params vs searchParams**: `params`는 동적 세그먼트(`[slug]`)에서 가져오는 값으로 URL의 path 부분 데이터, `searchParams`는 query string에서 가져오는 값으로 URL의 `?` 이후 key=value 데이터임.
- `searchParams`란 URL의 쿼리 문자열(Query String)을 읽는 방법임. 예: `/products?category=shoes&page=2` → `category=shoes`, `page=2`가 search parameters. `searchParams`는 컴포넌트의 props로 전달되며, 내부적으로는 `URLSearchParams`처럼 작동함.
- **정적 렌더링 vs 동적 렌더링 비교**

| 항목 | 정적 렌더링 (Static) | 동적 렌더링 (Dynamic) |
| --- | --- | --- |
| 예시 | `/about`, `/blog` (미리 생성됨) | `/products?page=2` (요청 시 생성) |
| 장점 | 빠름, 캐시 가능 | 유연함, 쿼리나 요청 기반 응답 가능 |
| searchParams 사용 | 불가능 | 가능 |

- **실습**(`app/products/page.tsx`)

```tsx
export default async function ProductsPage({
                                             searchParams,
                                           }: {
  searchParams: Promise<{ id?: string; name?: string }>
}) {
  const { id = "non id", name = "non name" } = await searchParams
  return (
          <div>
            <h1>Products Page</h1>
            <p>id : {id}</p>
            <p>name : {name}</p>
          </div>
  )
}
```
- 6번 라인: `await searchParams`로 Promise가 끝나면 실제 값(객체)이 반환되고, 비구조화 할당으로 속성을 꺼내 옴. `{ id = "non id", name = "non name" }`처럼 왼쪽에 초기값을 지정해 두면 값이 없을 때 기본값이 사용됨.
- 브라우저 확인: `/products` 접속 시 `id: non id`, `name: non name`(기본값)이 출력되고, `/products?id=foo&name=bar` 접속 시 `id: foo`, `name: bar`가 출력됨. 없는 속성(`&etc=1`)을 추가해도 오류는 없지만 의미는 없으며, 속성은 필요한 만큼 사용 가능함.

### 7. Linking between pages (페이지 간 연결) & Route 방식 비교

- `<Link>`는 Next.js에서 경로를 탐색하는 기본 방법이며, 보다 고급 탐색을 위해 `useRouter` Hook을 사용할 수도 있음.
- **React vs Next.js 라우팅 방식 차이**

| 항목 | React (기본) | Next.js |
| --- | --- | --- |
| 라우팅 방식 | 수동 (사용자가 직접 설정) | 자동 (폴더/파일 기반) |
| 라우터 도구 | `react-router-dom` 같은 외부 라이브러리 필요 | 자체 내장된 파일 기반 라우팅 시스템 |
| 라우트 정의 방식 | 코드에서 직접 `<Route>`로 정의 | 파일/폴더 이름으로 라우트가 자동 매핑됨 |
| 예시 | `<Route path="/about" element={<About />} />` | `pages/about.js` 또는 `app/about/page.tsx` → `/about` 경로 자동 생성 |

- React는 기본적으로 라우팅 기능이 없기 때문에 직접 라우터 라이브러리를 설치해서 라우팅을 설정해야 하지만, Next.js는 자체적으로 라우팅 시스템을 내장하고 있음.

---

## [2026-09-16] 3주차: 프로젝트 구성 심화 & Layouts and Pages

### 1. Folder and file conventions (이어서)

- **Route Groups(라우트 그룹)**: 폴더를 `(folderName)`처럼 괄호로 감싸면 URL 경로에 포함되지 않으면서 코드만 정리할 수 있음. 라우팅되지 않는 파일은 `_folder`(비공개 폴더)에 함께 저장함.
- **Parallel / Intercepted Routes(병렬 및 가로채기 라우팅)**: 슬롯 기반 레이아웃, 모달 라우팅 같은 특정 UI 패턴에 적합함. 부모 레이아웃에 렌더링되는 명명된 슬롯에는 `@slot`을 사용하고, 인터셉트 패턴(`(.)folder`, `(..)folder`, `(...)folder`)을 사용하면 URL을 변경하지 않고도 다른 경로를 현재 레이아웃 위에 렌더링할 수 있음(예: 목록 위에 모달로 상세 보기 표시).
- **메타데이터 파일 규칙**: `favicon`, `icon`, `apple-icon` 등 앱 아이콘 파일 / `opengraph-image`, `twitter-image` 등 SNS 공유 이미지 파일 / `sitemap`, `robots` 등 SEO 파일이 규칙적인 이름으로 제공됨.
- **Open Graph Protocol**: 링크를 SNS(페이스북, 인스타그램, X, 카카오톡 등)로 공유할 때 '미리보기'를 생성하는 프로토콜. 페이스북이 주도하는 표준이며, 웹페이지의 `<head>` 메타 태그에 `og:title`, `og:description`, `og:image` 등을 선언함.

### 2. Organizing your project (프로젝트 구성하기)

- Next.js는 파일 구성 방식에 제약이 없지만, 체계적인 구성을 돕는 몇 가지 기능을 제공함.
- **Component hierarchy(컴포넌트 계층 구조)**: `layout.js` → `template.js` → `error.js`(오류 경계) → `loading.js`(서스펜스 경계) → `not-found.js`(오류 경계) → `page.js` 순서로 중첩되어 렌더링됨.
- **Colocation(코로케이션)**: 파일·폴더를 기능별로 그룹화하여 구조를 명확히 정의하는 것. `app` 디렉토리 내 파일은 `page.js`/`route.js`가 없으면 라우팅되지 않으므로 컴포넌트·유틸 파일을 라우팅 세그먼트 안에 안전하게 함께 둘 수 있음.
- **Private folders(비공개 폴더)**: 폴더 앞에 언더스코어를 붙여(`_folderName`) 만들며, 해당 폴더와 하위 폴더 전체가 라우팅에서 제외됨. UI 로직/라우팅 로직 분리, 파일 정렬·그룹화, 이름 충돌 방지 등에 유용함.
- **Route groups(라우팅 그룹)**: 폴더를 괄호로 묶어(`(folderName)`) 사이트 섹션·팀별로 파일을 구성할 수 있음. 동일한 라우팅 세그먼트 레벨에 여러 루트 레이아웃을 만들 때도 사용함.
- **src 디렉토리**: `app`을 포함한 애플리케이션 코드를 `src/` 폴더 안에 선택적으로 저장하여, 프로젝트 루트의 설정 파일과 분리할 수 있음.

### 3. Layouts and Pages

- 이번 장에서는 **레이아웃과 페이지를 만들고 서로 연결하는 방법**을 다룸. Next.js는 파일 시스템 기반 라우팅을 사용하므로 폴더·파일로 경로를 정의함.

#### 3-1. Creating a page (페이지 만들기)

- `page`는 특정 경로에서 렌더링되는 UI임. `app` 디렉토리에 `page` 파일을 추가하고 React 컴포넌트를 `default export`하여 생성함.

```tsx
// app/page.tsx
export default function Page() {
  return <h1>Hello Next.js!</h1>
}
```

#### 3-2. Creating a layout (레이아웃 만들기)

- `layout`은 여러 페이지에서 공유되는 UI이며, 네비게이션 시 **state와 상호작용을 유지**하고 다시 렌더링되지 않음.
- `layout` 파일에서 컴포넌트를 `default export`하며, `children` prop(page 또는 다른 layout)을 반드시 받아야 함.
- `app` 디렉토리 루트에 정의된 레이아웃은 **루트 레이아웃**이라 하며 **필수**이고, `<html>`·`<body>` 태그를 포함해야 함.
-  subpage의 layout은 없어도 되지만, **RootLayout(루트 레이아웃) 컴포넌트는 반드시 있어야 함**. 이름은 특별한 이유가 없다면 `RootLayout`으로 하는 것이 좋음(문서의 `DashboardLayout` 예시는 폴더명이 아닌 라우팅 용도이기 때문).

```tsx
// app/layout.tsx
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
          <html lang="en">
          <body>{children}</body>
          </html>
  )
}
```

#### 3-3. Opting for loading skeletons on a specific route (특정 라우트에 로딩 스켈레톤 적용)

- 특정 라우트 폴더에만 로딩 스켈레톤을 적용하려면 새 라우팅 그룹(예: `(overview)`)을 만들고 그 안으로 `loading.tsx`를 이동함 → URL 구조에 영향을 주지 않고 해당 라우트에만 로딩 UI가 적용됨.
- 로딩 속도가 빨라 확인이 어려우므로, `await new Promise(resolve => setTimeout(resolve, 3000))`으로 지연시켜 테스트함.

#### 3-4. Creating multiple root layouts (여러 개의 루트 레이아웃 만들기)

- 최상위 `layout.js`를 제거하고 각 라우팅 그룹 내부에 개별 `layout.js`를 추가하면 여러 개의 루트 레이아웃을 만들 수 있음.
- 완전히 다른 UI/UX를 갖는 섹션(예: `(marketing)`, `(shop)`)으로 앱을 분할할 때 유용하며, 각 루트 레이아웃에 `<html>`·`<body>` 태그를 모두 추가해야 함.

---

## [2026-09-09] 2주차: 프로젝트 수동 생성 & 프로젝트 구조와 라우팅 규칙

### 1. Installation - 프로젝트 수동 생성 (개념 이해용, 실습은 자동 생성 사용)

- Next.js는 **file-system Routing**을 사용함. `app` 디렉토리 안의 `layout.tsx`(루트 레이아웃, `<html>`/`<body>` 필수)와 `page.tsx`(홈 페이지)로 시작함.
- 수동 생성 시 타입스크립트 환경이 아니므로 `@types/react`, `@types/react-dom`을 `-D`(devDependencies) 옵션으로 추가 설치해야 오류가 없음.
- `public` 디렉토리는 정적 리소스(이미지 등) 저장용이며, 기본 URL(`/`)로 바로 참조 가능함(`public/profile.png` → `/profile.png`).
- `package.json`에 `dev`/`build`/`start`/`lint` 스크립트를 등록하며, **Turbopack**이 기본 번들러임(Webpack은 `--webpack` 옵션으로 사용).
- 개발 서버 실행: `pnpm dev` 후 `http://localhost:3000`에 **수동으로 접속**해야 함(React와 다름).
- import 절대경로 별칭은 `tsconfig.json`의 `paths` 옵션으로 설정함(예: `@/components/button`). 단, `baseUrl`은 TypeScript 6.0부터 Deprecated(7.0에서 삭제 예정)이므로 최신 방식은 `baseUrl` 없이 `paths`에 상대 경로(`./src/*`)를 직접 명시함.

### 2. 자동 생성 방식 (`pnpm create next-app@latest`)

- 실습에서는 이 방식을 사용함. 프로젝트 이름 입력 후 **Yes(권장 기본값) / No, 이전 설정 재사용 / No, 직접 커스터마이즈** 중 선택함.
- 커스터마이즈 시 TypeScript, ESLint, React Compiler, Tailwind CSS, `src/` 디렉토리, App Router, import alias(기본 `@/*`) 여부를 순서대로 선택함.
- 자동 생성 시 `tsconfig.json`, `eslint.config.mjs`, `app/layout.tsx`, `app/page.tsx` 등 수동 생성 시 직접 해야 했던 설정들이 자동으로 처리됨.

### 3. ESLint 설정 방식: `.eslintrc.json` vs `eslint.config.mjs`

- `.eslintrc.json`은 JSON 형식으로 간단하지만 주석·조건문 등을 쓸 수 없어 복잡한 설정이 어려움.
- `eslint.config.mjs`는 JS 모듈(ESM) 형식으로, ESLint v9 이상 공식 권장 방식이며 최신 Next.js의 기본값임. 함수/변수 등을 사용한 동적 설정이 가능함.
- 두 방식 모두 현재 지원되며, 필요 시 서로 마이그레이션 가능함.

### 4. 용어 정의

- **route(라우트)**: 경로 / **routing(라우팅)**: 경로를 찾아가는 과정. path와의 혼동을 피하기 위해 대부분 "라우팅"으로 번역함.
- **directory / folder**: OS에 따라 다른 용어일 뿐 같은 의미로 이해하면 됨.
- **segment**: 라우팅과 관련된 directory의 별칭 정도로 이해하면 됨.

### 5. Folder and file conventions (폴더 및 파일 규칙)

- **최상위 폴더**: `app`(앱 라우터), `pages`(페이지 라우터), `public`(정적 리소스), `src`(선택적 소스 폴더).
- **최상위 파일**: `next.config.js`(Next.js 설정), `package.json`(종속성/스크립트), `.env`류(환경 변수), `tsconfig.json`/`jsconfig.json`(타입/모듈 설정) 등.
- **라우팅 파일**: `layout`(레이아웃), `page`(페이지), `loading`(로딩 UI), `error`/`global-error`(오류 UI), `not-found`(404 UI), `route`(API 엔드포인트) 등 규칙적인 이름의 파일로 구성함.
- **중첩 라우팅(Nested routes)**: 디렉토리 중첩 = URL 세그먼트 중첩. 각 레이아웃은 하위 세그먼트를 감싸며, `page.tsx`나 `route.ts`가 있는 디렉토리만 실제 경로로 공개됨.

### 6. 동적 라우팅 (Dynamic routes) — 3가지 구분

핵심 차이: **하위 경로를 어디까지 허용하는가** / **동적 세그먼트 없는 기본 경로를 처리할 수 있는가**

| 구분 | 디렉토리 구조 | 특징 | 예시 |
|---|---|---|---|
| 일반 동적 라우팅 | `[slug]` | 1개 세그먼트만 매칭. 기본 경로·하위 경로는 404 | `/posts/abc` ◯ / `/posts` ✕ / `/posts/abc/def` ✕ |
| Catch-all 라우팅 | `[...slug]` | 하위 경로 깊이 상관없이 모두 매칭, 단 기본 경로는 불가 | `/shop/clothing`, `/shop/clothing/shirts` ◯ |
| Optional Catch-all | `[[...slug]]` | Catch-all + 기본 경로(파라미터 없음)까지 매칭 | `/posts`, `/posts/abc`, `/posts/abc/def` 모두 ◯ |

- `params` 속성을 통해 slug 값을 받아 page에서 사용함.
- *슬러그(Slug): 신문·잡지 제목처럼 중요한 의미의 단어만으로 구성한 경로 표현.*
