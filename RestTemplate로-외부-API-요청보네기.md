> 현재 프로젝트에서 문자 인증을 보내기 위해 알리고 문자 전성 API를 사용하고, 위도와 경도에 따른 주소를 얻기 위해 카카오 지도 API를 사용해야 했습니다.
> 

스프링에서 외부 API를 호출하는 몇가지 방법을 찾아 보았습니다. 

- HttpURLConnection/URLConnection
- RestTemplate
- WebClient
- OpenFeign

등 이 있습니다. (따른 방법도 많다)

- **HttpURLConnection**은 자바에서 http 통신을 가능하게 해주는 클래스입니다. 동기적으로 요청을 보내고, 응답을 받을 때까지 스레드가 대기 상태에 있습니다. 기본적인 요청/응답기능이 제공되지만, 추가적인 기능들에 대해선 직접 구현해야 합니다. → 상대적으로 저수준의 API에 해당합니다.
- **RestTemplate**는 스프링 3.0에서 추가 되었습니다. HpptClient를 추상화해서 제공합니다. RESTful형식에 맞춥니다. HTTP 서버와의 통신을 단순화하고 Restful 원칙을 지킵니다. 그러나 Blocking 기반의 동기방식을 사용합니다.
- **WebClient**는 스프링 5부터 도입된 웹 클라이언트 라이브러리로 비동기/논블로킹 방식으로 외부 API를 호출할 수 있습니다. 높은 처리량과 확장성을 지원하고, 리액티브 프로그래밍을 할 수 있습니다. 데이터 스트림을 효과적으로 처리할 수 있다. 그러나 무거운 WebFlux에 대한 의존성이 필요합니다. → 따라서 러닝 커브 역시 생길 수 있습니다.
- **OpenFeign**은  Netflix에 의해 처음 만들어진 Declarative(선언적인) HTTP Client 도구로써, 외부 API 호출을 쉽게할 수 있도록 도와줍니다. 그러나 spring cloud 모듈을 추가해야 하고, 테스트 도구를 제공하지 않습니다.

→ 각 특징을 살펴보고 저희 프로젝트인 spring boot 3.1.1 , java 17, spring-boot-start-web 환경에서 가장 쉽고 간단하게 외부 API를 호출하는 방법은 RestTemplate를 사용하는 것이라 생각했습니다.

### RestTemplate의 동작원리


<img width="716" alt="1" src="https://github.com/tukcomCD2024/DroidBlossom/assets/97604953/ad73e079-9a93-41ad-8bb7-88998d1d69a0">


1. 어플리케이션이 RestTemplate를 생성하고, URI, HTTP메소드 등의 헤더를 담아 요청한다.
2. RestTemplate 는 HttpMessageConverter 를 사용하여 requestEntity 를 요청메세지로 변환한다.
3. RestTemplate 는 ClientHttpRequestFactory 로 부터 ClientHttpRequest 를 가져와서 요청을 보낸다.
4. ClientHttpRequest 는 요청메세지를 만들어 HTTP 프로토콜을 통해 서버와 통신한다.
5. RestTemplate 는 ResponseErrorHandler 로 오류를 확인하고 있다면 처리로직을 태운다.
6. ResponseErrorHandler 는 오류가 있다면 ClientHttpResponse 에서 응답데이터를 가져와서 처리한다.
7. RestTemplate 는 HttpMessageConverter 를 이용해서 응답메세지를 java object(Class responseType) 로 변환한다.
8. 어플리케이션에 반환된다.

## ResTemplate의 유의점

- RestTemplate 은 기본적으로 connection pool 을 사용하지 않습니다. 따라서 연결할 때 마다, 로컬 포트를 열고 tcp connection 을 맺습니다.
- 자바는 멀티 쓰레드 기반으로 병렬처리가 가능합니다. 만약 타 서비스 실행시간이 10초라 하고 동시에 10000개의 요청이 들어온다면  요청을 수행하는 쓰레드 마다 10초 동안 사용중인 상태가 유지될 것입니다.
- 모든 쓰레드가 RestTemplate 요청으로 인해 더 이상 가용 쓰레드가 없어지면 다른 기능들이 동작하지 않을 수 가 있습니다.

→ **따라서 RestTemplate에서 사용할 쓰레드풀을 별도로 설정해서 운영해야 합니다.** 

## RestTemplate Config 작성

<img width="752" alt="image" src="https://github.com/tukcomCD2024/DroidBlossom/assets/97604953/bf35bc89-ba6e-4d9a-b8c4-bdd55be0ac89">


**변환**

1. `formHttpConverter()` 메서드:
    - `FormHttpMessageConverter`는 폼 데이터를 처리하는데 사용됩니다. `RestTemplate`은 이 컨버터를 사용하여 폼 데이터를 생성하고 전송할 수 있습니다.
    - `addPartConverter(new ByteArrayHttpMessageConverter())`는 바이트 배열을 처리하는데 사용되는 추가적인 컨버터를 등록하고 있습니다.
    - `setMultipartCharset(StandardCharsets.UTF_8)`는 멀티파트 요청 시에 사용할 문자 인코딩을 설정합니다.
    - `setSupportedMediaTypes(Collections.singletonList(MediaType.MULTIPART_FORM_DATA))`는 이 컨버터가 지원하는 미디어 타입을 설정합니다.
2. `mappingJackson2HttpMessageConverter()` 메서드:
    - `MappingJackson2HttpMessageConverter`는 JSON 데이터를 처리하는데 사용됩니다.
    - `setSupportedMediaTypes(List.of(MediaType.TEXT_HTML, MediaType.APPLICATION_JSON_UTF8))`는 이 컨버터가 지원하는 미디어 타입을 설정합니다. 여기서는 HTML과 JSON을 지원하도록 설정되어 있습니다.

<img width="752" alt="image" src="https://github.com/tukcomCD2024/DroidBlossom/assets/97604953/a59d9fa7-3803-4eae-8156-1fb51ff63e8a">

- RestTemplate 내부에는 ClientHttpRequestFactory 인터페이스 유형의 구현체를 사용하여 요청을 처리할 수 있는데 HttpComponentsClientHttpRequestFactory로 커넥션 풀을 설정할 수 있습니다.
1. `connectionManager()` 메서드:
    - `setMaxConnTotal(MAX_CONNECTION_TOTAL)`는 풀이 가질 수 있는 최대 전체 커넥션 수를 설정합니다.
    - `setMaxConnPerRoute(MAX_CONNECTION_PER_ROUTE)`는 각 (IP + PORT) 당 커넥션 쓰레드 수에 대해 허용되는 최대 커넥션 수를 설정합니다. 이때 IP + PORT는 외부 서버의 IP와 Port를 의미합니다.
- 하지만 HTTP 통신 과정에서 수행되는 유효 시간을 지정하지 않았기 때문에 이것만으로는 쓰레드를 완전히 가용하지 못합니다. 통신과정에서 너무 오래 소요되면 쓰래드 풀 내에서도 가용할 수 있는 쓰레드가 부족하게 됩니다.
1. `clientHttpRequestFactory()` 메서드:
    - `setConnectTimeout(CONNECTION_TIMEOUT)`는 클라이언트가 서버에 접속하기 위해 기다리는 최대 시간이다. 이는 네트워크 자체가 느릴 경우 제한할 수 있는 설정입니다.
    - `setConnectionRequestTimeout(CONNECTION_REQUEST_TIMEOUT)`는 만약 지정한 커넥션 풀이 모두 사용중일 경우에, 다른 가용할 수 있는 쓰레드를 대기 하기 위한 최대 시간을 설정 합니다.
- 클라이언트와 서버가 통신이 이루어진 이후에 주의할 점은 서버에서 keep-alive 값을 내려주는 것 입니다. keep-alive를 설정하면 클라이언트와 서버와 통신할때 매번 커넥션을 맺기 위한 작업 없이 바로 데이터를 요청할 수 있습니다.
- 그런데 keep-alive의 부정적인 부분도 있습니다.
    - 연결을 계속 유지하는 것은 클라이언트와 서버의 리소스를 계속 사용하게 됩니다.
    - 동시 연결 수에 제한이 없는 경우, 연결이 동시에 점유되므로 다른 클라이언트의 연결 요청을 처리하는데 제약이 생길 수 있습니다.
    - 연결 유지를 위해 일정 시간 동안 연결을 열어두어야 하기 때문에 일부 패킷 전송이 지연될 수 있습니다.
    - 서버측에선 커넥션을 종료했는데 클라이언트에서 해당 커넥션을 종료하지 않은 상황에 해당 커넥션을 다시 이용하려고 시도하는 경우 문제가 될 수 있습니다. → half-closed connection이라 일컫음
- 따라서 클라이언트에서 자체적으로 유효시간을 해제해야 합니다.
1. `httpClient()` 메서드:
    - `evictIdleConnections(TimeValue.ofSeconds(KEEP_ALIVE_SECONDS))`는 클라이언트와 서버가 커넥션을 맺었을때, 최대 유효한 시간을 지정할 수 있습니다.
    - `evictExpiredConnections()`는 만료된 커넥션을 풀링에서 제거합니다.
    - 커넥션 풀의 keep-alive 시간 설정이 주로 서버측에서 이루어집니다. 클라이언트 측에서는 커넥션 풀을 생성하고 관리하는데 있어서 keep-alive 설정을 제어할 수 있지만, 실제로 서버와의 TCP 연결이 언제 종료될지는 서버가 결정합니다.
    - 따라서 이는  클라이언트 측에서 최소한의 방어하기 위한 설정일 뿐입니다.
- 만약, 호출하는 서버에서 keep-alive를 제공하지 않는다면 keep-alive를 사용하지 않도록 설정하는게 명확한 해결 방법일 것입니다.
    
    ```java
    HttpHeaders headers = new HttpHeaders();
    headers.set("Connection", "close");
    
    HttpEntity<String> requestEntity = new HttpEntity<>(headers);
    ```
    

→ 여기서 말한 클라이언트는 spring boot framework, 서버는 외부 서버를 의미

- `AligoSmsApiService sendMessage` 메서드의 일부이다.

<img width="754" alt="image" src="https://github.com/tukcomCD2024/DroidBlossom/assets/97604953/a5d0030c-be7a-4dc4-90e3-013aa2f8c2b2">

- `KakaoMapApiService reverseGeoCoding`  메서드의 일부이다.

<img width="752" alt="image" src="https://github.com/tukcomCD2024/DroidBlossom/assets/97604953/7497b888-ed59-4322-9d0b-064987d6e425">

- exchangeAny(Any) : 헤더세팅해서 HTTP Method로 요청보내고 ResponseEntity로 반환받음
- postForObject(POST) : post 요청을 보내고 ResponseEntity로 반환받음
- 이외의 메서드도 있다

### 참고자료

[[[Spring] 스프링에서 외부 API 호출하는 방법들](https://jie0025.tistory.com/531)](https://jie0025.tistory.com/531)

[[RestTemplate (정의, 특징, URLConnection, HttpClient, 동작원리, 사용법, connection pool 적용)](https://sjh836.tistory.com/141)](https://sjh836.tistory.com/141)

[[RestTemplate 사용시 주의사항](https://incheol-jung.gitbook.io/docs/q-and-a/spring/resttemplate)](https://incheol-jung.gitbook.io/docs/q-and-a/spring/resttemplate)

[[RestTemplate (Spring Framework 6.1.3 API)](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/client/RestTemplate.html)](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/client/RestTemplate.html)