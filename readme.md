## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `67000` | `3189` | `74281` |
| **88%** | [Hyper Express](#hyper-express) | `58830` | `2358` | `61860` |
| **49%** | [Node (Default)](#node-default) | `33127` | `10555` | `57906` |
| **48%** | [Fastify](#fastify) | `32343` | `10343` | `44601` |
| **37%** | [Koa](#koa) | `25098` | `11038` | `68719` |
| **37%** | [Hono](#hono) | `24824` | `8096` | `39309` |
| **12%** | [Carbon](#carbon) | `8062` | `1973` | `12015` |
| **10%** | [Express](#express) | `6510` | `1410` | `9543` |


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
    Reqs/sec      9606.41    7890.99   77404.48
    Latency        5.19ms     4.81ms   410.55ms
    HTTP codes:
      1xx - 0, 2xx - 87209, 3xx - 0, 4xx - 0, 5xx - 0
      others - 12791
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 12791
    Throughput:     1.91MB/s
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
    Reqs/sec      6566.71    1456.09    9244.35
    Latency        7.61ms     4.08ms   383.97ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     1.88MB/s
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
    Reqs/sec     31752.35   10315.98   45491.61
    Latency        1.57ms     2.17ms   190.62ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     7.20MB/s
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
    Reqs/sec     27832.93   10019.55   39958.26
    Latency        1.79ms     2.38ms   206.16ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     6.29MB/s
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
    Reqs/sec     59054.79    2630.71   63023.84
    Latency      844.68us    76.81us     5.04ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     8.39MB/s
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
    Reqs/sec     26224.95   11175.69   64891.33
    Latency        1.90ms     2.58ms   219.57ms
    HTTP codes:
      1xx - 0, 2xx - 92465, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7535
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7535
    Throughput:     5.48MB/s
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
    Reqs/sec     34209.85   10765.60   71614.76
    Latency        1.46ms     1.99ms   168.53ms
    HTTP codes:
      1xx - 0, 2xx - 96782, 3xx - 0, 4xx - 0, 5xx - 0
      others - 3218
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 3218
    Throughput:     7.58MB/s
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
    Reqs/sec     67788.97    2877.43   79640.87
    Latency      734.75us   230.93us    13.39ms
    HTTP codes:
      1xx - 0, 2xx - 93348, 3xx - 0, 4xx - 0, 5xx - 0
      others - 6652
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 6652
    Throughput:    10.01MB/s
  ```


