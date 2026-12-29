## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `127899` | `9458` | `135053` |
| **92%** | [Hyper Express](#hyper-express) | `117134` | `5263` | `119624` |
| **54%** | [Fastify](#fastify) | `69178` | `17041` | `89212` |
| **54%** | [Node (Default)](#node-default) | `68851` | `14260` | `122302` |
| **50%** | [Hono](#hono) | `64301` | `16415` | `86136` |
| **44%** | [Koa](#koa) | `56912` | `17102` | `121098` |
| **19%** | [Carbon](#carbon) | `24163` | `5664` | `37768` |
| **14%** | [Express](#express) | `18135` | `3157` | `24896` |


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
    Reqs/sec     26564.43   12197.87  119934.40
    Latency        1.88ms     2.81ms   234.42ms
    HTTP codes:
      1xx - 0, 2xx - 93387, 3xx - 0, 4xx - 0, 5xx - 0
      others - 6613
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 6613
    Throughput:     5.63MB/s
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
    Reqs/sec     18727.42   11594.13  122167.63
    Latency        2.66ms     2.03ms   180.00ms
    HTTP codes:
      1xx - 0, 2xx - 91117, 3xx - 0, 4xx - 0, 5xx - 0
      others - 8883
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 8883
    Throughput:     4.89MB/s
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
    Reqs/sec     71903.59   19681.23  123837.65
    Latency      691.61us     0.99ms    75.72ms
    HTTP codes:
      1xx - 0, 2xx - 85004, 3xx - 0, 4xx - 0, 5xx - 0
      others - 14996
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 14996
    Throughput:    13.89MB/s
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
    Reqs/sec     70042.63   18451.88  124739.07
    Latency      710.41us     1.04ms    88.43ms
    HTTP codes:
      1xx - 0, 2xx - 94148, 3xx - 0, 4xx - 0, 5xx - 0
      others - 5852
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 5852
    Throughput:    14.93MB/s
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
    Reqs/sec    120493.60    5080.15  126402.03
    Latency      412.23us   155.67us     6.88ms
    HTTP codes:
      1xx - 0, 2xx - 92683, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7317
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7317
    Throughput:    15.88MB/s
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
    Reqs/sec     60358.58   17937.45  116008.01
    Latency      825.65us     1.08ms    88.18ms
    HTTP codes:
      1xx - 0, 2xx - 92936, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7064
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7064
    Throughput:    12.69MB/s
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
    Reqs/sec     68805.92   14182.25  100308.53
    Latency      725.31us   808.13us    67.45ms
    HTTP codes:
      1xx - 0, 2xx - 97552, 3xx - 0, 4xx - 0, 5xx - 0
      others - 2448
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 2448
    Throughput:    15.35MB/s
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
    Reqs/sec    124916.02    3200.71  135160.01
    Latency      399.23us    99.13us     5.09ms
    HTTP codes:
      1xx - 0, 2xx - 96454, 3xx - 0, 4xx - 0, 5xx - 0
      others - 3546
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 3546
    Throughput:    19.04MB/s
  ```


