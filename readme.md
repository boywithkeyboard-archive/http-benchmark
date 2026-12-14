## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `101126` | `3192` | `113517` |
| **85%** | [Hyper Express](#hyper-express) | `85665` | `3940` | `89573` |
| **45%** | [Node (Default)](#node-default) | `45987` | `15905` | `103353` |
| **42%** | [Fastify](#fastify) | `42184` | `15011` | `65553` |
| **40%** | [Hono](#hono) | `40465` | `14183` | `57759` |
| **33%** | [Koa](#koa) | `33821` | `13904` | `92448` |
| **11%** | [Carbon](#carbon) | `11314` | `2395` | `16802` |
| **9%** | [Express](#express) | `9378` | `2073` | `13699` |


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
    Reqs/sec     12489.22    8025.78   95607.89
    Latency        4.00ms     3.63ms   307.12ms
    HTTP codes:
      1xx - 0, 2xx - 92241, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7759
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7759
    Throughput:     2.62MB/s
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
    Reqs/sec      9782.07    7968.24   94607.85
    Latency        5.10ms     3.03ms   276.54ms
    HTTP codes:
      1xx - 0, 2xx - 90272, 3xx - 0, 4xx - 0, 5xx - 0
      others - 9728
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 9728
    Throughput:     2.53MB/s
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
    Reqs/sec     42883.99   14118.91   64463.17
    Latency        1.16ms     1.49ms   131.66ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     9.74MB/s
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
    Reqs/sec     41813.26   15265.60   59660.06
    Latency        1.19ms     1.73ms   152.16ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     9.47MB/s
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
    Reqs/sec     90803.87    5051.82   98975.42
    Latency      550.01us    65.36us     3.85ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:    12.88MB/s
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
    Reqs/sec     37259.40   15701.74  106700.93
    Latency        1.34ms     1.78ms   155.04ms
    HTTP codes:
      1xx - 0, 2xx - 90795, 3xx - 0, 4xx - 0, 5xx - 0
      others - 9205
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 9205
    Throughput:     7.65MB/s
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
    Reqs/sec     45148.66   14495.99   93929.10
    Latency        1.10ms     1.43ms   119.00ms
    HTTP codes:
      1xx - 0, 2xx - 95728, 3xx - 0, 4xx - 0, 5xx - 0
      others - 4272
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 4272
    Throughput:     9.90MB/s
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
    Reqs/sec    101101.92    3446.47  109584.06
    Latency      492.82us   135.66us     5.64ms
    HTTP codes:
      1xx - 0, 2xx - 95683, 3xx - 0, 4xx - 0, 5xx - 0
      others - 4317
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 4317
    Throughput:    15.31MB/s
  ```


