## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `101503` | `3132` | `110272` |
| **88%** | [Hyper Express](#hyper-express) | `88934` | `4529` | `92049` |
| **44%** | [Fastify](#fastify) | `44468` | `16115` | `68591` |
| **43%** | [Node (Default)](#node-default) | `43933` | `14348` | `86114` |
| **41%** | [Koa](#koa) | `41526` | `17132` | `104706` |
| **39%** | [Hono](#hono) | `39424` | `12944` | `58206` |
| **11%** | [Carbon](#carbon) | `11413` | `2498` | `17382` |
| **9%** | [Express](#express) | `9310` | `1946` | `13613` |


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
    Reqs/sec     12339.52    9118.92  105727.71
    Latency        4.04ms     3.40ms   290.70ms
    HTTP codes:
      1xx - 0, 2xx - 90075, 3xx - 0, 4xx - 0, 5xx - 0
      others - 9925
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 9925
    Throughput:     2.53MB/s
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
    Reqs/sec     10302.72    7484.58   86071.93
    Latency        4.84ms     2.93ms   268.62ms
    HTTP codes:
      1xx - 0, 2xx - 91145, 3xx - 0, 4xx - 0, 5xx - 0
      others - 8855
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 8855
    Throughput:     2.69MB/s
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
    Reqs/sec     44445.24   13143.54   66712.55
    Latency        1.12ms     1.43ms   127.74ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:    10.08MB/s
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
    Reqs/sec     43855.36   15640.53   60400.99
    Latency        1.14ms     1.62ms   140.78ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     9.88MB/s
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
    Reqs/sec     89376.16    4149.16   93413.38
    Latency      557.82us    44.09us     2.34ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:    12.70MB/s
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
    Reqs/sec     40309.06   17263.31   95816.94
    Latency        1.23ms     1.82ms   154.07ms
    HTTP codes:
      1xx - 0, 2xx - 91987, 3xx - 0, 4xx - 0, 5xx - 0
      others - 8013
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 8013
    Throughput:     8.39MB/s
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
    Reqs/sec     46390.68   15629.28  109102.20
    Latency        1.07ms     1.31ms   110.51ms
    HTTP codes:
      1xx - 0, 2xx - 95375, 3xx - 0, 4xx - 0, 5xx - 0
      others - 4625
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 4625
    Throughput:    10.14MB/s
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
    Reqs/sec    100664.66    3661.37  106088.26
    Latency      494.78us   244.54us    12.06ms
    HTTP codes:
      1xx - 0, 2xx - 93951, 3xx - 0, 4xx - 0, 5xx - 0
      others - 6049
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 6049
    Throughput:    14.97MB/s
  ```


