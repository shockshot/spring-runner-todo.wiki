# Spring Runner

## 아키텍처 패턴

- 계층화
- 포트 및 어댑터 아키텍처(hexagonal architecture)
- 클린 아키텍처
    - 내부는 고수준의 추상화와 정책, 외부는 저수준의 구체적인 세부사항으로 구성
    - 소스코드 의존성은 반드시 외부에서 내부로 향해야 함

## 확장성 있는 웹 어플리케이션 아키텍처

- Scale out과 Scale up

### 전통적인 웹 어플리케이션(multi page application)

### 단일페이지 웹 어플리케이션(single page application)

## Spring 은 외부의 환경설정 값을 가져오는 방법 3가지를 제공함

- Spring - Environment 객체에서 가져오는 방법
    - OS환경변수, JVM 시스템 프로퍼티, Spring boot를 쓸 때 application.yml 에서 가져올 수 있음
- Spring @Value 어노테이션 활용
- @ConfigurationProperties() 활용
    - [https://www.baeldung.com/spring-enable-config-properties](https://www.baeldung.com/spring-enable-config-properties)

## application 시작 시 초기값을 셋팅해 줄 수 있는 방법 3가지

- InitializingBean
- CommandLineRunner
- ApplicationRunner

## Bean validation

- HibernateValidator - 가장 많이 쓰이는 validator

번외: [https://github.com/spring-io/sagan.git](https://github.com/spring-io/sagan.git)

## ContentNagotiatingViewResolver

- Request Header의 Accept  방식에 따라 ViewResolver를 선택할 수 있게끔 만들 수 있음.

    @Configuration
    public static class ContentNegotiationCustomizer {
    
      	@Autowired
        public void configurer(ContentNegotiatingViewResolver viewResolver) {
            // TODO ContentNegotiatingViewResolver 사용자 정의
           	List<View> views = new ArrayList<>(viewResolver.getDefaultViews());
           	views.add(new CommaSeparatedValuesView());
            	
           	viewResolver.setDefaultViews(views);
        }
    }

이런 식으로 작업하게 될 경우, spring boot가 기본적으로 제공하는 viewResolver에 얹을 수 있음.

## Error 처리

spring boot - BasicErrorController, DefaultErrorAttributes

- ControllerAdvice를 통해 모든 contorller에 영향을 미치는 설정을 할 수 있음.
- ErrorMvcAutoConfiguration

        @Bean
        @ConditionalOnMissingBean(value = ErrorAttributes.class, search = SearchStrategy.CURRENT)
        public DefaultErrorAttributes errorAttributes() {
        	return new DefaultErrorAttributes(this.serverProperties.getError().isIncludeException());
        }

    Bean이 없는 경우에만 등록

- org.springframework.context.MessageSource

    ![](Untitled-1eb825ae-4a9b-450b-a115-c0e386c96bb9.png)

    `resources/messages.properties` 에서 properties를 읽어올 수 있도록 해주는 컴포넌트

        messageSource.getMessage(errorCode, new Object[0], error.getMessage(), webRequest.getLocale());

- MessageSourceResolvable 을 implement 하는 exception 을 구현하여 messageSource에 arguments를 넘겨 메세지를 획득

![](Untitled-99f3bce5-5219-4011-813a-666c80e225ba.png)

- bindingResult또한 마찬가지로 MessageSourceResolvable를 implement하고 있으므로 messageSource로 부터 메세지를 가져와서 치환시킬 수 있음.

## Decorate 패턴

원래 클래스의 기능은 그대로 이용할 수 있도록 하고, 살짝 가공(?)하는 패턴

## Controller가 return 할 때

controller가 return 하는 객체가 string 일 경우 HandlerMethodReturnValueHandler 가 string을 적절히 ModelAndView로 생성, 변환하여 반환해줌. 또는 void 일 경우, request mapping 과 동일한 view를 반환해줌. 아래 코드는 다 같은 결과

    @GetMapping("/login")
    public ModelAndView loginForm() {
        return new ModelAndView("login");
    }

    @GetMapping("/login")
    public String loginForm() {
        return "login";
    }

    @GetMapping("/login")
    public void loginForm() {
    }

## Spring MVC 에서 발생하는 exception을 handling 하기 위해 @ExceptionHandler 사용 가능

    @ExceptionHandler(UserPasswordNotMatchedException.class)
    public String handlerUserPasswordNotMatchedException(UserPasswordNotMatchedException error, Model model) {
        model.addAttribute("message", error.getMessage());
        return "login";
    }

→ controller 안에서만 작동. global 하게 작동하도록 하려면 controllerAdvisor를 사용

*Spring Session

## Controller Handler가 실행될 때 Session 정보 받기

HandlerMethodArgumentResolver

## @RolesAllowed

- Java EE 에서 제공하는 Security 관련  Annotation

## 서블릿 실행 전/후 처리를 위한 컴포넌트

- Filter - 서블릿이 요청을 받기 전 가로챔

## 핸들러 실행 전/후 처리를 위한 컴포넌트

- HandlerInterceptor
- webRequestInterceptor ← 최근에는 거의 사용 안함

request.getUserPrincipal() ← 사용자 인증 정보

request.isUserInRole() ← 사용자 권한이 있는지 확인

## MultiPartFileResolver

- ApacheCommonFileUpload ← servlet 3.0 이하에서 사용하던
- StandardMultipartResolver

        @PostMapping("/api/user/profile-picture")
        public UserProfile changeProfilePicture(MultipartFile profilePicture, UserSession userSession) {
            log.debug("profilePicture: {}", profilePicture);
            return new UserProfile(userSession.getUser());
        }

- 기본적으로 Spring에서는 Resource를 보내줄 수 있는 view resolver가 없기 때문에 @ResponseBody annotation을 통해 바이너리 데이터를 body로 보내줌

        @RolesAllowed({"ROLE_USER"})
        @RequestMapping("/user/profile-picture")
        public @ResponseBody Resource profilePicture(UserSession userSession) {
            return profilePictureStorage.load(userSession.getUser().getProfilePicture().getUri());
        }

## Server Sent Event

    @Controller
    public class StreamOnlineUserCounterController {
    
        private ConnectedClientCountBroadcaster broadcaster = new ConnectedClientCountBroadcaster();
    
        @RequestMapping("/stream/online-users-counter")
        public SseEmitter counter(HttpServletResponse response) {
            return broadcaster.subscribe();
        }
    }