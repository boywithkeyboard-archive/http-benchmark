## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `69162` | `4132` | `85088` |
| **83%** | [Hyper Express](#hyper-express) | `57495` | `3654` | `65685` |
| **38%** | [Node (Default)](#node-default) | `26446` | `9710` | `73984` |
| **34%** | [Fastify](#fastify) | `23747` | `7491` | `34039` |
| **27%** | [Hono](#hono) | `18428` | `5832` | `28590` |
| **25%** | [Koa](#koa) | `17014` | `7552` | `65038` |
| **11%** | [Carbon](#carbon) | `7816` | `1415` | `11058` |
| **9%** | [Express](#express) | `6078` | `988` | `8170` |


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
    Reqs/sec      8383.44    5344.31   76625.15
    Latency        5.94ms     4.41ms   376.98ms
    HTTP codes:
      1xx - 0, 2xx - 92268, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7732
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7732
    Throughput:     1.76MB/s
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
    Reqs/sec      6235.99    1049.83    8274.97
    Latency        8.01ms     3.63ms   351.06ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     1.78MB/s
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
    Reqs/sec     23818.70    7531.55   34432.11
    Latency        2.10ms     2.00ms   179.41ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     5.40MB/s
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
    Reqs/sec     17858.68    5322.28   28932.19
    Latency        2.80ms     2.15ms   191.94ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     4.04MB/s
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
    Reqs/sec     56916.60    3220.28   65304.01
    Latency        0.88ms    97.31us     5.40ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     8.08MB/s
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
    Reqs/sec     17324.22    7446.73   61951.29
    Latency        2.88ms     2.45ms   210.44ms
    HTTP codes:
      1xx - 0, 2xx - 93476, 3xx - 0, 4xx - 0, 5xx - 0
      others - 6524
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 6524
    Throughput:     3.67MB/s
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
    Reqs/sec     23992.07    8778.03   73471.47
    Latency        2.08ms     1.91ms   163.14ms
    HTTP codes:
      1xx - 0, 2xx - 95597, 3xx - 0, 4xx - 0, 5xx - 0
      others - 4403
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 4403
    Throughput:     5.26MB/s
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
    Reqs/sec     68689.81    2986.81   78825.50
    Latency      725.16us   211.44us    10.55ms
    HTTP codes:
      1xx - 0, 2xx - 96010, 3xx - 0, 4xx - 0, 5xx - 0
      others - 3990
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 3990
    Throughput:    10.44MB/s
  ```


