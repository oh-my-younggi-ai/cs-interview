# 웹 (Web)

## 웹 아키텍처와 표준 (Web Architecture and Standards)

## URI와 리소스 모델 (URI and Resource Model)

* [URI](/web/uri.md) - 웹에서 상품, 사용자, 문서처럼 식별 가능한 리소스를 가리키기 위해 scheme, authority, path, query 등을 조합한 문자열. (freq: high)

## HTTP (HTTP)

* [HTTP](/web/http.md) - 클라이언트와 서버가 리소스를 요청하고 응답하기 위해 메서드, 요청 대상, 헤더, 본문, 상태 코드를 정의한 애플리케이션 계층 프로토콜. (freq: high)
* [HTTP 1.0, 1.1, 2](/web/http-versions.md) - 연결 재사용과 다중화의 발전으로 HTTP 요청과 응답의 연결 비용과 대기 문제를 줄여 온 버전별 차이. (freq: high)

## 브라우저 구조 (Browser Architecture)

## 렌더링 파이프라인 (Rendering Pipeline)

## HTML과 CSS (HTML and CSS)

## JavaScript 런타임과 이벤트 루프 (JavaScript Runtime and Event Loop)

## DOM과 Web API (DOM and Web APIs)

## 클라이언트 측 애플리케이션 아키텍처 (Client-Side Application Architecture)

## 서버 측 웹 아키텍처 (Server-Side Web Architecture)

* [Filter, Interceptor, AOP의 경계](/web/filter-interceptor.md) - Filter는 서블릿 경계에서, Interceptor는 Spring MVC 핸들러 실행 경계에서 동작한다. (freq: high)

* [Spring MVC 요청과 응답 흐름](/web/spring-mvc.md) - Spring MVC는 Servlet 기반으로 요청을 컨트롤러에 연결하고 응답을 처리하는 웹 프레임워크다. (freq: high)

* [Web Server](/web/web-server.md) - 클라이언트 연결을 수락하고 HTTP 요청을 해석해 적절한 리소스 또는 애플리케이션 처리 결과를 HTTP 응답으로 돌려주는 서버 소프트웨어. (freq: high)

## 웹 API 설계 (Web API Design)

* [REST와 HATEOAS](/web/rest.md) - URI로 리소스를 식별하고 HTTP 메서드로 의도를 표현하며, HATEOAS로 다음 가능한 행동을 링크로 제공하는 API 설계 원칙. (freq: high)

## 상태와 세션 관리 (State and Session Management)

* [Cookie](/web/cookie.md) - 서버가 응답으로 설정하고 브라우저가 저장한 뒤 도메인과 경로 같은 조건에 맞는 이후 요청에 자동으로 전송할 수 있는 작은 상태 데이터. (freq: high)
* [Session](/web/session.md) - 서버가 세션 ID를 키로 로그인 상태 같은 요청 간 사용자 상태를 보관하고 만료와 삭제를 제어하는 상태 관리 방식. (freq: high)

## 브라우저 저장소 (Browser Storage)

## 웹 신원과 인증 (Web Identity and Authentication)

* [Token-Based Authentication](/web/token.md) - 클라이언트가 access token을 요청마다 제출하고 서버가 서명 검증 또는 토큰 조회로 사용자 인증과 권한을 판단하는 방식. (freq: high)

## 실시간 및 스트리밍 통신 (Real-Time and Streaming Communication)

## 캐싱, 프록시, CDN (Caching, Proxy, and CDN)

* [HTTP Cache](/web/http-cache.md) - 이전 HTTP 응답을 저장하고 freshness와 검증 규칙에 따라 재사용해 지연 시간, 네트워크 전송량, 서버 부하를 줄이는 메커니즘. (freq: high)

## 웹 성능 (Web Performance)

## 접근성 (Accessibility)

## 국제화와 지역화 (Internationalization and Localization)

## SEO와 검색 노출 (SEO and Discoverability)

## 프로그레시브 웹 앱과 오프라인 웹 (Progressive Web Application and Offline Web)

## 웹 보안 (Web Security)

* [TLS Handshake](/web/tls.md) - HTTPS에서 서버 인증과 세션 키 합의를 수행해 이후 HTTP 데이터를 기밀성, 무결성으로 보호하는 과정. (freq: high)
* [CORS](/web/cors.md) - 브라우저가 다른 출처의 응답을 JavaScript에서 읽도록 서버가 허용하는 HTTP 기반 보안 규칙. (freq: high)
