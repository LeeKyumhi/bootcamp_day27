# bootcamp_day27

코드잇 부트캠프 27일차에 스프링 Bean 구성을 연습한 코드입니다.

## 학습 내용
- 스프링 부트 시작: `@SpringBootApplication`과 `SpringApplication.run`으로 컨테이너를 띄웁니다.
- Bean 실습 패키지: `com.codeit.beanpractice`에 서비스, 도메인 객체, 설정 클래스를 둡니다.
- 서비스 클래스: `GreetingService`, `PokedexService`를 분리합니다.
- 설정 클래스: `PokemonTrainerConfig`와 `PokemonTrainer`로 포켓몬 트레이너 예제를 구성합니다.
- 최소 의존성: `spring-boot-starter`만 사용하는 웹 없는 애플리케이션이며 Java 21을 씁니다.

## 파일
| 파일 | 내용 |
|---|---|
| `src/main/java/com/codeit/beanpractice/LifecycleApplication.java` | 스프링 부트 시작 클래스 |
| `src/main/java/com/codeit/beanpractice/GreetingService.java` | 인사 서비스 |
| `src/main/java/com/codeit/beanpractice/PokedexService.java` | 포켓몬 도감 서비스 |
| `src/main/java/com/codeit/beanpractice/PokemonTrainer.java` | 포켓몬 트레이너 |
| `src/main/java/com/codeit/beanpractice/PokemonTrainerConfig.java` | 트레이너 Bean 설정 |
| `src/test/java/com/sprint/mission/bootcamp_day27/BootcampDay27ApplicationTests.java` | 컨텍스트 로드 테스트 |

## 실행
IntelliJ에서 시작 클래스를 실행하거나 `./gradlew bootRun`을 사용합니다. 별도의 DB는 필요하지 않습니다.
