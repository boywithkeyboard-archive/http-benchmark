## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `70159` | `3803` | `83138` |
| **84%** | [Hyper Express](#hyper-express) | `58634` | `4053` | `67097` |
| **37%** | [Node (Default)](#node-default) | `25654` | `8835` | `60722` |
| **34%** | [Fastify](#fastify) | `23589` | `7758` | `33869` |
| **27%** | [Hono](#hono) | `19213` | `5526` | `27953` |
| **26%** | [Koa](#koa) | `18440` | `7811` | `62954` |
| **11%** | [Carbon](#carbon) | `7776` | `1486` | `10375` |
| **9%** | [Express](#express) | `6129` | `1061` | `8473` |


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
    Reqs/sec      8345.93    4464.77   73659.40
    Latency        5.97ms     4.55ms   386.88ms
    HTTP codes:
      1xx - 0, 2xx - 94284, 3xx - 0, 4xx - 0, 5xx - 0
      others - 5716
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 5716
    Throughput:     1.79MB/s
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
    Reqs/sec      6119.19    1036.54    8234.98
    Latency        8.17ms     3.87ms   368.21ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     1.75MB/s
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
    Reqs/sec     21701.59    6125.70   33691.14
    Latency        2.30ms     1.99ms   184.87ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     4.92MB/s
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
    Reqs/sec     19475.61    6250.28   29159.13
    Latency        2.56ms     2.38ms   204.15ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     4.40MB/s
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
    Reqs/sec     58227.84    3506.41   66100.21
    Latency        0.86ms    93.43us     4.18ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     8.27MB/s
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
    Reqs/sec     17893.15    7482.42   60828.42
    Latency        2.79ms     2.57ms   223.38ms
    HTTP codes:
      1xx - 0, 2xx - 93236, 3xx - 0, 4xx - 0, 5xx - 0
      others - 6764
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 6764
    Throughput:     3.78MB/s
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
    Reqs/sec     25402.75    8337.07   59332.78
    Latency        1.96ms     2.02ms   171.26ms
    HTTP codes:
      1xx - 0, 2xx - 97049, 3xx - 0, 4xx - 0, 5xx - 0
      others - 2951
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 2951
    Throughput:     5.65MB/s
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
    Reqs/sec     69855.32    3529.36   78766.90
    Latency      710.51us   136.96us    11.35ms
    HTTP codes:
      1xx - 0, 2xx - 95793, 3xx - 0, 4xx - 0, 5xx - 0
      others - 4207
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 4207
    Throughput:    10.60MB/s
  ```


