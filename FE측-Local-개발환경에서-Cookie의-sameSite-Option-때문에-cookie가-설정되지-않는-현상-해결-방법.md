FE 개발자 입장에서, development 환경 기준으로 생각해보면, 우리의 FE 주소는 `localhost:3000` 이고 BE 주소는 `api.peekle.kr` 이다.
이는 명확히 Cross-Site 요청이며, Cookie Option을 `sameSite: none`을 부여하지 않으면 Cookie가 Setting되지 않는다.
`domain: localhost`를 시도해보았으나 이 또한 동작하지 않았다. 이에 따라 아래와 같은 방법을 제안한다.

### Next Middleware 이용 방법

Next는 Server가 있는 것이나 마찬가지이기 때문에, BE측의 Response를 가로챌 수 있다.

```ts
// src/middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(req: NextRequest) {
  const url = req.nextUrl.clone();
  const accessToken = url.searchParams.get('accessToken');
  const refreshToken = url.searchParams.get('refreshToken');

  // const accessTokenCookie = req.cookies.get('peekleAccessToken');
  // const refreshTokenCookie = req.cookies.get('peekleRefreshToken');

  // console.log('Middleware - accessTokenCookie:', accessTokenCookie);
  // console.log('Middleware - refreshTokenCookie:', refreshTokenCookie);

  // console.log(req);

  if (!accessToken || !refreshToken) {
    return NextResponse.next();
  }

  // 🔥 1. URL에서 토큰 쿼리를 먼저 제거합니다.
  url.searchParams.delete('accessToken');
  url.searchParams.delete('refreshToken');

  // 🔥 2. 최종 목적지(리디렉션)에 대한 응답 객체를 먼저 생성합니다.
  const res = NextResponse.redirect(url);

  const isProduction = process.env.NODE_ENV === 'production';

  // 🔥 3. 바로 그 리디렉션 응답 객체(res)에 쿠키를 설정합니다.
  res.cookies.set('peekleAccessToken', accessToken, {
    httpOnly: true,
    maxAge: 60 * 15, // 15분
    path: '/',
    // 🔥 4. 운영 환경에서만 secure와 sameSite='none'을 적용합니다.
    secure: isProduction,
    sameSite: isProduction ? 'none' : 'lax', // 개발 환경에서는 'lax'가 더 안전합니다.
  });

  res.cookies.set('peekleRefreshToken', refreshToken, {
    httpOnly: true,
    maxAge: 60 * 60 * 24 * 14, // 14일
    path: '/',
    secure: isProduction,
    sameSite: isProduction ? 'none' : 'lax',
  });

  // 🔥 5. 쿠키가 설정된 리디렉션 응답을 반환합니다.
  return res;
}

export const config = {
  matcher: '/((?!api|_next/static|_next/image|favicon.ico).*)',
};

```

임시방편으로, Development 환경에 한정해서 Server는 QueryString에 AccessToken과 RefreshToken 등의 정보를 담아서 Redirect을 한다.
그럼 Next Middleware가 이를 받아서 스스로 쿠키 설정을 하도록 한다.

일단 이건 동작하는 것을 확인하긴 했습니다.

기타 제반 코드 함께 첨부합니다.

```ts
// src/app/auth/oauth/callback/page.tsx
import { notFound } from 'next/navigation';

import { LoginButton } from './LoginButton';

type OAuthCallbackQueryType = {
  type: 'login' | 'register';
  oauthProvider: 'google' | 'kakao';
  accessToken?: string;
  refreshToken?: string;
  registerToken?: string;
};

type SearchParams = Promise<OAuthCallbackQueryType>;

interface OAuthCallbackPageProps {
  searchParams: SearchParams;
}

const OAuthCallbackPage = async ({ searchParams }: OAuthCallbackPageProps) => {
  const { type, accessToken, refreshToken, oauthProvider, registerToken } = await searchParams;

  if (type === 'login') {
    console.log({ type, oauthProvider, accessToken, refreshToken });

    return (
      <>
        <div>type : login</div>
        <LoginButton />
      </>
    );
  } else if (type === 'register') {
    // Handle failed authentication

    console.log({ type, oauthProvider, registerToken });
    return <>register</>;
  } else {
    return notFound();
  }
};

export default OAuthCallbackPage;
```

```ts
// src/app/auth/oauth/callback/LoginButton.tsx

'use client';

export const LoginButton = () => {
  const handleClick = () => (window.location.href = 'https://api.peekle.kr/v1/auth/kakao/login');
  // const handleClick = () => (window.location.href = 'http://localhost:7777/v1/auth/kakao/login');
  return <button onClick={handleClick}>다시 로그인하기</button>;
};
```


### Proxy 이용 방법

같은 도메인에서 (`*.peekle.kr`) 요청을 날리기만 하면 정상적으로 cookie가 세팅되어 문제가 없을 것이다.

```ts
// next.config.js

/** @type {import('next').NextConfig} */
const nextConfig = {
  async rewrites() {
    return [
      {
        source: '/api/:path*', // 1. 프론트에서 /api/로 시작하는 모든 요청은
        destination: 'https://api.peekle.kr/:path*', // 2. 실제 백엔드 API 주소로 대신 요청해준다.
      },
    ];
  },
};

module.exports = nextConfig;
```

Gemini가 이렇게 하면 된다고 하는데 API 요청까지는 작성해보기 너무 귀찮아서 그냥 냅뒀습니다.
시도해보셔도 좋을 것 같아요.

