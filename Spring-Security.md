- multiple WebsecurityConfigurerAdapter: each must be estricted to specific URL patterns using RequestMatcher

    ```http.requestMatchers().antMatchers("/actuator/**")```