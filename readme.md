## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `101253` | `1974` | `104745` |
| **87%** | [Hyper Express](#hyper-express) | `88192` | `4492` | `92825` |
| **50%** | [Node (Default)](#node-default) | `50257` | `15804` | `86577` |
| **48%** | [Fastify](#fastify) | `48187` | `17137` | `68388` |
| **41%** | [Hono](#hono) | `41851` | `14435` | `59719` |
| **37%** | [Koa](#koa) | `37581` | `16042` | `97316` |
| **12%** | [Carbon](#carbon) | `11670` | `2620` | `17406` |
| **9%** | [Express](#express) | `9539` | `1826` | `13452` |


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
    Reqs/sec     13178.53    8949.95  106769.22
    Latency        3.79ms     3.33ms   284.33ms
    HTTP codes:
      1xx - 0, 2xx - 91387, 3xx - 0, 4xx - 0, 5xx - 0
      others - 8613
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 8613
    Throughput:     2.74MB/s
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
    Reqs/sec     11088.26   10333.34  115399.45
    Latency        4.50ms     2.93ms   267.45ms
    HTTP codes:
      1xx - 0, 2xx - 87276, 3xx - 0, 4xx - 0, 5xx - 0
      others - 12724
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 12723
      dial tcp 127.0.0.1:3000: connect: connection reset by peer - 1
    Throughput:     2.77MB/s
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
    Reqs/sec     49733.43   20046.08   92970.33
    Latency        1.00ms     1.62ms   136.33ms
    HTTP codes:
      1xx - 0, 2xx - 81370, 3xx - 0, 4xx - 0, 5xx - 0
      others - 18630
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 18630
    Throughput:     9.21MB/s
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
    Reqs/sec     43129.08   15930.12   90932.32
    Latency        1.15ms     1.56ms   135.37ms
    HTTP codes:
      1xx - 0, 2xx - 93932, 3xx - 0, 4xx - 0, 5xx - 0
      others - 6068
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 6068
    Throughput:     9.17MB/s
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
    Reqs/sec     88399.94    3888.55  106071.75
    Latency      560.40us   179.17us     7.92ms
    HTTP codes:
      1xx - 0, 2xx - 92830, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7170
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7170
    Throughput:    11.67MB/s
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
    Reqs/sec     38780.03   15891.33   99232.53
    Latency        1.29ms     1.69ms   147.08ms
    HTTP codes:
      1xx - 0, 2xx - 90929, 3xx - 0, 4xx - 0, 5xx - 0
      others - 9071
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 9071
    Throughput:     7.97MB/s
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
    Reqs/sec     47893.58   14605.66   91304.23
    Latency        1.04ms     1.30ms   108.81ms
    HTTP codes:
      1xx - 0, 2xx - 97010, 3xx - 0, 4xx - 0, 5xx - 0
      others - 2990
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 2990
    Throughput:    10.64MB/s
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
    Reqs/sec    101977.93    4437.95  121508.25
    Latency      488.44us   169.76us    10.74ms
    HTTP codes:
      1xx - 0, 2xx - 96577, 3xx - 0, 4xx - 0, 5xx - 0
      others - 3423
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 3423
    Throughput:    15.57MB/s
  ```


