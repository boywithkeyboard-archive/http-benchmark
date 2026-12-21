## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `100254` | `3373` | `105434` |
| **88%** | [Hyper Express](#hyper-express) | `87772` | `4327` | `100608` |
| **48%** | [Node (Default)](#node-default) | `48601` | `16545` | `106706` |
| **42%** | [Fastify](#fastify) | `42374` | `15794` | `64058` |
| **41%** | [Hono](#hono) | `40661` | `13970` | `56785` |
| **39%** | [Koa](#koa) | `38749` | `15453` | `91643` |
| **11%** | [Carbon](#carbon) | `11264` | `2388` | `17087` |
| **9%** | [Express](#express) | `9204` | `1937` | `13568` |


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
    Reqs/sec     12372.08    9020.80   98870.74
    Latency        4.03ms     3.54ms   300.31ms
    HTTP codes:
      1xx - 0, 2xx - 88843, 3xx - 0, 4xx - 0, 5xx - 0
      others - 11157
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 11157
    Throughput:     2.50MB/s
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
    Reqs/sec     11000.21   10279.65  112028.67
    Latency        4.54ms     3.03ms   278.71ms
    HTTP codes:
      1xx - 0, 2xx - 86417, 3xx - 0, 4xx - 0, 5xx - 0
      others - 13583
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 13583
    Throughput:     2.72MB/s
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
    Reqs/sec     44477.86   15317.95   65706.05
    Latency        1.12ms     1.46ms   130.41ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:    10.09MB/s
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
    Reqs/sec     39758.43   14494.83   56657.01
    Latency        1.26ms     1.66ms   143.09ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     8.98MB/s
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
    Reqs/sec     87546.82    4049.85   93344.20
    Latency      570.21us    55.03us     2.10ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:    12.42MB/s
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
    Reqs/sec     38171.47   15811.81  103511.67
    Latency        1.30ms     1.77ms   152.18ms
    HTTP codes:
      1xx - 0, 2xx - 90965, 3xx - 0, 4xx - 0, 5xx - 0
      others - 9035
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 9035
    Throughput:     7.86MB/s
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
    Reqs/sec     47525.83   16928.87  101197.41
    Latency        1.05ms     1.37ms   116.10ms
    HTTP codes:
      1xx - 0, 2xx - 94232, 3xx - 0, 4xx - 0, 5xx - 0
      others - 5768
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 5768
    Throughput:    10.24MB/s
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
    Reqs/sec     99960.29    7017.70  110134.06
    Latency      497.82us   149.13us     9.08ms
    HTTP codes:
      1xx - 0, 2xx - 95915, 3xx - 0, 4xx - 0, 5xx - 0
      others - 4085
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 4085
    Throughput:    15.17MB/s
  ```


