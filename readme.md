## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `101967` | `6044` | `131771` |
| **87%** | [Hyper Express](#hyper-express) | `88336` | `4258` | `92250` |
| **46%** | [Fastify](#fastify) | `47024` | `16831` | `67199` |
| **44%** | [Node (Default)](#node-default) | `44846` | `15159` | `93613` |
| **39%** | [Hono](#hono) | `40031` | `14156` | `60616` |
| **39%** | [Koa](#koa) | `39352` | `15420` | `92097` |
| **11%** | [Carbon](#carbon) | `11663` | `2699` | `17677` |
| **9%** | [Express](#express) | `9300` | `1759` | `13741` |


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
    Reqs/sec     12817.49   10092.98  110896.07
    Latency        3.89ms     3.37ms   289.36ms
    HTTP codes:
      1xx - 0, 2xx - 89306, 3xx - 0, 4xx - 0, 5xx - 0
      others - 10694
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 10694
    Throughput:     2.60MB/s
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
    Reqs/sec      9999.08    8663.51   93777.64
    Latency        4.99ms     2.98ms   272.82ms
    HTTP codes:
      1xx - 0, 2xx - 89028, 3xx - 0, 4xx - 0, 5xx - 0
      others - 10972
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 10971
      dial tcp 127.0.0.1:3000: connect: connection reset by peer - 1
    Throughput:     2.55MB/s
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
    Reqs/sec     43660.45   15093.87   66954.21
    Latency        1.14ms     1.45ms   127.44ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     9.91MB/s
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
    Reqs/sec     40484.08   14417.79   57400.78
    Latency        1.23ms     1.52ms   136.75ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     9.14MB/s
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
    Reqs/sec     88767.03    3803.49   92042.85
    Latency      561.97us    44.84us     1.82ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:    12.60MB/s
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
    Reqs/sec     37796.90   16873.22  101373.70
    Latency        1.32ms     1.82ms   154.93ms
    HTTP codes:
      1xx - 0, 2xx - 90631, 3xx - 0, 4xx - 0, 5xx - 0
      others - 9369
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 9369
    Throughput:     7.75MB/s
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
    Reqs/sec     44192.11   14632.89   90187.22
    Latency        1.13ms     1.34ms   111.68ms
    HTTP codes:
      1xx - 0, 2xx - 96686, 3xx - 0, 4xx - 0, 5xx - 0
      others - 3314
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 3314
    Throughput:     9.79MB/s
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
    Reqs/sec    100417.43    3667.66  108094.83
    Latency      495.84us   144.42us     7.22ms
    HTTP codes:
      1xx - 0, 2xx - 96596, 3xx - 0, 4xx - 0, 5xx - 0
      others - 3404
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 3404
    Throughput:    15.35MB/s
  ```


