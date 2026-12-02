## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `77736` | `3975` | `81592` |
| **86%** | [Hyper Express](#hyper-express) | `67240` | `3744` | `71584` |
| **49%** | [Node (Default)](#node-default) | `37772` | `11961` | `65837` |
| **44%** | [Hono](#hono) | `33977` | `10634` | `45233` |
| **44%** | [Fastify](#fastify) | `33955` | `11038` | `49262` |
| **37%** | [Koa](#koa) | `28774` | `11763` | `82340` |
| **12%** | [Carbon](#carbon) | `9155` | `2119` | `13339` |
| **9%** | [Express](#express) | `7226` | `1536` | `10435` |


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
    Reqs/sec     10158.92    6360.55   85053.92
    Latency        4.91ms     4.42ms   376.62ms
    HTTP codes:
      1xx - 0, 2xx - 92424, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7576
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7576
    Throughput:     2.14MB/s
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
    Reqs/sec      8540.11    7241.16   81732.69
    Latency        5.84ms     3.82ms   347.25ms
    HTTP codes:
      1xx - 0, 2xx - 88798, 3xx - 0, 4xx - 0, 5xx - 0
      others - 11202
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 11202
    Throughput:     2.18MB/s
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
    Reqs/sec     35427.96   11876.75   50587.88
    Latency        1.41ms     1.85ms   164.56ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     8.02MB/s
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
    Reqs/sec     29472.63   10812.65   45635.39
    Latency        1.70ms     2.07ms   182.03ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     6.65MB/s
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
    Reqs/sec     68449.28    2403.08   72832.60
    Latency      728.51us    61.30us     3.12ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     9.72MB/s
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
    Reqs/sec     28323.18   11662.23   76589.51
    Latency        1.76ms     2.28ms   196.12ms
    HTTP codes:
      1xx - 0, 2xx - 92289, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7711
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7711
    Throughput:     5.91MB/s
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
    Reqs/sec     36040.98   12783.77   76002.28
    Latency        1.38ms     1.88ms   154.94ms
    HTTP codes:
      1xx - 0, 2xx - 96666, 3xx - 0, 4xx - 0, 5xx - 0
      others - 3334
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 3334
    Throughput:     8.00MB/s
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
    Reqs/sec     78223.97    2844.31   87001.66
    Latency      636.59us   165.72us     8.49ms
    HTTP codes:
      1xx - 0, 2xx - 95478, 3xx - 0, 4xx - 0, 5xx - 0
      others - 4522
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 4522
    Throughput:    11.82MB/s
  ```


