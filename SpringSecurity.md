- multiple WebsecurityConfigurerAdapter: each must be estricted to specific URL patterns using RequestMatcher

    ```http.requestMatchers().antMatchers("/actuator/**")```

- [filter chain ordering](https://docs.spring.io/spring-security/site/docs/4.2.1.RELEASE/reference/htmlsingle/#filter-ordering)