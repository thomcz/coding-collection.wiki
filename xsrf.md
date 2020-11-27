- [Warum so implementiert?](https://stackoverflow.com/a/20518324)
- CSRF Token ist pro Session gültig (bei Stateless Sessions wird immer ein neues Token erstellt)
- CSRF Token kann auch Clientseitig erstellt werden: https://www.javacodegeeks.com/2014/10/stateless-spring-security-part-1-stateless-csrf-protection.html
- [CSRF Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)

## Angular
- hat automatischen Mechanismus, wenn HttpClientXsrfModule in app.module.ts eingebunden wird, wird standartmäßig das cookieName: 'XSRF-TOKEN' und headerName: 'X-XSRF-TOKEN' verwendet. 
- Kann auch selber gesetzt werden:
```
HttpClientXsrfModule.withOptions({
      cookieName: 'CSRF-TOKEN',
      headerName: 'X-CSRF-TOKEN'
})
```
- https://www.youtube.com/watch?v=9inczw6qtpY&feature=emb_logo