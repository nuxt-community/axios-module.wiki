## From 4.x to 5.x

**BaseURL options and handling have been completely rewritten.**

Please refer to the latest docs.

**Default prefix is now `/` instead of `/api`.**

You have to explicitly add `/api/` in all requests.

**`credentials` is now disabled by default.**

For using old defaults:

```js
{
  axios: {
    prefix: '/api',
    credentials: true    
  }
}
```

**Function options have been removed.**

Please use new hooks system.

Depricated: `redirectError`, `requestInterceptor`, `init` and `errorHandler`
