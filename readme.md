## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `104732` | `4543` | `115064` |
| **88%** | [Hyper Express](#hyper-express) | `92083` | `5741` | `111283` |
| **46%** | [Node (Default)](#node-default) | `48263` | `16095` | `89986` |
| **43%** | [Fastify](#fastify) | `44658` | `14189` | `66837` |
| **42%** | [Hono](#hono) | `43660` | `13987` | `60355` |
| **36%** | [Koa](#koa) | `37706` | `15128` | `97896` |
| **11%** | [Carbon](#carbon) | `12011` | `2803` | `17445` |
| **9%** | [Express](#express) | `9532` | `1984` | `13692` |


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
    Reqs/sec     12379.99    8340.70   95297.05
    Latency        4.02ms     3.46ms   293.16ms
    HTTP codes:
      1xx - 0, 2xx - 91361, 3xx - 0, 4xx - 0, 5xx - 0
      others - 8639
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 8639
    Throughput:     2.58MB/s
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
    Reqs/sec     10239.60    8055.56   91264.12
    Latency        4.87ms     2.95ms   270.52ms
    HTTP codes:
      1xx - 0, 2xx - 90796, 3xx - 0, 4xx - 0, 5xx - 0
      others - 9204
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 9193
      dial tcp 127.0.0.1:3000: connect: connection reset by peer - 11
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
    Reqs/sec     47705.50   16177.27   67131.15
    Latency        1.05ms     1.44ms   127.33ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:    10.79MB/s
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
    Reqs/sec     41324.87   13799.18   60135.52
    Latency        1.21ms     1.50ms   133.35ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     9.33MB/s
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
    Reqs/sec     90219.97    5825.03   97859.69
    Latency      552.81us    63.68us     2.77ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:    12.81MB/s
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
    Reqs/sec     39307.82   15765.22   93340.05
    Latency        1.27ms     1.70ms   144.90ms
    HTTP codes:
      1xx - 0, 2xx - 92663, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7337
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7337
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
    Reqs/sec     46759.17   17114.56  109393.25
    Latency        1.07ms     1.39ms   110.51ms
    HTTP codes:
      1xx - 0, 2xx - 94430, 3xx - 0, 4xx - 0, 5xx - 0
      others - 5570
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 5570
    Throughput:    10.12MB/s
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
    Reqs/sec    105128.05    3492.01  110854.93
    Latency      473.64us   110.68us     7.19ms
    HTTP codes:
      1xx - 0, 2xx - 96749, 3xx - 0, 4xx - 0, 5xx - 0
      others - 3251
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 3251
    Throughput:    16.10MB/s
  ```


