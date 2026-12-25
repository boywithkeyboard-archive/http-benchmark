## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `136493` | `6856` | `150309` |
| **85%** | [Hyper Express](#hyper-express) | `115842` | `7993` | `127090` |
| **32%** | [Node (Default)](#node-default) | `43605` | `11060` | `116466` |
| **29%** | [Fastify](#fastify) | `39697` | `6738` | `51595` |
| **28%** | [Koa](#koa) | `37568` | `16045` | `122897` |
| **27%** | [Hono](#hono) | `37503` | `7104` | `49810` |
| **12%** | [Carbon](#carbon) | `16735` | `4247` | `25455` |
| **9%** | [Express](#express) | `11636` | `2098` | `17761` |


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
    Reqs/sec     18544.39   14715.08  136319.62
    Latency        2.69ms     3.68ms   302.24ms
    HTTP codes:
      1xx - 0, 2xx - 86464, 3xx - 0, 4xx - 0, 5xx - 0
      others - 13536
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 13536
    Throughput:     3.65MB/s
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
    Reqs/sec     13999.31   16014.65  138119.58
    Latency        3.56ms     2.85ms   254.75ms
    HTTP codes:
      1xx - 0, 2xx - 81660, 3xx - 0, 4xx - 0, 5xx - 0
      others - 18340
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 18317
      dial tcp 127.0.0.1:3000: connect: connection reset by peer - 23
    Throughput:     3.28MB/s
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
    Reqs/sec     46196.87   20563.98  126518.29
    Latency        1.08ms     1.26ms    91.95ms
    HTTP codes:
      1xx - 0, 2xx - 77478, 3xx - 0, 4xx - 0, 5xx - 0
      others - 22522
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 22519
      dial tcp 127.0.0.1:3000: connect: connection reset by peer - 3
    Throughput:     8.13MB/s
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
    Reqs/sec     39021.35   12270.55  100176.60
    Latency        1.28ms     1.61ms   133.82ms
    HTTP codes:
      1xx - 0, 2xx - 91943, 3xx - 0, 4xx - 0, 5xx - 0
      others - 8057
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 8057
    Throughput:     8.13MB/s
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
    Reqs/sec    117264.46    8675.04  126105.93
    Latency      423.86us   221.66us     8.99ms
    HTTP codes:
      1xx - 0, 2xx - 91956, 3xx - 0, 4xx - 0, 5xx - 0
      others - 8044
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 8044
    Throughput:    15.32MB/s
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
    Reqs/sec     39136.07   18298.40  132020.10
    Latency        1.27ms     1.36ms   108.36ms
    HTTP codes:
      1xx - 0, 2xx - 87878, 3xx - 0, 4xx - 0, 5xx - 0
      others - 12122
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 12122
    Throughput:     7.79MB/s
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
    Reqs/sec     44389.36   16855.17  143814.36
    Latency        1.12ms     1.12ms    82.13ms
    HTTP codes:
      1xx - 0, 2xx - 90334, 3xx - 0, 4xx - 0, 5xx - 0
      others - 9666
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 9666
    Throughput:     9.22MB/s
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
    Reqs/sec    135732.68    5725.27  148904.65
    Latency      365.57us   151.58us     9.18ms
    HTTP codes:
      1xx - 0, 2xx - 93445, 3xx - 0, 4xx - 0, 5xx - 0
      others - 6555
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 6555
    Throughput:    20.08MB/s
  ```


