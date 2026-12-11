## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `100219` | `5268` | `108656` |
| **87%** | [Hyper Express](#hyper-express) | `86744` | `3792` | `91480` |
| **45%** | [Node (Default)](#node-default) | `45569` | `15244` | `91007` |
| **41%** | [Fastify](#fastify) | `41095` | `15124` | `65923` |
| **40%** | [Hono](#hono) | `40350` | `14332` | `57858` |
| **39%** | [Koa](#koa) | `39052` | `16243` | `112251` |
| **11%** | [Carbon](#carbon) | `11313` | `2255` | `16550` |
| **9%** | [Express](#express) | `9487` | `1970` | `13359` |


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
    Reqs/sec     12694.73    8352.92   98992.24
    Latency        3.93ms     3.33ms   284.21ms
    HTTP codes:
      1xx - 0, 2xx - 91652, 3xx - 0, 4xx - 0, 5xx - 0
      others - 8348
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 8348
    Throughput:     2.65MB/s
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
    Reqs/sec     10570.62    8650.99   90944.14
    Latency        4.72ms     2.97ms   272.63ms
    HTTP codes:
      1xx - 0, 2xx - 89532, 3xx - 0, 4xx - 0, 5xx - 0
      others - 10468
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 10468
    Throughput:     2.71MB/s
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
    Reqs/sec     46928.28   16528.82   63895.95
    Latency        1.07ms     1.54ms   133.25ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:    10.63MB/s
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
    Reqs/sec     41855.72   14885.59   58446.55
    Latency        1.19ms     1.70ms   142.97ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     9.44MB/s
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
    Reqs/sec     87245.71    3235.65   91775.75
    Latency      571.74us    61.94us     2.58ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:    12.39MB/s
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
    Reqs/sec     39566.06   19089.89  112658.56
    Latency        1.26ms     1.87ms   155.95ms
    HTTP codes:
      1xx - 0, 2xx - 88211, 3xx - 0, 4xx - 0, 5xx - 0
      others - 11789
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 11789
    Throughput:     7.88MB/s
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
    Reqs/sec     47670.38   16624.50   91559.24
    Latency        1.05ms     1.41ms   116.05ms
    HTTP codes:
      1xx - 0, 2xx - 96202, 3xx - 0, 4xx - 0, 5xx - 0
      others - 3798
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 3798
    Throughput:    10.50MB/s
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
    Reqs/sec    101042.76    2867.65  108109.90
    Latency      493.20us   171.51us     8.15ms
    HTTP codes:
      1xx - 0, 2xx - 94547, 3xx - 0, 4xx - 0, 5xx - 0
      others - 5453
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 5453
    Throughput:    15.11MB/s
  ```


