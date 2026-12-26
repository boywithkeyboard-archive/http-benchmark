## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `149375` | `4990` | `154639` |
| **85%** | [Hyper Express](#hyper-express) | `127056` | `7590` | `132922` |
| **32%** | [Node (Default)](#node-default) | `47290` | `14928` | `149147` |
| **30%** | [Fastify](#fastify) | `44251` | `7204` | `63591` |
| **28%** | [Koa](#koa) | `41943` | `21674` | `149714` |
| **27%** | [Hono](#hono) | `40401` | `7240` | `57818` |
| **13%** | [Carbon](#carbon) | `18741` | `5411` | `28425` |
| **8%** | [Express](#express) | `12603` | `2406` | `18281` |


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
    Reqs/sec     20916.32   15256.03  141877.60
    Latency        2.38ms     3.39ms   277.83ms
    HTTP codes:
      1xx - 0, 2xx - 88496, 3xx - 0, 4xx - 0, 5xx - 0
      others - 11504
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 11504
    Throughput:     4.21MB/s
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
    Reqs/sec     15228.84   16499.92  147696.42
    Latency        3.27ms     2.61ms   233.16ms
    HTTP codes:
      1xx - 0, 2xx - 83460, 3xx - 0, 4xx - 0, 5xx - 0
      others - 16540
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 16540
    Throughput:     3.64MB/s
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
    Reqs/sec     51977.61   29868.30  147273.90
    Latency        0.96ms     1.24ms    98.93ms
    HTTP codes:
      1xx - 0, 2xx - 71444, 3xx - 0, 4xx - 0, 5xx - 0
      others - 28556
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 28549
      dial tcp 127.0.0.1:3000: connect: connection reset by peer - 7
    Throughput:     8.44MB/s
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
    Reqs/sec     43327.09   16694.75  128400.15
    Latency        1.15ms     1.19ms    99.61ms
    HTTP codes:
      1xx - 0, 2xx - 89865, 3xx - 0, 4xx - 0, 5xx - 0
      others - 10135
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 10135
    Throughput:     8.82MB/s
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
    Reqs/sec    128681.51    6096.66  137270.19
    Latency      385.67us   210.55us     9.53ms
    HTTP codes:
      1xx - 0, 2xx - 90625, 3xx - 0, 4xx - 0, 5xx - 0
      others - 9375
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 9375
    Throughput:    16.58MB/s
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
    Reqs/sec     42640.59   21848.84  151096.44
    Latency        1.17ms     1.25ms   101.39ms
    HTTP codes:
      1xx - 0, 2xx - 85649, 3xx - 0, 4xx - 0, 5xx - 0
      others - 14351
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 14351
    Throughput:     8.29MB/s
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
    Reqs/sec     47074.79   10192.02  123864.57
    Latency        1.06ms     1.00ms    81.80ms
    HTTP codes:
      1xx - 0, 2xx - 95889, 3xx - 0, 4xx - 0, 5xx - 0
      others - 4111
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 4111
    Throughput:    10.35MB/s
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
    Reqs/sec    150654.39    5884.20  157363.79
    Latency      330.37us   179.88us     9.50ms
    HTTP codes:
      1xx - 0, 2xx - 93365, 3xx - 0, 4xx - 0, 5xx - 0
      others - 6635
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 6635
    Throughput:    22.23MB/s
  ```


