## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `102119` | `2685` | `111787` |
| **86%** | [Hyper Express](#hyper-express) | `87832` | `2759` | `90616` |
| **45%** | [Node (Default)](#node-default) | `45937` | `16713` | `116388` |
| **44%** | [Fastify](#fastify) | `45376` | `13571` | `66444` |
| **43%** | [Hono](#hono) | `43427` | `14273` | `60831` |
| **35%** | [Koa](#koa) | `35926` | `16045` | `107820` |
| **12%** | [Carbon](#carbon) | `12113` | `2836` | `17437` |
| **9%** | [Express](#express) | `9311` | `1806` | `13535` |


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
    Reqs/sec     13068.43   11105.83  110662.59
    Latency        3.80ms     3.36ms   287.07ms
    HTTP codes:
      1xx - 0, 2xx - 87500, 3xx - 0, 4xx - 0, 5xx - 0
      others - 12500
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 12500
    Throughput:     2.61MB/s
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
    Reqs/sec     10341.09    8496.83   96940.39
    Latency        4.83ms     2.90ms   263.98ms
    HTTP codes:
      1xx - 0, 2xx - 89866, 3xx - 0, 4xx - 0, 5xx - 0
      others - 10134
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 10134
    Throughput:     2.66MB/s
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
    Reqs/sec     46531.80   15225.69   66098.10
    Latency        1.08ms     1.47ms   130.74ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:    10.54MB/s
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
    Reqs/sec     42332.36   14572.93   59915.66
    Latency        1.18ms     1.63ms   135.45ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     9.55MB/s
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
    Reqs/sec     87840.92    3837.96   91045.35
    Latency      567.59us    40.92us     2.85ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:    12.48MB/s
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
    Reqs/sec     39568.38   15547.10   93799.64
    Latency        1.26ms     1.68ms   126.77ms
    HTTP codes:
      1xx - 0, 2xx - 92708, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7292
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7292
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
    Reqs/sec     50986.43   15832.21   89394.94
    Latency        0.98ms     1.35ms   110.50ms
    HTTP codes:
      1xx - 0, 2xx - 96472, 3xx - 0, 4xx - 0, 5xx - 0
      others - 3528
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 3528
    Throughput:    11.26MB/s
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
    Reqs/sec    101200.42    4603.16  106818.56
    Latency      492.60us   138.94us     8.23ms
    HTTP codes:
      1xx - 0, 2xx - 97278, 3xx - 0, 4xx - 0, 5xx - 0
      others - 2722
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 2722
    Throughput:    15.57MB/s
  ```


