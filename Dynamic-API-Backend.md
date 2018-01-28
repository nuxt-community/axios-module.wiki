BaseURL is saved into bundle on build, CANNOT be changed
on runtime! You may use [proxy](https://github.com/nuxt-community/proxy-module) module for dynamically route api requests to different backend on test/staging/production.

**Example: (`nuxt.config.js`)**

```js
{
  modules: [
    '@nuxtjs/axios',
    '@nuxtjs/proxy'
 ],
  proxy: [
    ['/api', { target: process.env.PROXY_API_URL || 'http://www.mocky.io', pathRewrite: { '^/api': '/v2' } }]
  ]
}
```

Start Nuxt

```
[AXIOS] Base URL: http://localhost:3000/api | Browser: /api
[HPM] Proxy created: /api  ->  http://www.mocky.io
[HPM] Proxy rewrite rule created: "^/api" ~> "/v2"
```

Now you can make requests to backend: (Works fine in both SSR and Browser)

```js
async asyncData({ app }) {
  // Magically makes request to http://www.mocky.io/v2/59388bb4120000dc00a672e2
  const nuxt = await app.$axios.$get('/api/59388bb4120000dc00a672e2')

  return {
    nuxt // -> { nuxt: 'Works!' }
  }
}
```

Details

* `'@nuxtjs/axios'`

  * By default axios plugin sets base url to `http://[host]:[port]/api` which is `http://localhost:3000/api`

* `'/api': 'http://www.mocky.io/v2'`
  * This line creates a server middleware to pass requests from `/api` to `http://www.mocky.io/v2`
  * We used `pathRewrite` to remove `/api` from starting of requests and change it to `/v2`
  * For more information and advanced usage please refer to [proxy](https://github.com/nuxt-community/modules/blob/master/packages/proxy) docs.
