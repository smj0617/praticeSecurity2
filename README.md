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

### 커밋 003: 회원가입 API 구현, 응답용 `MemberDto` 추가 (18강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/dto/MemberDto.java` | 새 파일. 회원 정보 중 응답에 내보낼 항목(`id`, `createDate`, `modifyDate`, `name`)만 담는 DTO |
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | 요청 본문 `MemberJoinReqBody`와 회원가입 메서드 `join` 추가 |

002에서 적어 둔 테스트가 이 커밋으로 **통과합니다.** 이제 누구나 `POST /api/v1/members`로 가입할 수 있습니다.

#### 코드 상세 설명

> 줄 번호는 003 커밋 시점의 각 파일 기준입니다.

**① `MemberDto.java`**

```java
 7  public record MemberDto(
 8          int id,
 9          LocalDateTime createDate,
10          LocalDateTime modifyDate,
11          String name
12  ) {
13      public MemberDto(Member member) {
14          this(
15                  member.getId(),
16                  member.getCreateDate(),
17                  member.getModifyDate(),
18                  member.getName()
19          );
20      }
21  }
```

- **[7~12]** `PostDto`와 같은 모양의 `record`입니다. 응답 JSON에는 이 네 항목만 나갑니다.
  - `Member` 엔티티를 그대로 돌려주면 `username`, `password`, `apiKey`까지 JSON에 실립니다. 특히 `apiKey`는 신분증 역할(15강)을 하므로 노출되면 다른 사람이 그 회원인 척할 수 있습니다. 그래서 **내보낼 항목만 골라 담는 DTO**를 둡니다.
- **[11]** 필드 이름은 `nickname`이 아니라 `name`입니다. `Member.getName()`(닉네임을 돌려줌)에 맞췄고, `PostDto`의 `authorName`과도 같은 값입니다.
- **[13~20]** `Member`를 받아 필요한 값만 꺼내는 생성자입니다. 컨트롤러에서 `new MemberDto(member)` 한 줄로 바꿀 수 있습니다.

**② `ApiV1MemberController.java`**

```java
26      public record MemberJoinReqBody(
27              @NotBlank
28              @Size(min = 2, max = 30)
29              String username,
...
35              String nickname
36      ) {
37      }
38
39      @PostMapping
40      @Transactional
41      public RsData<MemberDto> join(
42              @RequestBody @Valid MemberJoinReqBody reqBody
43      ) {
44          memberService.findByUsername(reqBody.username)
45                  .ifPresent(_ -> {
46                      throw new ServiceException("409-1", "이미 존재하는 아이디입니다.");
47                  });
48
49          Member member = memberService.join(
50                  reqBody.username(),
51                  reqBody.password(),
52                  reqBody.nickname()
53          );
54
55          return new RsData<>(
56                  "201-1",
57                  "%s님 환영합니다. 회원가입이 완료되었습니다.".formatted(member.getName()),
58                  new MemberDto(member)
59          );
60      }
```

- **[26~37]** 요청 본문을 받을 `record`. 글 작성의 `PostWriteReqBody`처럼 컨트롤러 안에 둡니다. 세 값 모두 비어 있으면 안 되고(`@NotBlank`) 2~30글자여야 합니다(`@Size`).
- **[39]** `@PostMapping`: 주소를 따로 적지 않았으므로 클래스 주소 그대로 `POST /api/v1/members`입니다.
- **[40]** `@Transactional`: 중복 확인(조회)과 저장을 한 트랜잭션으로 묶습니다.
- **[42]** `@RequestBody @Valid`: JSON 본문을 `MemberJoinReqBody`로 바꾸고 [27~35]의 검사를 실행합니다. 검사에 걸리면 기존 `GlobalExceptionHandler`가 400으로 응답합니다.
- **[44~47]** **아이디 중복 확인.** 같은 `username`이 이미 있으면 `ServiceException("409-1", …)`을 던집니다. 12강의 `GlobalExceptionHandler`가 이 예외를 받아 **409 Conflict**(이미 있는 자원과 충돌)로 응답합니다.
  - 14강에서 `username`에 유니크 설정을 했으므로 확인 없이 저장해도 DB가 막아 주긴 합니다. 하지만 그러면 알아보기 어려운 DB 예외(500)가 나갑니다. 미리 확인해서 **알아듣기 쉬운 메시지**로 돌려주는 것입니다.
  - `_`: 람다 매개변수(찾은 회원)를 쓰지 않을 때 이름 대신 쓰는 **이름 없는 변수**입니다(JDK 22부터).
- **[49~53]** 4강에서 만든 `MemberService.join`으로 회원을 저장합니다. `Member` 생성자가 `apiKey`도 함께 만들어 줍니다(14강).
- **[55~59]** `201-1`, 환영 메시지, `MemberDto`를 담아 돌려줍니다. 002 테스트가 기대한 응답 그대로입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (`회원가입` 포함)

**결과 화면**: Swagger UI에서 `POST /api/v1/members` 실행. 이전에는 없던 API라서 전 화면은 없습니다.

| 경우 | 본문 | 응답 |
|---|---|---|
| 새 아이디 | `{"username": "usernew", "password": "1234", "nickname": "새회원"}` | 201, `201-1`, `data`에 `id`·날짜·`name`만 있음 |
| 이미 있는 아이디 | `{"username": "user1", "password": "1234", "nickname": "중복"}` | 409, `409-1`, `이미 존재하는 아이디입니다.` |

새 아이디:

![003 회원가입 성공](docs/images/003.png)

이미 있는 아이디 (`user1`은 샘플 회원):

![003 아이디 중복](docs/images/003-duplicate.png)

## 19강: 중복 체크는 서비스의 일

### 커밋 004: `username` 중복 체크를 컨트롤러에서 `MemberService.join`으로 옮김 (19강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | `join`에서 중복 체크 코드와 쓰지 않게 된 `ServiceException` import 삭제 |
| `src/main/java/com/back/domain/member/member/service/MemberService.java` | `join` 맨 앞에 중복 체크 추가 |

동작은 그대로이고 코드 위치만 바뀌는 **리팩토링**입니다. 중복 아이디로 가입하면 여전히 409 `이미 존재하는 아이디입니다.`가 나옵니다.

**왜 옮기나**

"같은 아이디로 두 번 가입할 수 없다"는 **회원가입 자체의 규칙**입니다. 컨트롤러에 두면 API로 가입할 때만 지켜집니다. `MemberService.join`은 컨트롤러 말고도 `BaseInitData`(샘플 회원 생성)가 부르고, 나중에 다른 곳에서도 부를 수 있습니다. 규칙을 서비스에 두면 **누가 `join`을 부르든 항상 지켜집니다.** 컨트롤러는 요청을 받고 응답을 만드는 일만 맡게 됩니다.

#### 코드 상세 설명

> 줄 번호는 004 커밋 시점의 각 파일 기준입니다.

**① `MemberService.java`**

```java
20      public Member join(String username, String password, String nickname) {
21          findByUsername(username)
22                  .ifPresent(_ -> {
23                      throw new ServiceException("409-1", "이미 존재하는 아이디입니다.");
24                  });
25
26          Member member = new Member(username, password, nickname);
27
28          return memberRepository.save(member);
29      }
```

- **[21]** 같은 클래스의 `findByUsername`을 바로 부릅니다. 컨트롤러에서는 `memberService.findByUsername(reqBody.username)`이었는데, 이제 `join`이 받은 매개변수 `username`을 씁니다.
- **[22~24]** 003의 컨트롤러 코드와 같습니다. 서비스에서 던진 `ServiceException`도 컨트롤러를 거쳐 `GlobalExceptionHandler`까지 올라가므로 응답(409)은 그대로입니다.
- **[26~28]** 중복이 없을 때만 여기까지 와서 저장합니다.

**② `ApiV1MemberController.java`**

```java
40      public RsData<MemberDto> join(
41              @RequestBody @Valid MemberJoinReqBody reqBody
42      ) {
43          Member member = memberService.join(
44                  reqBody.username(),
45                  reqBody.password(),
46                  reqBody.nickname()
47          );
```

- **[43]** 중복 체크 5줄이 빠지고 바로 `memberService.join`을 부릅니다. 컨트롤러는 "본문을 받아 서비스에 넘기고, 결과를 `RsData`로 감싼다"만 남았습니다.
- 참고 코드는 `ServiceException` import를 남겨 두었지만, 쓰지 않게 되어 지웠습니다.

**테스트 결과**: `./gradlew test` 전체 통과

**결과 화면**: 동작이 그대로이므로 **커밋 변경점**을 캡처했습니다. 빨간 줄은 지운 줄, 초록 줄은 추가한 줄입니다.

![004 변경점](docs/images/004-diff.png)

## 20강: 로그인

`apiKey`는 UUID라서 외워서 쓸 수 없습니다(17강). 그래서 **로그인**을 만듭니다. 외울 수 있는 `username`과 `password`를 보내면 서버가 그 회원의 `apiKey`를 돌려주고, 이후 요청에서는 받은 `apiKey`를 씁니다. 4강의 비유로 말하면 로그인은 **신분증(`apiKey`)을 발급받는 행위**입니다.

18강처럼 테스트를 먼저 쓰고(005), 구현합니다(006).

### 커밋 005: 로그인 테스트 추가 (20강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | 로그인 테스트 `t2` 추가 |

이 커밋의 `t2`는 **실패합니다.** 다음 커밋에서 통과시킵니다.

#### 코드 상세 설명

> 줄 번호는 005 커밋 시점의 테스트 파일 기준입니다.

```java
68                          post("/api/v1/members/login")
...
71                                          {
72                                              "username": "user1",
73                                              "password": "1234"
74                                          }
...
79          Member member = memberService.findByUsername("user1").get();
80
81          resultActions
82                  .andExpect(handler().handlerType(ApiV1MemberController.class))
83                  .andExpect(handler().methodName("login"))
84                  .andExpect(status().isOk())
85                  .andExpect(jsonPath("$.resultCode").value("200-1"))
86                  .andExpect(jsonPath("$.msg").value("%s님 환영합니다.".formatted(member.getName())))
87                  .andExpect(jsonPath("$.data").exists())
88                  .andExpect(jsonPath("$.data.item").exists())
89                  .andExpect(jsonPath("$.data.item.id").value(member.getId()))
...
92                  .andExpect(jsonPath("$.data.item.name").value(member.getName()))
93                  .andExpect(jsonPath("$.data.apiKey").value(member.getApiKey()));
```

- **[68]** 주소는 `POST /api/v1/members/login`입니다. 로그인은 무언가를 조회하는 게 아니라 아이디·비밀번호를 **보내서 확인받는** 동작이고, 비밀번호가 주소창이나 로그에 남으면 안 되므로 GET이 아니라 POST 본문으로 보냅니다.
- **[71~74]** 샘플 회원 `user1`의 아이디와 비밀번호(`BaseInitData`에서 모두 `1234`)를 보냅니다.
- **[79]** 회원가입 테스트와 달리 회원을 새로 만들지 않으므로, 이미 있는 `user1`을 미리 꺼내 응답과 비교할 기준으로 씁니다.
- **[84~85]** 새로 만든 자원이 없으므로 201이 아니라 **200**, `resultCode`는 `200-1`입니다.
- **[87~92]** `data` 안이 두 칸으로 나뉩니다. `item`에는 회원가입 응답과 같은 `MemberDto`(회원 정보)가 들어갑니다.
- **[93]** `data.apiKey`에 그 회원의 `apiKey`가 들어 있어야 합니다. 로그인의 핵심 결과물입니다.
  - 003에서는 `apiKey`를 응답에 넣으면 안 된다고 했습니다. 그런데 로그인에서는 **본인이 아이디·비밀번호로 증명했으므로** 본인에게 신분증을 돌려주는 것입니다. 그래서 `MemberDto`에 섞지 않고 `item` 바깥에 따로 둡니다.

**지금 테스트를 돌리면**

```
ApiV1MemberControllerTest > 로그인 FAILED
    java.lang.AssertionError at ApiV1MemberControllerTest.java:82
    Handler type expected:<class ...ApiV1MemberController> but was:<class ...ResourceHttpRequestHandler>
```

- `/api/v1/members/login`을 처리할 메서드가 없으므로 스프링은 이 요청을 **정적 파일 요청**으로 보고 `ResourceHttpRequestHandler`에 넘깁니다. 그래서 **[82]** 의 "처리한 곳이 `ApiV1MemberController`여야 한다" 검사에서 실패합니다.
- 002의 회원가입 테스트는 [48]의 `.get()`에서 먼저 실패했지만, 이번에는 `user1`이 이미 있어서 [79]를 통과하고 [82]에서 실패합니다.

**결과 화면**: 아직 API가 없어서 동작이 그대로이므로 **커밋 변경점**을 캡처했습니다. 테스트 파일이 길어서 추가한 부분 주변만 보입니다.

![005 변경점](docs/images/005-diff.png)

### 커밋 006: 로그인 API 구현, 성공하면 `apiKey` 발급 (20강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | 요청 본문 `MemberLoginReqBody`, 응답 본문 `MemberLoginResBody`, 로그인 메서드 `login` 추가. `ServiceException` import 다시 추가 |

005의 로그인 테스트가 이 커밋으로 **통과합니다.**

#### 코드 상세 설명

> 줄 번호는 006 커밋 시점의 컨트롤러 파일 기준입니다.

```java
57      public record MemberLoginReqBody(
58              @NotBlank
59              @Size(min = 2, max = 30)
60              String username,
61              @NotBlank
62              @Size(min = 2, max = 30)
63              String password
64      ) {
65      }
66
67      public record MemberLoginResBody(
68              MemberDto item,
69              String apiKey
70      ) {
71      }
72
73      @PostMapping("/login")
74      @Transactional(readOnly = true)
75      public RsData<MemberLoginResBody> login(
76              @RequestBody @Valid MemberLoginReqBody reqBody
77      ) {
78          Member member = memberService.findByUsername(reqBody.username())
79                  .orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 아이디입니다."));
80
81          if (!member.getPassword().equals(reqBody.password()))
82              throw new ServiceException("401-2", "비밀번호가 일치하지 않습니다.");
83
84          return new RsData<>(
85                  "200-1",
86                  "%s님 환영합니다.".formatted(member.getName()),
87                  new MemberLoginResBody(
88                          new MemberDto(member),
89                          member.getApiKey()
90                  )
91          );
92      }
```

- **[57~65]** 로그인 요청 본문. 회원가입 본문에서 `nickname`만 빠진 모양입니다.
- **[67~71]** 로그인 **응답** 본문. 005 테스트의 `data.item`, `data.apiKey`가 바로 이 두 필드입니다. `RsData`의 `data` 자리에 이 객체가 들어가서 `{"item": {...}, "apiKey": "..."}`가 됩니다.
  - 지금까지 요청 본문만 `record`로 만들었는데, 응답에도 이렇게 **이 API 전용 모양**을 만들 수 있습니다. 회원 정보(`MemberDto`)와 신분증(`apiKey`)을 나란히 담기 위해서입니다.
- **[73]** `@PostMapping("/login")`: 클래스 주소와 합쳐 `POST /api/v1/members/login`입니다.
- **[74]** `@Transactional(readOnly = true)`: 로그인은 조회만 하고 DB를 바꾸지 않으므로 읽기 전용 트랜잭션입니다. 글 조회 API와 같습니다.
- **[78~79]** 아이디로 회원을 찾고, 없으면 `401-1`을 던집니다.
  - `orElseThrow`: `Optional`에 값이 있으면 꺼내고, 없으면 주어진 예외를 던집니다. 015에서 `apiKey`로 회원을 찾을 때와 같은 방식입니다.
- **[81~82]** 비밀번호가 다르면 `401-2`를 던집니다. 10강에서 글 작성 시 비밀번호를 비교했던 것과 같은 방식이고, 비밀번호는 아직 평문으로 저장되어 있으므로 `equals`로 비교합니다.
- **[79, 82]** **401 Unauthorized**는 "누구인지 확인(인증)하지 못했다"는 뜻입니다. 아이디가 없든 비밀번호가 틀리든 **신원 확인 실패**이므로 둘 다 401이고, `-1`, `-2`로 원인을 구분합니다.
- **[84~91]** 확인을 통과하면 `200-1`, 환영 메시지와 함께 회원 정보와 **`apiKey`** 를 돌려줍니다. 클라이언트는 이 `apiKey`를 저장해 두었다가 글을 쓸 때 보냅니다(15강).

**테스트 결과**: `./gradlew test` 전체 통과 (`로그인` 포함)

**결과 화면**: Swagger UI에서 `POST /api/v1/members/login` 실행. 이전에는 없던 API라서 전 화면은 없습니다.

| 경우 | 본문 | 응답 |
|---|---|---|
| 성공 | `{"username": "user1", "password": "1234"}` | 200, `200-1`, `data.item`에 회원 정보, `data.apiKey`에 apiKey |
| 없는 아이디 | `{"username": "nouser", "password": "1234"}` | 401, `401-1`, `존재하지 않는 아이디입니다.` |
| 틀린 비밀번호 | `{"username": "user1", "password": "wrong"}` | 401, `401-2`, `비밀번호가 일치하지 않습니다.` |

성공:

![006 로그인 성공](docs/images/006.png)

없는 아이디:

![006 없는 아이디](docs/images/006-no-user.png)

틀린 비밀번호:

![006 틀린 비밀번호](docs/images/006-wrong-password.png)

## 21·22강: Postman 콜렉션 변수 `apiKey` (커밋 없음)

- **21강**: Postman에서 모든 요청에 `?apiKey={{apiKey}}`를 붙이고, 콜렉션 변수 `apiKey`를 만들어 함께 씁니다. 다른 회원으로 바꾸려면 로그인 응답의 `apiKey`를 변수에 직접 붙여 넣어야 합니다.
- **22강**: `로그인` 요청의 Post Response Script에서 응답 코드가 200이면 `data.apiKey`를 꺼내 `pm.collectionVariables.set("apiKey", apiKey)`로 저장합니다. 로그인만 하면 이후 요청의 `apiKey`가 자동으로 바뀝니다.
- 서버 코드는 바뀌지 않습니다. 006의 로그인 응답이 `data.apiKey`에 값을 담아 주기 때문에 이런 자동화가 가능합니다.

## 23강: 인증 정보는 `Authorization` 헤더에

HTTP 헤더는 요청에 붙는 **키-값 쌍의 모음**(일종의 해시맵)입니다. `Content-Type: application/json`처럼 본문 이외의 정보를 담고, 인증 정보는 관례상 **`Authorization`** 키에 담습니다. 값 앞에는 보통 `Bearer `를 붙입니다.

- **Bearer**는 "소지자"라는 뜻입니다. 현금처럼, 이 값을 **가지고 있는 사람이면 누구든** 그 권한을 쓸 수 있다는 의미입니다. 그래서 `apiKey`가 새어 나가면 안 됩니다.
- 지금까지는 `apiKey`를 `?apiKey=...` 쿼리 파라미터로 보냈습니다. 주소에 들어간 값은 브라우저 기록, 서버 접속 로그 등 여러 곳에 남습니다. 헤더로 옮기면 그런 노출이 줄고, 인증 정보와 일반 파라미터가 구분됩니다.

### 커밋 007: 글 작성 시 `apiKey`를 `Authorization` 헤더(`Bearer`)로 받음 (23강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/post/post/controller/ApiV1PostController.java` | `write`가 쿼리 파라미터 `apiKey` 대신 `Authorization` 헤더를 받고, `Bearer `를 떼어 `apiKey`를 얻음 |
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | 글 작성 테스트(`t1`, `t7`, `t8`, `t9`)가 `Authorization: Bearer {apiKey}` 헤더를 보내도록 변경 |

#### 코드 상세 설명

> 줄 번호는 007 커밋 시점의 각 파일 기준입니다.

**① `ApiV1PostController.java`**

```java
82      public RsData<PostDto> write(
83              @RequestBody @Valid PostWriteReqBody reqBody,
84              @NotBlank @Size(min = 30, max = 50) @RequestHeader("Authorization") String authorization
85      ) {
86          String apiKey = authorization.replace("Bearer ", "");
87          Member actor = memberService.findByApiKey(apiKey).orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 apiKey 입니다."));
```

- **[84]** `@RequestHeader("Authorization")`: 요청 **헤더**에서 `Authorization` 값을 꺼내 매개변수에 넣습니다. 이전에는 어노테이션이 없어서 쿼리 파라미터 `apiKey`에서 값을 찾았습니다.
  - 기본값이 `required = true`라서 헤더가 없으면 메서드가 실행되기 전에 `MissingRequestHeaderException`이 납니다(25강에서 처리).
  - `@Size(min = 30, max = 50)`은 그대로입니다. `"Bearer "`(7글자) + UUID(36글자) = 43글자라서 범위 안에 들어갑니다.
- **[86]** 헤더 값 `Bearer 8edc5064-...`에서 앞의 `Bearer `를 지워 순수한 `apiKey`만 남깁니다.
- **[87]** 이후는 15강과 같습니다. `apiKey`로 회원을 찾고, 없으면 `401-1`입니다.

**② `ApiV1PostControllerTest.java`**

```java
46                          post("/api/v1/posts")
47                                  .header("Authorization", "Bearer " + actorApiKey)
...
77      void t7() throws Exception {
78          Member actor = memberService.findByUsername("user1").get();
79          String actorApiKey = actor.getApiKey();
...
84                                  .header("Authorization", "Bearer " + actorApiKey)
```

- **[46~47]** `t1`: 주소의 `?apiKey=`를 지우고 `.header(...)`로 같은 값을 헤더에 담습니다.
- **[78~79, 84]** `t7`(제목 없음), `t8`(내용 없음), `t9`(잘못된 JSON)도 `user1`의 `apiKey`를 헤더로 보내게 했습니다.
  - 이 세 테스트는 헤더 없이도 통과하긴 합니다. 스프링은 매개변수를 **앞에서부터** 처리하는데, 첫 번째인 `reqBody`의 검사(또는 JSON 읽기)에서 먼저 실패해 400이 나기 때문입니다.
  - 그래도 헤더를 넣는 이유는 테스트가 **"로그인한 사람이 제목 없이 글을 쓰면"** 이라는 실제 상황을 그대로 표현하게 하려는 것입니다. 매개변수 순서가 바뀌어도 테스트가 흔들리지 않습니다.

**테스트 결과**: `./gradlew test` 전체 통과

**결과 화면**: 성공 응답은 Swagger UI로 찍을 수 없어서 **커밋 변경점**을 캡처했습니다.

![007 변경점](docs/images/007-diff.png)

**Swagger UI로는 `Authorization` 헤더를 보낼 수 없습니다**

Swagger UI에 `Authorization` 입력 칸은 생기지만, 값을 넣고 실행해도 그 헤더는 전송되지 않습니다. OpenAPI 명세상 이름이 `Authorization`인 헤더 파라미터는 무시하기로 되어 있기 때문입니다. 화면의 Curl에 `-H 'Authorization: ...'`이 없고, 서버는 `MissingRequestHeaderException`으로 400을 돌려줍니다. Postman에서는 24강처럼 `Authorization` 탭으로 보냅니다.

![007 Swagger에서 헤더 미전송](docs/images/007-swagger-no-header.png)

## 24강: Postman은 `Authorization` 탭에서 설정 (커밋 없음)

- `Headers` 탭에 직접 적었던 `Authorization` 값을 지우고, `Authorization` 탭에서 `Bearer Token`을 고른 뒤 `Token` 칸에 `{{apiKey}}`를 넣습니다.
- Postman이 `Authorization: Bearer {apiKey}` 헤더를 알아서 만들어 줍니다. `Bearer `를 직접 붙이지 않아도 됩니다.

## 25강: `Authorization` 헤더가 없을 때의 응답 정리

### 커밋 008: `MissingRequestHeaderException`을 400 응답으로 처리 (25강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/globalExceptionHandler/GlobalExceptionHandler.java` | `MissingRequestHeaderException` 처리 메서드 추가 |

007부터 글 작성은 `Authorization` 헤더가 **필수**입니다. 헤더 없이 요청하면 스프링이 컨트롤러 메서드를 부르기도 전에 `MissingRequestHeaderException`을 던지는데, 처리기가 없어서 스프링 기본 오류 응답(`timestamp`, `status`, `error`, 긴 `trace`)이 그대로 나갔습니다. 다른 오류처럼 `RsData` 모양(`resultCode`, `msg`)으로 맞춥니다.

#### 코드 상세 설명

> 줄 번호는 008 커밋 시점의 파일 기준입니다.

```java
93      @ExceptionHandler(MissingRequestHeaderException.class)
94      public ResponseEntity<RsData<Void>> handle(MissingRequestHeaderException ex) {
95          return new ResponseEntity<>(
96                  new RsData<>(
97                          "400-1",
98                          "%s-%s-%s".formatted(
99                                  ex.getHeaderName(),
100                                 "NotBlank",
101                                 ex.getLocalizedMessage()
102                         )
103                 ),
104                 BAD_REQUEST
105         );
106     }
```

- **[93]** `@ExceptionHandler(MissingRequestHeaderException.class)`: 필수 헤더(`@RequestHeader`)가 없을 때 나는 예외를 여기서 받습니다. 9강의 `ConstraintViolationException` 처리처럼 `GlobalExceptionHandler`에 메서드를 하나 더 두는 방식입니다.
- **[97]** 요청이 잘못된 것이므로 다른 입력 오류와 같은 `400-1`입니다.
- **[98~102]** 메시지를 `필드-검사이름-설명` 모양으로 만듭니다. 제목이 비었을 때의 `title-NotBlank-must not be blank`와 같은 형식입니다.
  - **[99]** `getHeaderName()`: 빠진 헤더 이름, 여기서는 `Authorization`.
  - **[100]** `"NotBlank"`: 헤더가 아예 없는 것은 "비어 있으면 안 된다" 검사에 걸린 것과 같다고 보고 이름을 직접 적었습니다. 실제 `@NotBlank` 검사는 헤더가 있어야 실행되므로, 여기서는 그 형식만 빌립니다.
  - **[101]** `getLocalizedMessage()`: 스프링이 만든 설명 `Required request header 'Authorization' for method parameter type String is not present`.
- **[104]** HTTP 상태도 400입니다.

**테스트 결과**: `./gradlew test` 전체 통과

**결과 화면**: Swagger UI에서 `POST /api/v1/posts` 실행. 007에서 본 것처럼 Swagger UI는 `Authorization` 헤더를 보내지 않으므로, 이 화면이 그대로 **헤더가 없는 요청**의 결과입니다.

| 전 (007) | 후 (008) |
|---|---|
| 스프링 기본 오류. `status: 400`, `error: Bad Request`, 긴 `trace` | `resultCode: 400-1`, `msg: Authorization-NotBlank-Required request header 'Authorization' ... is not present` |

전:

![008 전](docs/images/007-swagger-no-header.png)

후:

![008 후](docs/images/008.png)

## 26강: Postman 인증 정보 상속 (커밋 없음)

- 요청의 `Authorization` 탭을 `Inherit auth from parent`로 두면 폴더의 설정을, 폴더는 콜렉션의 설정을 물려받습니다.
- 콜렉션에 `Bearer Token` `{{apiKey}}`를 한 번만 설정하면 모든 요청에 적용됩니다. 우선순위는 요청 > 폴더 > 콜렉션입니다.

## 27강: 글 수정에 인증과 인가(권한 체크)

| 용어 | 질문 | 실패하면 |
|---|---|---|
| 인증 (Authentication) | 요청한 사람이 **누구인가?** (`apiKey`로 회원 찾기) | 401 Unauthorized |
| 인가 (Authorization) | 그 사람이 이 일을 **해도 되는가?** (본인 글인가) | 403 Forbidden |

지금까지 글 수정은 누구나, 인증 없이도 할 수 있었습니다. 27강에서는 글 수정에도 `Authorization` 헤더를 받아 **인증**하고, 요청자가 글 작성자일 때만 수정하게 하는 **인가**를 처음 넣습니다.

참고 코드는 이 작업과 `BaseEntity.equals` 수정을 한 커밋에 담았습니다. 여기서는 둘로 나눴습니다. 먼저 권한 체크를 넣으면 **작성자 본인도 403을 받는** 문제가 생기는 것을 확인하고(009), `equals`를 고쳐 해결합니다(010).

### 커밋 009: 글 수정 시 `Authorization` 헤더로 인증하고 작성자인지 권한 체크 (27강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/post/post/controller/ApiV1PostController.java` | `modify`가 `Authorization` 헤더를 받아 요청자(`actor`)를 찾고, 글 작성자가 아니면 `403-1` |
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | 글 수정 테스트(`t2`)가 1번 글 작성자의 `apiKey`를 헤더로 보냄 |

이 커밋의 `t2`는 **실패합니다.** 원인은 아래에서 설명하고, 다음 커밋에서 고칩니다.

#### 코드 상세 설명

> 줄 번호는 009 커밋 시점의 각 파일 기준입니다.

**① `ApiV1PostController.java`**

```java
112      public RsData<Void> modify(
113              @PathVariable int id,
114              @RequestBody @Valid PostModifyReqBody reqBody,
115              @NotBlank @Size(min = 30, max = 50) @RequestHeader("Authorization") String authorization
116      ) {
117          String apiKey = authorization.replace("Bearer ", "");
118          Member actor = memberService.findByApiKey(apiKey).orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 apiKey 입니다."));
119
120          Post post = postService.findById(id).get();
121
122          if (!actor.equals(post.getAuthor()))
123              throw new ServiceException("403-1", "글 수정 권한이 없습니다.");
124
125          postService.modify(post, reqBody.title, reqBody.content);
```

- **[115~118]** **인증.** 글 작성(007)과 똑같이 `Authorization` 헤더에서 `apiKey`를 꺼내 요청자 `actor`를 찾습니다. 없는 `apiKey`면 `401-1`.
- **[122~123]** **인가.** 요청자와 글 작성자가 같은 회원이 아니면 `403-1`을 던집니다.
  - **403 Forbidden**은 "누구인지는 알지만, 이 일을 할 권한이 없다"는 뜻입니다. 누구인지조차 모를 때 쓰는 401과 구분합니다.
  - 회원이 같은지는 `equals`로 비교합니다. `BaseEntity.equals`가 **id**를 비교하도록 되어 있어서, 같은 id면 같은 회원으로 봅니다.

**② 테스트 `t2`**

```java
171          Post post = postService.findById(id).get();
172          Member actor = post.getAuthor();
173          String actorApiKey = actor.getApiKey();
...
178                                  .header("Authorization", "Bearer " + actorApiKey)
```

- **[171~173]** 1번 글을 꺼내 그 **작성자의 `apiKey`** 를 얻습니다. 작성자 본인이 수정하는 상황입니다.
- **[178]** 그 `apiKey`를 헤더로 보냅니다. 기대 결과는 200입니다.

**지금 테스트를 돌리면**

```
ApiV1PostControllerTest > 글 수정 FAILED
    java.lang.AssertionError: Status expected:<200> but was:<403>
```

작성자 본인인데 **403**이 나옵니다. [122]의 `equals`가 false를 돌려주기 때문입니다.

**왜 `equals`가 false일까: Hibernate 프록시**

`Post.author`는 `@ManyToOne(fetch = LAZY)`입니다. 지연 로딩이라서 글을 꺼낼 때 작성자를 바로 조회하지 않고, `Member`를 상속한 **대리 객체(프록시)** 를 대신 넣어 둡니다. 프록시는 메서드가 처음 호출될 때 DB에서 진짜 `Member`를 읽어 오고, 이후 모든 메서드 호출을 그 진짜 객체에게 **넘깁니다.**

`actor`와 `post.getAuthor()`의 클래스를 출력해 보면 이렇습니다(확인용으로 잠깐 넣었다가 뺀 코드).

```
actor=Member$HibernateProxy  author=Member$HibernateProxy  same=true
```

- 테스트가 [172]에서 먼저 작성자 프록시를 만들었고, 같은 트랜잭션 안의 컨트롤러에서도 같은 회원은 **그 프록시 하나**를 같이 씁니다. 그래서 둘은 같은 객체입니다(`same=true`).
- 그런데 `actor.equals(...)`를 부르면, 프록시는 그 호출을 **진짜 `Member`에게 넘깁니다.** 그래서 `BaseEntity.equals` 안에서는:
  - `this` = 진짜 `Member`, `o` = 프록시 → `o == this`가 **false**
  - `getClass()` = `Member`, `o.getClass()` = `Member$HibernateProxy` → **다른 클래스**라서 false

즉 지금의 `equals`는 **프록시를 상대로는 항상 false**입니다. 다음 커밋에서 고칩니다.

**결과 화면**: Swagger UI로는 `Authorization` 헤더를 보낼 수 없으므로(007 참고) **커밋 변경점**을 캡처했습니다.

![009 변경점](docs/images/009-diff.png)

### 커밋 010: `BaseEntity.equals`가 Hibernate 프록시에서도 id로 비교하도록 수정 (27강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/jpa/entity/BaseEntity.java` | `equals`는 `getClass()` 비교 대신 `instanceof`, 필드 `id` 대신 `getId()`. `hashCode`도 `getId()` |

009에서 실패하던 글 수정 테스트(`t2`)가 이 커밋으로 **통과합니다.** 작성자 본인은 수정할 수 있고, 다른 회원은 403을 받습니다.

#### 코드 상세 설명

> 줄 번호는 010 커밋 시점의 파일 기준입니다.

```java
31      @Override
32      public boolean equals(Object o) {
33          if (o == this) return true;
34          if (!(o instanceof BaseEntity that)) return false;
35          return getId() == that.getId();
36      }
37
38      @Override
39      public int hashCode() {
40          return Objects.hashCode(getId());
41      }
```

009에서 본 것처럼 `equals` 안에서 `this`는 진짜 `Member`, `o`는 프록시였습니다. 두 줄을 고쳐 이 경우에도 true가 나오게 합니다.

- **[34]** `getClass() != o.getClass()` → `o instanceof BaseEntity that`
  - 프록시 클래스 `Member$HibernateProxy`는 `Member`를 **상속**하므로 `instanceof BaseEntity`가 true입니다. 정확히 같은 클래스인지 묻던 `getClass()` 비교와 달리, 프록시도 통과합니다.
  - `o instanceof BaseEntity that`은 검사와 형변환을 한 번에 하는 문법(패턴 매칭)입니다. 이전의 `BaseEntity that = (BaseEntity) o;` 줄이 필요 없습니다. `null`이면 `instanceof`가 false라서 `o == null` 검사도 함께 처리됩니다.
- **[35]** `id == that.id` → `getId() == that.getId()`
  - `that`이 프록시일 때 필드 `that.id`를 직접 읽으면 **프록시 객체 자신의 필드**를 읽게 됩니다. 프록시는 껍데기라서 그 필드가 채워져 있지 않고 기본값 `0`입니다. 그래서 진짜 id(예: 3)와 비교하면 false입니다.
  - `getId()`는 메서드라서 프록시가 가로채 올바른 id를 돌려줍니다. 프록시를 다룰 때는 **필드 대신 getter**를 써야 합니다.
- **[40]** `hashCode`도 `getId()`를 씁니다. `equals`가 true인 두 객체는 `hashCode`도 같아야 한다는 규칙이 있으므로(`HashSet`, `HashMap`이 이 규칙에 기대어 동작) 같은 기준으로 맞춥니다.

**주의할 점**: `instanceof BaseEntity`로 비교하므로, 이론상 **id가 같은 `Member`와 `Post`도 같다고 판단**합니다. 지금 코드에서는 같은 종류끼리만 비교하므로 문제가 없습니다. 더 엄격하게 하려면 `Hibernate.getClass(o)`로 프록시를 벗긴 실제 클래스까지 비교할 수 있습니다. 여기서는 참고 코드를 그대로 따랐습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (`글 수정` 포함)

**결과 화면**: API 응답은 009에서 의도한 그대로이고 Swagger UI로는 `Authorization` 헤더를 보낼 수 없으므로, **커밋 변경점**을 캡처했습니다.

![010 변경점](docs/images/010-diff.png)

## 28강: 글 삭제에도 인증과 인가

### 커밋 011: 글 삭제 시 `Authorization` 헤더로 인증하고 작성자인지 권한 체크 (28강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/post/post/controller/ApiV1PostController.java` | `delete`가 `Authorization` 헤더로 요청자를 찾고, 글 작성자가 아니면 `403-1` |
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | 글 삭제 테스트(`t3`)가 1번 글 작성자의 `apiKey`를 헤더로 보냄 |

27강의 글 수정과 **같은 방식**을 글 삭제에 적용합니다. 010에서 `equals`를 고쳐 두었으므로 이번에는 처음부터 테스트가 통과합니다.

#### 코드 상세 설명

> 줄 번호는 011 커밋 시점의 각 파일 기준입니다.

**① `ApiV1PostController.java`**

```java
57      public RsData<Void> delete(
58              @PathVariable int id,
59              @NotBlank @Size(min = 30, max = 50) @RequestHeader("Authorization") String authorization
60      ) {
61          String apiKey = authorization.replace("Bearer ", "");
62          Member actor = memberService.findByApiKey(apiKey).orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 apiKey 입니다."));
63
64          Post post = postService.findById(id).get();
65
66          if (!actor.equals(post.getAuthor()))
67              throw new ServiceException("403-1", "글 삭제 권한이 없습니다.");
68
69          postService.delete(post);
```

- **[57~60]** 매개변수가 하나뿐이라 한 줄이던 선언을 여러 줄로 펼치고 `Authorization` 헤더를 추가했습니다.
- **[61~62]** **인증.** 글 작성·수정과 같은 코드입니다.
- **[66~67]** **인가.** 작성자가 아니면 `403-1`. 삭제 전에 확인하므로 남의 글은 지워지지 않습니다.
  - 참고 코드는 이 메시지를 `"글 수정 권한이 없습니다."`로 적었는데, 수정 메서드에서 복사하다 남은 것으로 보여 **`"글 삭제 권한이 없습니다."`** 로 고쳤습니다.
- 인증 코드([61~62])가 이제 **작성·수정·삭제 세 곳에 똑같이** 들어 있습니다. 이 중복은 31강부터 `Rq` 클래스로 모읍니다.

**② 테스트 `t3`**

```java
201          Post post = postService.findById(id).get();
202          Member actor = post.getAuthor();
203          String actorApiKey = actor.getApiKey();
...
208                                  .header("Authorization", "Bearer " + actorApiKey)
```

- **[201~203, 208]** 글 수정 테스트(`t2`)와 같습니다. 1번 글 작성자 본인이 삭제를 요청합니다.

**테스트 결과**: `./gradlew test` 전체 통과

**결과 화면**: Swagger UI로는 `Authorization` 헤더를 보낼 수 없으므로(007 참고) **커밋 변경점**을 캡처했습니다.

![011 변경점](docs/images/011-diff.png)

## 29강: 댓글 작성자도 인증된 회원으로

### 커밋 012: 댓글 작성 시 `user1` 고정 대신 `Authorization` 헤더로 인증한 회원을 작성자로 (29강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/post/postComment/controller/ApiV1PostCommentController.java` | `write`가 `Authorization` 헤더로 요청자를 찾아 작성자로 사용. `ServiceException` import 추가 |
| `src/test/java/com/back/domain/post/postComment/controller/ApiV1PostCommentControllerTest.java` | `MemberService` 주입, 댓글 작성 테스트(`t5`)가 `user1`의 `apiKey`를 헤더로 보냄 |

5강에서 댓글 작성자를 **임시로 `user1`에 고정**해 두었습니다(`// 임시로 작성자를 user1로 지정`). 글 작성은 9강 이후 요청자를 작성자로 쓰도록 바뀌었지만 댓글은 그대로였습니다. 이제 댓글도 글 작성(007)과 같은 방식으로 **인증된 회원**을 작성자로 씁니다.

#### 코드 상세 설명

> 줄 번호는 012 커밋 시점의 각 파일 기준입니다.

**① `ApiV1PostCommentController.java`**

```java
113      public RsData<PostCommentDto> write(
114              @PathVariable int postId,
115              @Valid @RequestBody PostCommentWriteReqBody reqBody,
116              @NotBlank @Size(min = 30, max = 50) @RequestHeader("Authorization") String authorization
117      ) {
118          String apiKey = authorization.replace("Bearer ", "");
119          Member actor = memberService.findByApiKey(apiKey).orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 apiKey 입니다."));
120
121          Post post = postService.findById(postId).get();
122
123          PostComment postComment = postService.writeComment(actor, post, reqBody.content);
```

- **[116]** 글 작성과 같이 `Authorization` 헤더를 받습니다.
- **[118~119]** **인증.** `findByUsername("user1")` 대신 헤더의 `apiKey`로 회원을 찾습니다. 없으면 `401-1`.
- **[123]** 찾은 `actor`가 댓글 작성자가 됩니다. 이 줄은 그대로이고, `actor`가 누구냐만 바뀌었습니다.
- 댓글 작성은 **아무 로그인 회원이나** 할 수 있으므로 인가(권한 체크)는 없습니다. 남의 글에도 댓글은 달 수 있어야 하니까요. 인가는 다음 강의의 댓글 수정·삭제에서 넣습니다.
- 참고로 이 컨트롤러에는 `@Validated`가 없어서, [116]의 `@NotBlank @Size`는 실제로 검사되지 않습니다(9강에서 본 것처럼 매개변수 검사는 클래스에 `@Validated`가 있어야 동작). 헤더가 아예 없으면 008의 `MissingRequestHeaderException` 처리로 400이 나가고, 값이 틀리면 [119]에서 401이 나갑니다. 참고 코드를 그대로 따랐습니다.

**② `ApiV1PostCommentControllerTest.java`**

```java
35      @Autowired
36      private MemberService memberService;
...
150          Member actor = memberService.findByUsername("user1").get();
151          String actorApiKey = actor.getApiKey();
...
156                                  .header("Authorization", "Bearer " + actorApiKey)
```

- **[35~36]** 테스트에서 회원을 찾기 위해 `MemberService`를 주입받습니다.
- **[150~151, 156]** `user1`의 `apiKey`를 헤더로 보냅니다. 이전과 같은 `user1`이 작성자가 되지만, 이제는 **코드에 고정된 값이 아니라 요청이 증명한 회원**입니다.

**테스트 결과**: `./gradlew test` 전체 통과

**결과 화면**: Swagger UI로는 `Authorization` 헤더를 보낼 수 없으므로(007 참고) **커밋 변경점**을 캡처했습니다.

![012 변경점](docs/images/012-diff.png)

## 30강: 댓글 수정·삭제에도 인증과 인가

### 커밋 013: 댓글 수정·삭제 시 `Authorization` 헤더로 인증하고 작성자인지 권한 체크 (30강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/post/postComment/controller/ApiV1PostCommentController.java` | `delete`, `modify`가 `Authorization` 헤더로 요청자를 찾고, 댓글 작성자가 아니면 `403-1` |
| `src/test/java/com/back/domain/post/postComment/controller/ApiV1PostCommentControllerTest.java` | 댓글 삭제(`t3`)·수정(`t4`) 테스트가 1번 댓글 작성자의 `apiKey`를 헤더로 보냄 |

글 수정·삭제(27·28강)와 **같은 방식**을 댓글 수정·삭제에 적용합니다. 두 메서드에 똑같은 변경이라 새로 배울 개념이 없어서 커밋 하나로 묶었습니다.

#### 코드 상세 설명

> 줄 번호는 013 커밋 시점의 각 파일 기준입니다.

**① `ApiV1PostCommentController.java` 삭제**

```java
60      public RsData<Void> delete(
61              @PathVariable int postId,
62              @PathVariable int id,
63              @NotBlank @Size(min = 30, max = 50) @RequestHeader("Authorization") String authorization
64      ) {
65          String apiKey = authorization.replace("Bearer ", "");
66          Member actor = memberService.findByApiKey(apiKey).orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 apiKey 입니다."));
67
68          Post post = postService.findById(postId).get();
69          PostComment postComment = post.findCommentById(id).get();
70
71          if (!actor.equals(postComment.getAuthor()))
72              throw new ServiceException("403-1", "댓글 삭제 권한이 없습니다.");
```

- **[63~66]** **인증.** 지금까지와 같은 코드입니다.
- **[71~72]** **인가.** 이번에는 글이 아니라 **댓글**의 작성자(`postComment.getAuthor()`)와 비교합니다. 글 작성자라도 남이 단 댓글은 지울 수 없습니다.
  - `PostComment.author`도 `LAZY`라 프록시일 수 있지만, 010에서 `equals`를 고쳐 두었으므로 그대로 비교할 수 있습니다.

**② `ApiV1PostCommentController.java` 수정**

```java
97              @NotBlank @Size(min = 30, max = 50) @RequestHeader("Authorization") String authorization
...
100         Member actor = memberService.findByApiKey(apiKey).orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 apiKey 입니다."));
...
105         if (!actor.equals(postComment.getAuthor()))
106             throw new ServiceException("403-1", "댓글 수정 권한이 없습니다.");
```

- **[97~106]** 삭제와 같은 구조이고 메시지만 `댓글 수정 권한이 없습니다.`입니다.

**③ 테스트 `t3`(삭제), `t4`(수정)**

```java
106          Post post = postService.findById(postId).get();
107          PostComment postComment = post.findCommentById(id).get();
108          Member actor = postComment.getAuthor();
109          String actorApiKey = actor.getApiKey();
...
114                                  .header("Authorization", "Bearer " + actorApiKey)
```

- **[106~109, 114]** 1번 글의 1번 댓글을 꺼내 **그 댓글 작성자의 `apiKey`** 로 요청합니다. `t4`도 132~135, 140줄에 같은 코드가 있습니다.

**인증 코드 중복**

이제 같은 인증 코드(`authorization.replace(...)`, `findByApiKey(...)`)가 **글 컨트롤러에 3번, 댓글 컨트롤러에 3번** 있습니다. 31강부터 이 중복을 `Rq` 클래스로 모읍니다.

**테스트 결과**: `./gradlew test` 전체 통과

**결과 화면**: Swagger UI로는 `Authorization` 헤더를 보낼 수 없으므로(007 참고) **커밋 변경점**을 캡처했습니다.

![013 변경점](docs/images/013-diff.png)

## 31강: 요청마다 새로 생기는 빈 `Rq`

인증 코드가 컨트롤러 여기저기에 중복되어 있습니다(013 참고). 이런 **컨트롤러들이 공통으로 쓰는 기능**을 한곳에 모을 클래스 `Rq`(Request의 줄임)를 만듭니다. 이번 커밋은 빈 껍데기만 만들고, 이 빈이 **요청마다 새로 생기는지** 확인하는 데까지입니다.

**빈 스코프**: 스프링이 빈 객체를 언제 만들고 언제 버리는지를 정하는 범위입니다.

| 스코프 | 객체가 생기는 단위 | 예 |
|---|---|---|
| Singleton (기본값) | 앱 전체에 하나. 앱이 뜰 때 생기고 끝날 때 사라짐 | `MemberService`, `PostService`, 컨트롤러 |
| Request | **HTTP 요청마다 하나.** 요청이 시작되면 생기고 응답하면 사라짐 | `Rq` |
| Session | 로그인 세션마다 하나 | |
| Prototype | 빈을 달라고 할 때마다 새로 | |

"지금 요청한 사람이 누구인가"는 **요청마다 다른 값**입니다. 싱글톤 객체 필드에 담으면 동시에 들어온 다른 요청과 섞이므로, 요청마다 따로 생기는 Request 스코프가 알맞습니다.

### 커밋 014: 요청마다 새로 생기는 `Rq` 빈(`@RequestScope`) 추가 (31강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | 새 파일. `@Component` + `@RequestScope` 빈. 아직 `getActor()`는 `null`을 돌려줌 |
| `src/main/java/com/back/domain/post/post/controller/ApiV1PostController.java` | `Rq`를 주입받고, 다건 조회에서 `memberService`와 `rq`를 콘솔에 출력(확인용) |

#### 코드 상세 설명

> 줄 번호는 014 커밋 시점의 각 파일 기준입니다.

**① `Rq.java`**

```java
 7  @Component
 8  @RequestScope
 9  public class Rq {
10      public Member getActor() {
11          return null;
12      }
13  }
```

- **[7]** `@Component`: 스프링 빈으로 등록합니다. `@Service`와 같은 기능인데, 서비스 계층이 아니라 공통 도구라서 일반 이름을 씁니다. 위치도 `domain`이 아니라 `global`입니다.
- **[8]** `@RequestScope`: 이 빈은 **HTTP 요청마다 새로 만들어집니다.** 이게 없으면 다른 빈처럼 싱글톤입니다.
- **[10~12]** 나중에 "현재 요청한 회원(actor)"을 돌려줄 메서드의 자리입니다. 지금은 `null`이고, 33강에서 `Authorization` 헤더를 읽어 회원을 찾는 코드로 채웁니다.

**② `ApiV1PostController.java`**

```java
29      private final PostService postService;
30      private final MemberService memberService;
31      private final Rq rq;
...
39          System.out.println("memberService : " + memberService);
40          System.out.println("rq1 : " + rq);
```

- **[31]** 다른 서비스처럼 `final` 필드로 주입받습니다.
- **[39~40]** 객체를 문자열로 바꾸면 `클래스이름@해시코드`가 나옵니다. 해시코드가 같으면 같은 객체, 다르면 다른 객체입니다. 확인용 코드입니다.

**실제 실행 결과** (앱을 띄우고 `GET /api/v1/posts`를 두 번 요청했을 때의 콘솔)

```
memberService : com.back.domain.member.member.service.MemberService@476cb6c0
rq1 : com.back.global.rq.Rq@4ce1b9a9
memberService : com.back.domain.member.member.service.MemberService@476cb6c0
rq1 : com.back.global.rq.Rq@172c788e
```

- `memberService`는 두 요청 모두 `@476cb6c0`, **같은 객체**입니다(싱글톤).
- `rq`는 `@4ce1b9a9`, `@172c788e`로 요청마다 **다른 객체**입니다(Request 스코프).

**그런데 이상한 점**: 컨트롤러는 싱글톤이라 앱이 뜰 때 **한 번만** 만들어지고, `rq` 필드도 그때 한 번 채워집니다. 그런데 어떻게 요청마다 다른 `Rq`가 나올까요? 필드에 들어 있는 것은 진짜 `Rq`가 아니라, 호출될 때마다 **지금 요청의 `Rq`를 찾아 연결해 주는 대리 객체(프록시)** 이기 때문입니다. 32강에서 자세히 확인합니다.

**테스트 결과**: `./gradlew test` 전체 통과

**결과 화면**: API 응답은 그대로이므로 **커밋 변경점**을 캡처했습니다.

![014 변경점](docs/images/014-diff.png)

## 32강: `rq` 필드는 프록시, 한 요청 안에서는 같은 객체

014에서 남은 질문은 "앱이 뜰 때 한 번 채워진 `rq` 필드가 어떻게 요청마다 다른 `Rq`를 가리키는가"였습니다. 이번 커밋을 하기 전에 확인용 출력을 잠깐 더 넣어 직접 확인했습니다.

```java
System.out.println("rq1 : " + rq);
System.out.println("rq2 : " + rq);
System.out.println("rq 필드의 진짜 클래스 : " + rq.getClass().getName());
```

**실제 실행 결과** (`GET /api/v1/posts`를 두 번 요청)

```
memberService : com.back.domain.member.member.service.MemberService@50e86685
rq1 : com.back.global.rq.Rq@4ce1b9a9
rq2 : com.back.global.rq.Rq@4ce1b9a9
rq 필드의 진짜 클래스 : com.back.global.rq.Rq$$SpringCGLIB$$0
memberService : com.back.domain.member.member.service.MemberService@50e86685
rq1 : com.back.global.rq.Rq@3fb5d0cc
rq2 : com.back.global.rq.Rq@3fb5d0cc
rq 필드의 진짜 클래스 : com.back.global.rq.Rq$$SpringCGLIB$$0
```

- **한 요청 안에서는 같은 객체**: 첫 요청의 `rq1`, `rq2`는 둘 다 `@4ce1b9a9`입니다. `rq`를 몇 번 쓰든 그 요청에서는 `Rq`가 **한 번만** 만들어집니다.
- **요청이 바뀌면 다른 객체**: 두 번째 요청은 `@3fb5d0cc`입니다. (브라우저에서 새로고침을 두 번 하면 요청도 두 개입니다.)
- **필드에 든 것은 프록시**: `rq.getClass()`는 `Rq$$SpringCGLIB$$0`입니다. 스프링이 `Rq`를 상속해 만든 **대리 클래스**입니다.

**프록시가 하는 일**

```
요청 1 → 컨트롤러 → rq(프록시) ─┬→ 요청 1의 Rq (처음 쓸 때 생성, 이후 재사용)
                               │   응답하면 소멸
요청 2 → 컨트롤러 → rq(프록시) ─┴→ 요청 2의 Rq (새로 생성)
```

- `@RequestScope`를 붙이면 스프링은 컨트롤러에 진짜 `Rq` 대신 **프록시 하나**를 넣습니다. 컨트롤러가 싱글톤이어도 문제없는 이유입니다.
- 프록시에 메서드를 호출하면, 프록시는 **지금 처리 중인 요청**에 묶인 `Rq`를 찾아 그쪽으로 호출을 넘깁니다. 그 요청에 아직 `Rq`가 없으면 그때 만듭니다.
- `toString()`도 넘겨지므로 `rq1`, `rq2` 출력에는 진짜 객체의 이름(`Rq@...`)이 찍힙니다. 반면 `getClass()`는 자바에서 `final` 메서드라 프록시가 가로챌 수 없어서, 프록시 자신의 클래스가 드러납니다.
- 010의 Hibernate 프록시와 **같은 원리**(상속한 대리 객체가 진짜 객체에게 호출을 넘김)입니다.

### 커밋 015: `Rq` 확인용 출력과 주입 정리 (32강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/post/post/controller/ApiV1PostController.java` | 014에서 넣은 확인용 `System.out.println` 두 줄, `rq` 필드, `Rq` import 삭제 |

확인이 끝났으므로 014의 확인용 코드를 걷어 냅니다. `Rq` 클래스는 남겨 두고, 다음 커밋에서 실제 기능을 채운 뒤 다시 주입받습니다. 위의 `rq2`, `getClass()` 출력은 확인용으로만 넣었다가 이 커밋 전에 뺐습니다.

**테스트 결과**: `./gradlew test` 전체 통과

**결과 화면**: API 응답은 그대로이므로 **커밋 변경점**을 캡처했습니다.

![015 변경점](docs/images/015-diff.png)

## 33강: 중복된 인증 코드를 `Rq`로

### 커밋 016: 인증 코드를 `Rq.getActor()`로 모으고 컨트롤러에서 사용 (33강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `getActor()`가 요청의 `Authorization` 헤더를 직접 읽어 회원을 찾음. 헤더 없음·형식 오류·없는 키를 각각 `401-1`, `401-2`, `401-3`으로 구분 |
| `src/main/java/com/back/domain/post/post/controller/ApiV1PostController.java` | 작성·수정·삭제에서 `Authorization` 매개변수와 인증 2줄을 지우고 `rq.getActor()` 한 줄로. `MemberService` 대신 `Rq` 주입 |
| `src/main/java/com/back/domain/post/postComment/controller/ApiV1PostCommentController.java` | 위와 같음 (댓글 작성·수정·삭제) |

013까지 같은 인증 코드가 6군데에 있었습니다. 이제 인증은 `Rq` **한 곳**에만 있고, 컨트롤러는 `rq.getActor()`로 "지금 요청한 회원"을 받아 씁니다. 6곳에 같은 변경을 하는 것이라 커밋 하나로 묶었습니다.

#### 코드 상세 설명

> 줄 번호는 016 커밋 시점의 각 파일 기준입니다.

**① `Rq.java`**

```java
11  @Component
12  @RequestScope
13  @RequiredArgsConstructor
14  public class Rq {
15      private final MemberService memberService;
16      private final HttpServletRequest req;
17
18      public Member getActor() {
19          String headerAuthorization = req.getHeader("Authorization");
20
21          if (headerAuthorization == null || headerAuthorization.isBlank())
22              throw new ServiceException("401-1", "Authorization 헤더가 존재하지 않습니다.");
23
24          if (!headerAuthorization.startsWith("Bearer "))
25              throw new ServiceException("401-2", "Authorization 헤더가 Bearer 형식이 아닙니다.");
26
27          String apiKey = headerAuthorization.substring("Bearer ".length()).trim();
28
29          Member member = memberService
30                  .findByApiKey(apiKey)
31                  .orElseThrow(() -> new ServiceException("401-3", "API 키가 유효하지 않습니다."));
32
33          return member;
34      }
35  }
```

- **[15]** 회원을 찾으려고 `MemberService`를 주입받습니다. 이제 컨트롤러 대신 `Rq`가 `MemberService`를 씁니다.
- **[16]** `HttpServletRequest`: **지금 들어온 HTTP 요청** 자체를 나타내는 객체입니다. 헤더, 주소, 파라미터 등을 모두 꺼낼 수 있습니다. 컨트롤러에서는 `@RequestHeader`로 스프링이 헤더를 꺼내 줬지만, `Rq`는 컨트롤러가 아니라서 요청 객체에서 **직접** 꺼냅니다.
- **[19]** `req.getHeader("Authorization")`: 헤더 값을 꺼냅니다. 헤더가 없으면 `null`입니다.
- **[21~22]** 헤더가 없거나 비었으면 `401-1`. 누구인지 알 수 없으므로 401입니다.
  - 이전에는 `@RequestHeader`가 필수라서 헤더가 없으면 008의 `MissingRequestHeaderException` 처리로 **400**이 나갔습니다. 이제는 `Rq`가 직접 확인하므로 **401**입니다. "인증 정보가 없다"는 뜻에는 401이 더 맞습니다.
- **[24~25]** `Bearer `로 시작하지 않으면 `401-2`. 이전 코드는 `replace("Bearer ", "")`라서 `Bearer`가 없어도 그대로 통과시켰습니다.
- **[27]** `substring("Bearer ".length())`: 앞의 7글자(`Bearer `)를 잘라냅니다. `replace`는 문자열 중간의 `Bearer `까지 지울 수 있지만 `substring`은 **맨 앞만** 자릅니다. `trim()`으로 앞뒤 공백도 정리합니다.
- **[29~31]** `apiKey`로 회원을 찾고, 없으면 `401-3`.
- `Rq`는 요청마다 새로 생기므로(31·32강) 그 안의 `req`도 **그 요청의 것**입니다.

**② `ApiV1PostController.java`** (댓글 컨트롤러도 같은 방식)

```java
29      private final Rq rq;
...
57      public RsData<Void> delete(@PathVariable int id) {
58          Member actor = rq.getActor();
...
87      public RsData<PostDto> write(
88              @RequestBody @Valid PostWriteReqBody reqBody
89      ) {
90          Member actor = rq.getActor();
```

- **[29]** 컨트롤러는 더 이상 `MemberService`를 직접 쓰지 않으므로 `Rq`로 바꿨습니다.
- **[57~58]** `Authorization` 매개변수와 인증 2줄이 `rq.getActor()` 한 줄이 됐습니다. 매개변수가 `id` 하나만 남아 선언도 한 줄로 줄였습니다.
- **[87~90]** 작성·수정도 같습니다. 인가(403 체크)는 기능마다 다르므로 각 메서드에 그대로 남아 있습니다.
- 댓글 컨트롤러는 `delete`(64줄), `modify`(96줄), `write`(127줄)에서 같은 변경을 했습니다.

**인증 방식을 바꾸고 싶을 때**: 예를 들어 나중에 `apiKey` 대신 다른 방식으로 회원을 확인하게 되더라도, 이제는 `Rq.getActor()` **한 곳만** 고치면 됩니다.

**테스트 결과**: `./gradlew test` 전체 통과. 테스트는 이미 `Authorization: Bearer {apiKey}`를 보내고 있어서 고칠 것이 없습니다.

**결과 화면**: Swagger UI에서 `POST /api/v1/posts` 실행. `Authorization` 매개변수가 메서드에서 사라졌으므로 Swagger의 입력 칸도 사라졌고(`No parameters`), 헤더 없는 요청의 응답이 바뀌었습니다.

| 전 (008) | 후 (016) |
|---|---|
| 400, `400-1`, `Authorization-NotBlank-Required request header ...` | 401, `401-1`, `Authorization 헤더가 존재하지 않습니다.` |

다른 두 경우도 직접 요청해 확인했습니다.

| 보낸 헤더 | 응답 |
|---|---|
| `Authorization: abc` | `401-2`, `Authorization 헤더가 Bearer 형식이 아닙니다.` |
| `Authorization: Bearer wrong` | `401-3`, `API 키가 유효하지 않습니다.` |

전:

![016 전](docs/images/008.png)

후:

![016 후](docs/images/016.png)

변경점:

![016 변경점](docs/images/016-diff.png)

## 34강: `Rq`의 역할 (커밋 없음)

- `Rq`는 **컨트롤러 수준에서 반복되는 코드를 모아 두는 곳**입니다. "지금 요청한 회원 찾기"처럼 HTTP 요청(헤더 등)을 다뤄야 하는 공통 작업이 여기에 들어갑니다.
- 비즈니스 규칙(아이디 중복 금지 등)은 19강처럼 **서비스**에 둡니다. `Rq`는 요청을 해석하는 일만 맡고, 서비스는 HTTP를 몰라도 되게 유지합니다.
