# Backend Technical Stack

## Core Technologies

### Spring Boot Framework
- Version: Latest Spring Boot 3.x
- Features utilized:
  - Spring WebFlux for reactive programming
  - Spring Cache with Redis
  - Spring Security
  - Spring AOP for cross-cutting concerns

### Java 21 Features
- Record classes for DTOs
- Pattern matching for switch
- Text blocks for SQL queries
- Virtual threads for improved scalability

## API Implementation

### WebClient Configuration
```java
@Configuration
public class WebClientConfig {
    @Bean
    public WebClient webClient() {
        return WebClient.builder()
            .baseUrl("https://weather.visualcrossing.com/VisualCrossingWebServices/rest/services/")
            .defaultHeader(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
            .build();
    }
}
```

### Redis Cache Implementation
```java
@Configuration
@EnableCaching
public class RedisConfig {
    @Bean
    public RedisCacheManager cacheManager(RedisConnectionFactory connectionFactory) {
        RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofHours(1))
            .serializeKeysWith(RedisSerializationContext.SerializationPair
                .fromSerializer(new StringRedisSerializer()))
            .serializeValuesWith(RedisSerializationContext.SerializationPair
                .fromSerializer(new GenericJackson2JsonRedisSerializer()));
        
        return RedisCacheManager.builder(connectionFactory)
            .cacheDefaults(config)
            .build();
    }
}
```

### Error Handling
```java
@ControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(WeatherApiException.class)
    public ResponseEntity<ErrorResponse> handleWeatherApiException(WeatherApiException ex) {
        ErrorResponse error = new ErrorResponse(
            HttpStatus.BAD_REQUEST.value(),
            ex.getMessage(),
            LocalDateTime.now()
        );
        return new ResponseEntity<>(error, HttpStatus.BAD_REQUEST);
    }
}
```

## Data Models

### Weather DTO
```java
public record WeatherResponse(
    String location,
    Double temperature,
    Double humidity,
    String description,
    LocalDateTime timestamp
) {}
```

## Service Layer Implementation

### Weather Service
```java
@Service
@Slf4j
public class WeatherService {
    private final WebClient webClient;
    
    @Cacheable(value = "weather", key = "#location")
    public Mono<WeatherResponse> getWeather(String location) {
        return webClient.get()
            .uri(uriBuilder -> buildWeatherUri(uriBuilder, location))
            .retrieve()
            .bodyToMono(WeatherResponse.class)
            .doOnError(error -> log.error("Error fetching weather data", error))
            .cache(Duration.ofMinutes(30));
    }
}
```

## Testing Strategy

### Unit Tests
```java
@SpringBootTest
class WeatherServiceTest {
    @MockBean
    private WebClient webClient;
    
    @Autowired
    private WeatherService weatherService;
    
    @Test
    void testGetWeather() {
        // Test implementation
    }
}
```

### Integration Tests
```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class WeatherControllerIntegrationTest {
    @Autowired
    private WebTestClient webTestClient;
    
    @Test
    void testWeatherEndpoint() {
        // Test implementation
    }
}
```

## Performance Optimization

### Caching Strategy
- First-level caching: Spring Cache with Redis
- Second-level caching: WebClient response caching
- Cache eviction policies based on time and capacity

### Connection Pooling
```java
@Configuration
public class DatabaseConfig {
    @Bean
    public ConnectionPool connectionPool() {
        return ConnectionPool.builder()
            .maxSize(10)
            .maxIdleTime(Duration.ofMinutes(30))
            .build();
    }
}
```

## Monitoring and Logging

### Actuator Configuration
```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,metrics,prometheus
  endpoint:
    health:
      show-details: always
```

### Logging Configuration
```yaml
logging:
  level:
    root: INFO
    com.weatherbridge: DEBUG
  pattern:
    console: "%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n"
```