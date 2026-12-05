## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `194188` | `10117` | `206618` |
| **87%** | [Hyper Express](#hyper-express) | `168485` | `10741` | `176511` |
| **39%** | [Node (Default)](#node-default) | `76120` | `21215` | `165341` |
| **38%** | [Fastify](#fastify) | `74615` | `16424` | `91566` |
| **35%** | [Hono](#hono) | `67667` | `15451` | `85229` |
| **34%** | [Koa](#koa) | `66689` | `26422` | `182788` |
| **15%** | [Carbon](#carbon) | `28305` | `6245` | `35682` |
| **9%** | [Express](#express) | `18334` | `3195` | `23112` |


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
    Reqs/sec     29719.83   18855.54  168734.66
    Latency        1.68ms     2.64ms   210.38ms
    HTTP codes:
      1xx - 0, 2xx - 88673, 3xx - 0, 4xx - 0, 5xx - 0
      others - 11327
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 11327
    Throughput:     5.99MB/s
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
    Reqs/sec     20477.60   16281.99  160504.37
    Latency        2.41ms     2.03ms   177.07ms
    HTTP codes:
      1xx - 0, 2xx - 87575, 3xx - 0, 4xx - 0, 5xx - 0
      others - 12425
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 12425
    Throughput:     5.18MB/s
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
    Reqs/sec     83089.60   33939.63  174856.83
    Latency      598.61us   595.67us    47.24ms
    HTTP codes:
      1xx - 0, 2xx - 74481, 3xx - 0, 4xx - 0, 5xx - 0
      others - 25519
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 25519
    Throughput:    14.06MB/s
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
    Reqs/sec     70960.43   24947.68  175456.49
    Latency      701.12us     0.96ms    74.06ms
    HTTP codes:
      1xx - 0, 2xx - 88735, 3xx - 0, 4xx - 0, 5xx - 0
      others - 11265
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 11265
    Throughput:    14.25MB/s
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
    Reqs/sec    165504.82   11380.53  172882.69
    Latency      298.65us   167.09us     5.88ms
    HTTP codes:
      1xx - 0, 2xx - 89729, 3xx - 0, 4xx - 0, 5xx - 0
      others - 10271
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 10271
    Throughput:    21.16MB/s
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
    Reqs/sec     66394.20   24642.32  173679.68
    Latency      750.91us     0.96ms    75.51ms
    HTTP codes:
      1xx - 0, 2xx - 88486, 3xx - 0, 4xx - 0, 5xx - 0
      others - 11514
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 11514
    Throughput:    13.28MB/s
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
    Reqs/sec     74135.02   17877.62  157850.46
    Latency      670.41us   729.85us    58.70ms
    HTTP codes:
      1xx - 0, 2xx - 95255, 3xx - 0, 4xx - 0, 5xx - 0
      others - 4745
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 4745
    Throughput:    16.21MB/s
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
    Reqs/sec    194986.35    9477.88  206286.74
    Latency      254.42us   139.52us     6.41ms
    HTTP codes:
      1xx - 0, 2xx - 92207, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7793
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7793
    Throughput:    28.43MB/s
  ```


