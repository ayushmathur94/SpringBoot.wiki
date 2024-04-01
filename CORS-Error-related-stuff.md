https://stackoverflow.com/questions/56537692/cors-settings-in-spring-boot-does-not-work

https://spring.io/guides/gs/rest-service-cors#global-cors-configuration


If you are using Spring Boot, it is recommended to just declare a WebMvcConfigurer bean as following:

<code>
@Configuration
public class MyConfiguration {

    @Bean
    public WebMvcConfigurer corsConfigurer() {
        return new WebMvcConfigurerAdapter() {
            @Override
            public void addCorsMappings(CorsRegistry registry) {
                registry.addMapping("/**");
            }
        };
    }
}
</code>