# praticeSecurity2 스프링부트 인증·인가 (18~34강)

- 수업: https://www.slog.gg/p/14181
- 참고 코드: [jhs512/p-14181-2](https://github.com/jhs512/p-14181-2)
- 시작점: [praticeSecurity1](https://github.com/smj0617/praticeSecurity1)의 `015` 커밋 상태 (1~17강 결과)

## 실행 방법

```powershell
./gradlew bootRun
```

- Swagger UI: http://localhost:8080/swagger-ui/index.html
- H2 콘솔: http://localhost:8080/h2-console (JDBC URL `jdbc:h2:./db_dev`, 사용자 `sa`, 비밀번호 없음)

## 진행 방식

강의 하나를 "커밋 하나 = 개념 하나"로 나눠 구현합니다. 커밋 메시지는 `002: …`처럼 번호를 이어서 매기고, 제목 끝에 강의 번호를 적습니다.
코드가 없는 강의는 커밋하지 않고 짧은 메모만 남깁니다.
커밋마다 무엇을 했는지와 결과 화면을 남깁니다. API가 바뀌면 Swagger UI 응답 화면, 동작이 그대로이면 커밋 변경점을 캡처합니다(`docs/images/`).

## 18강: 로그인 전에 회원가입부터

17강까지는 글을 쓸 때 `apiKey`를 보내서 "나는 누구다"를 증명했습니다. 하지만 `apiKey`는 UUID라서 사람이 외워서 쓰기 어렵습니다. 그래서 **로그인**(username·password를 주면 apiKey를 돌려주는 기능, 20강)을 만들려고 하는데, 그 전에 회원이 스스로 가입할 수 있어야 합니다. 지금까지 회원은 `BaseInitData`가 만든 샘플 회원뿐이었습니다.

18강은 두 단계로 나눕니다. 먼저 **회원가입 API가 어떻게 동작해야 하는지 테스트로 적고**(002), 그다음 테스트가 통과하도록 구현합니다(003).

### 커밋 002: 회원가입 테스트와 빈 `ApiV1MemberController` 추가 (18강)

**변경 파일**

| 파일 | 역할 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | 회원 API 컨트롤러. 주소 `/api/v1/members`만 정해 두고 메서드는 아직 없다 |
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | 회원가입 테스트. `POST /api/v1/members`의 기대 응답을 적었다 |

이 커밋의 테스트는 **실패합니다.** 구현보다 "어떻게 동작해야 하는가"를 먼저 테스트로 정해 두고, 다음 커밋에서 그 테스트를 통과시키는 순서입니다.

#### 코드 상세 설명

> 줄 번호는 002 커밋 시점의 각 파일 기준입니다. 설명 앞의 **[숫자]** 가 그 설명이 가리키는 코드 줄입니다.

**① `ApiV1MemberController.java`**

```java
 9  @RestController
10  @RequestMapping("/api/v1/members")
11  @RequiredArgsConstructor
12  @Tag(name = "ApiV1MemberController", description = "API 회원 컨트롤러")
13  public class ApiV1MemberController {
14      private final MemberService memberService;
15  }
```

- **[9]** `@RestController`: 메서드가 돌려주는 객체를 JSON으로 바꿔 응답하는 컨트롤러입니다.
- **[10]** `@RequestMapping("/api/v1/members")`: 이 클래스의 모든 API 주소 앞에 `/api/v1/members`가 붙습니다. 글(`/api/v1/posts`)처럼 **복수형 명사**를 씁니다.
- **[11]** `@RequiredArgsConstructor`: `final` 필드를 받는 생성자를 Lombok이 만들어 주고, 스프링은 그 생성자로 `MemberService`를 넣어 줍니다.
- **[12]** `@Tag`: Swagger UI에서 API를 묶어 보여 줄 그룹 이름입니다.
- **[14]** 회원가입은 `MemberService.join`(4강에서 만든 메서드)을 쓸 것이므로 미리 주입받아 둡니다.

**② `ApiV1MemberControllerTest.java`**

```java
35                  .perform(
36                          post("/api/v1/members")
37                                  .contentType(MediaType.APPLICATION_JSON)
38                                  .content("""
39                                          {
40                                              "username": "usernew",
41                                              "password": "1234",
42                                              "nickname": "무명"
43                                          }
44                                          """.stripIndent())
45                  )
...
48          Member member = memberService.findByUsername("usernew").get();
49
50          resultActions
51                  .andExpect(handler().handlerType(ApiV1MemberController.class))
52                  .andExpect(handler().methodName("join"))
53                  .andExpect(status().isCreated())
54                  .andExpect(jsonPath("$.resultCode").value("201-1"))
55                  .andExpect(jsonPath("$.msg").value("%s님 환영합니다. 회원가입이 완료되었습니다.".formatted(member.getName())))
56                  .andExpect(jsonPath("$.data").exists())
57                  .andExpect(jsonPath("$.data.id").value(member.getId()))
58                  .andExpect(jsonPath("$.data.createDate").value(Matchers.startsWith(member.getCreateDate().toString().substring(0, 20))))
59                  .andExpect(jsonPath("$.data.modifyDate").value(Matchers.startsWith(member.getModifyDate().toString().substring(0, 20))))
60                  .andExpect(jsonPath("$.data.name").value(member.getName()));
```

- **[36~44]** `POST /api/v1/members`에 아이디·비밀번호·닉네임을 JSON 본문으로 보냅니다. 글 작성 테스트와 같은 방식입니다.
- **[48]** 요청이 끝난 뒤 DB에서 `usernew` 회원을 찾습니다. 가입이 됐다면 있어야 합니다. 응답 값과 비교할 기준으로 씁니다.
- **[51~52]** 이 요청을 처리한 것이 `ApiV1MemberController`의 `join` 메서드여야 합니다.
- **[53~54]** 새 자원(회원)을 만들었으므로 HTTP 상태는 **201 Created**, `resultCode`는 `201-1`입니다. 13강에서 맞춘 규칙대로 둘이 일치합니다.
- **[55]** 메시지에 회원 이름(닉네임)이 들어갑니다.
- **[56~60]** `data`에는 가입한 회원 정보가 담깁니다. 들어갈 항목은 `id`, `createDate`, `modifyDate`, `name` 네 개입니다. `username`, `password`, `apiKey`는 **응답에 넣지 않는다**는 뜻이기도 합니다.
- **[58~59]** 날짜는 앞 20글자만 비교합니다. JSON으로 바뀌면서 소수점 아래 자릿수가 달라질 수 있어서 초 단위까지만 맞춥니다(글 테스트와 같은 방식).

**지금 테스트를 돌리면**

```
ApiV1MemberControllerTest > 회원가입 FAILED
    java.util.NoSuchElementException at ApiV1MemberControllerTest.java:48
```

- 컨트롤러에 `join` 메서드가 없어서 요청을 처리하지 못하고, 회원이 저장되지 않습니다. 그래서 **[48]** 의 `.get()`이 빈 `Optional`에서 값을 꺼내려다 실패합니다.

**결과 화면**: 아직 API가 없어서 동작이 그대로이므로 **커밋 변경점**을 캡처했습니다.

![002 변경점](docs/images/002-diff.png)
