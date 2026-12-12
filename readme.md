## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `102325` | `2319` | `108783` |
| **86%** | [Hyper Express](#hyper-express) | `88062` | `4108` | `91159` |
| **49%** | [Node (Default)](#node-default) | `50030` | `16279` | `83806` |
| **47%** | [Fastify](#fastify) | `47932` | `15767` | `65238` |
| **38%** | [Koa](#koa) | `39188` | `17451` | `108439` |
| **38%** | [Hono](#hono) | `38850` | `14344` | `61390` |
| **12%** | [Carbon](#carbon) | `11804` | `2549` | `17353` |
| **9%** | [Express](#express) | `9299` | `1847` | `13446` |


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
    Reqs/sec     13075.58    8485.76   98253.47
    Latency        3.81ms     3.47ms   290.88ms
    HTTP codes:
      1xx - 0, 2xx - 91765, 3xx - 0, 4xx - 0, 5xx - 0
      others - 8235
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 8235
    Throughput:     2.73MB/s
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
    Reqs/sec     10344.95    8609.84  106435.13
    Latency        4.82ms     2.94ms   268.75ms
    HTTP codes:
      1xx - 0, 2xx - 89767, 3xx - 0, 4xx - 0, 5xx - 0
      others - 10233
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 10233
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
    Reqs/sec     45173.05   15516.46   67161.20
    Latency        1.11ms     1.43ms   123.57ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:    10.21MB/s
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
    Reqs/sec     43502.83   15186.72   60438.46
    Latency        1.15ms     1.54ms   134.36ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     9.82MB/s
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
    Reqs/sec     88077.71    4393.99   96057.68
    Latency      566.27us    49.43us     2.64ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:    12.51MB/s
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
    Reqs/sec     39556.32   15920.21   91381.63
    Latency        1.26ms     1.78ms   151.82ms
    HTTP codes:
      1xx - 0, 2xx - 91976, 3xx - 0, 4xx - 0, 5xx - 0
      others - 8024
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 8024
    Throughput:     8.22MB/s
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
    Reqs/sec     46560.07   14452.87  104695.25
    Latency        1.07ms     1.30ms   108.97ms
    HTTP codes:
      1xx - 0, 2xx - 95869, 3xx - 0, 4xx - 0, 5xx - 0
      others - 4131
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 4131
    Throughput:    10.21MB/s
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
    Reqs/sec    101543.33    3128.62  106778.45
    Latency      489.77us   158.16us     9.50ms
    HTTP codes:
      1xx - 0, 2xx - 94555, 3xx - 0, 4xx - 0, 5xx - 0
      others - 5445
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 5445
    Throughput:    15.19MB/s
  ```


