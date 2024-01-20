## HTTP response
<img src="https://github.com/jiaeYoon/softeer3-be-was/assets/68904755/76cc98e7-24a8-41f1-abec-b3f3fc951a6b" width="50%"/>   

**ETag(Entity Tag)**   
- HTTP response header에서 특정 버전의 리소스를 식별하는 식별자   
- 즉, 리소스가 바뀌었는지 확인한다. 특정 URL 리소스가 변경되면 새로운 ETag가 생성된다

**Accept-Ranges**   
- Range* 요청에 대한 처리 지원 여부를 알려줌([🔗](https://withbundo.blogspot.com/2017/08/http-16-http-i-accept-range-etag.html))   
- `Accept-Ranges : bytes` : Range 요청을 지원한다   
`Accept-Ranges : none` : Range 요청을 지원하지 않는다   

**Content-Type**   
- 전송되는 데이터의 타입을 나타낸다   
- 데이터를 받는 측에서는 Content-Type에 따라 데이터를 어떻게 처리해야 할 지 판단한다   
- HTTP 통신에서 Content-Type은 **MIME 표준**에 정의된 것을 사용한다   

<br>

## MIME Type
- Multipurpose Internet Mail Extensions Type
- 문서, 파일 또는 바이트 집합의 성격과 형식을 나타낸다   
- 형식 : `type/subtype`
- Content-Type 종류

  - 문자 : `text/plain`
  - HTML : `text/html`
  - 스타일시트(CSS) : `text/css`
  - 이미지 : `image/png`, `image/jpeg`, `image/gif`, `image/webp`
  - 자바스크립트 : `text/javascript`
  - favicon : `image/vnd.microsoft.icon`
  - JSON : `application/json`


<br>

--- 

> **Range**   
> HTTP Request의 헤더에 포함된 정보로 컨텐츠의 일부분만 보내도록 요청할 수 있다   
> 이러한 부분 요청은 대형 미디어나 파일 다운로드 도중 일시정지와 다시 시작 기능에 유용하다   