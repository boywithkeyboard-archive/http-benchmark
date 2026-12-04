## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `79033` | `2106` | `85202` |
| **86%** | [Hyper Express](#hyper-express) | `67743` | `3996` | `86476` |
| **49%** | [Node (Default)](#node-default) | `38561` | `12069` | `81192` |
| **47%** | [Fastify](#fastify) | `37166` | `13231` | `50709` |
| **43%** | [Hono](#hono) | `33751` | `11099` | `46747` |
| **34%** | [Koa](#koa) | `27087` | `12790` | `84031` |
| **12%** | [Carbon](#carbon) | `9209` | `2195` | `13132` |
| **10%** | [Express](#express) | `7758` | `1737` | `10648` |


### In Detail

- #### Carbon
  [NPM](https://npmjs.com/@sinclair/carbon) | [GitHub](https://github.com/sinclairzx81/carbon)
  ```js
  import { listen } from '@sinclair/carbon/http'

  listen({
    hostname: '127.0.0.1',
    port: 3000
  }, () => {
    return new Response('Hello World', {
      status: 200,
      headers: {
        'content-type': 'text/plain'
      }
    })
  })
  ```

  ```
  Statistics        Avg      Stdev        Max
    Reqs/sec     10083.12    7437.46   74500.52
    Latency        4.95ms     4.22ms   360.49ms
    HTTP codes:
      1xx - 0, 2xx - 90231, 3xx - 0, 4xx - 0, 5xx - 0
      others - 9769
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 9769
    Throughput:     2.07MB/s
  ```

- #### Express
  [NPM](https://npmjs.com/express) | [GitHub](https://github.com/expressjs/express)
  ```js
  import express from 'express'

  const app = express()

  app.get('/', function (req, res) {
    res.send('Hello World')
  })

  app.listen(3000)
  ```

  ```
  Statistics        Avg      Stdev        Max
    Reqs/sec      8091.34    7514.32   76958.33
    Latency        6.16ms     3.85ms   352.38ms
    HTTP codes:
      1xx - 0, 2xx - 87850, 3xx - 0, 4xx - 0, 5xx - 0
      others - 12150
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 12135
      dial tcp 127.0.0.1:3000: connect: connection reset by peer - 15
    Throughput:     2.04MB/s
  ```

- #### Fastify
  [NPM](https://npmjs.com/fastify) | [GitHub](https://github.com/fastify/fastify)
  ```js
  import fastify from 'fastify'

  const app = fastify({
    logger: false
  })

  app.get('/', (req, res) => {
    res.send('Hello World')
  })

  app.listen({ port: 3000 }, (err) => {
    if (err) throw err
  })
  ```

  ```
  Statistics        Avg      Stdev        Max
    Reqs/sec     34796.80   12638.77   50345.22
    Latency        1.44ms     1.92ms   170.15ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     7.89MB/s
  ```

- #### Hono
  [NPM](https://npmjs.com/hono) | [GitHub](https://github.com/honojs/hono)
  ```js
  import { serve } from '@hono/node-server'
  import { Hono } from 'hono'

  const app = new Hono()

  app.get('/', (c) => c.text('Hello World'))

  serve(app)
  ```

  ```
  Statistics        Avg      Stdev        Max
    Reqs/sec     32584.79   10977.85   46506.89
    Latency        1.53ms     2.12ms   181.54ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     7.35MB/s
  ```

- #### Hyper Express
  [NPM](https://npmjs.com/hyper-express) | [GitHub](https://github.com/kartikk221/hyper-express)
  ```js
  import HyperExpress from 'hyper-express'

  const server = new HyperExpress.Server()

  server.get('/', (req, res) => {
    res.send('Hello World')
  })

  server.listen(3000)
  ```

  ```
  Statistics        Avg      Stdev        Max
    Reqs/sec     67591.63    3472.23   70111.00
    Latency      738.05us    74.85us     4.50ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     9.60MB/s
  ```

- #### Koa
  [NPM](https://npmjs.com/koa) | [GitHub](https://github.com/koajs/koa)
  ```js
  import Koa from 'koa'

  const app = new Koa()

  app.use(ctx => {
    ctx.body = 'Hello World'
  })

  app.listen(3000)
  ```

  ```
  Statistics        Avg      Stdev        Max
    Reqs/sec     28564.97   12083.00   74509.30
    Latency        1.75ms     2.16ms   189.93ms
    HTTP codes:
      1xx - 0, 2xx - 92573, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7427
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7427
    Throughput:     5.98MB/s
  ```

- #### Node (Default)
  [Website](https://nodejs.org/api/http.html)
  ```js
  import { createServer } from 'node:http'

  const server = createServer((req, res) => {
    res.writeHead(200, {
      'content-type': 'text/plain'
    })

    res.write('Hello World')

    res.end()
  })

  server.listen(3000, '127.0.0.1')
  ```

  ```
  Statistics        Avg      Stdev        Max
    Reqs/sec     34558.21   11839.97   70334.93
    Latency        1.44ms     1.70ms   143.23ms
    HTTP codes:
      1xx - 0, 2xx - 97083, 3xx - 0, 4xx - 0, 5xx - 0
      others - 2917
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 2917
    Throughput:     7.70MB/s
  ```

- #### uWS
  [GitHub](https://github.com/uNetworking/uWebSockets.js)
  ```js
  import { App } from 'uWebSockets.js'

  const app = App()

  app.get('/', (res, req) => {
    res.end('Hello World')
  })

  app.listen(3000, () => {})
  ```

  ```
  Statistics        Avg      Stdev        Max
    Reqs/sec     78279.03    2595.97   81459.16
    Latency      636.30us   133.50us     7.76ms
    HTTP codes:
      1xx - 0, 2xx - 97022, 3xx - 0, 4xx - 0, 5xx - 0
      others - 2978
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 2978
    Throughput:    12.02MB/s
  ```


