## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `128688` | `3277` | `138732` |
| **91%** | [Hyper Express](#hyper-express) | `117637` | `6743` | `123619` |
| **55%** | [Node (Default)](#node-default) | `71353` | `15992` | `122563` |
| **52%** | [Fastify](#fastify) | `66653` | `18124` | `83846` |
| **50%** | [Koa](#koa) | `64806` | `21119` | `132397` |
| **48%** | [Hono](#hono) | `61974` | `16082` | `79822` |
| **20%** | [Carbon](#carbon) | `26295` | `7556` | `38965` |
| **15%** | [Express](#express) | `18785` | `3510` | `25372` |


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
    Reqs/sec     27700.41   15714.33  137857.98
    Latency        1.80ms     2.84ms   235.02ms
    HTTP codes:
      1xx - 0, 2xx - 90653, 3xx - 0, 4xx - 0, 5xx - 0
      others - 9347
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 9347
    Throughput:     5.70MB/s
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
    Reqs/sec     21062.82   16621.92  145485.32
    Latency        2.37ms     2.10ms   184.75ms
    HTTP codes:
      1xx - 0, 2xx - 85682, 3xx - 0, 4xx - 0, 5xx - 0
      others - 14318
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 14318
    Throughput:     5.17MB/s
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
    Reqs/sec     74243.51   21785.28  137215.99
    Latency      668.08us     1.08ms    75.33ms
    HTTP codes:
      1xx - 0, 2xx - 82918, 3xx - 0, 4xx - 0, 5xx - 0
      others - 17082
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 17074
      dial tcp 127.0.0.1:3000: connect: connection reset by peer - 8
    Throughput:    14.03MB/s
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
    Reqs/sec     67894.98   20635.99  135709.50
    Latency      735.07us     1.03ms    80.30ms
    HTTP codes:
      1xx - 0, 2xx - 92145, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7855
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7855
    Throughput:    14.14MB/s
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
    Reqs/sec    120288.73    6251.94  124122.56
    Latency      413.53us   146.97us     6.43ms
    HTTP codes:
      1xx - 0, 2xx - 93644, 3xx - 0, 4xx - 0, 5xx - 0
      others - 6356
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 6356
    Throughput:    16.01MB/s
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
    Reqs/sec     66980.39   22666.74  136883.51
    Latency      742.97us     0.98ms    79.03ms
    HTTP codes:
      1xx - 0, 2xx - 89369, 3xx - 0, 4xx - 0, 5xx - 0
      others - 10631
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 10631
    Throughput:    13.56MB/s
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
    Reqs/sec     72840.13   16428.91  117494.51
    Latency      684.61us   743.74us    59.80ms
    HTTP codes:
      1xx - 0, 2xx - 97313, 3xx - 0, 4xx - 0, 5xx - 0
      others - 2687
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 2687
    Throughput:    16.23MB/s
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
    Reqs/sec    122275.25    7552.89  129157.36
    Latency      406.38us   129.49us     5.85ms
    HTTP codes:
      1xx - 0, 2xx - 95888, 3xx - 0, 4xx - 0, 5xx - 0
      others - 4112
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 4112
    Throughput:    18.56MB/s
  ```


