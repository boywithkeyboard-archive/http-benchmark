## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `68881` | `4300` | `81265` |
| **82%** | [Hyper Express](#hyper-express) | `56203` | `3308` | `65839` |
| **37%** | [Node (Default)](#node-default) | `25710` | `9013` | `73427` |
| **34%** | [Fastify](#fastify) | `23646` | `7436` | `33752` |
| **27%** | [Hono](#hono) | `18815` | `5807` | `28768` |
| **26%** | [Koa](#koa) | `17662` | `8213` | `74836` |
| **12%** | [Carbon](#carbon) | `7962` | `1507` | `10345` |
| **9%** | [Express](#express) | `6112` | `1047` | `8272` |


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
    Reqs/sec      8480.48    5877.17   73936.38
    Latency        5.88ms     4.51ms   383.69ms
    HTTP codes:
      1xx - 0, 2xx - 91268, 3xx - 0, 4xx - 0, 5xx - 0
      others - 8732
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 8732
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
    Reqs/sec      6132.48    1029.06    8259.90
    Latency        8.15ms     3.79ms   361.93ms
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
    Reqs/sec     22443.72    6921.28   32568.77
    Latency        2.23ms     2.16ms   192.10ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     5.09MB/s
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
    Reqs/sec     19410.23    6160.29   28618.43
    Latency        2.57ms     2.30ms   201.43ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     4.39MB/s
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
    Reqs/sec     56206.29    2697.06   62572.61
    Latency        0.89ms    85.65us     3.58ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     7.98MB/s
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
    Reqs/sec     17418.13    7631.90   65721.36
    Latency        2.86ms     2.25ms   198.29ms
    HTTP codes:
      1xx - 0, 2xx - 93107, 3xx - 0, 4xx - 0, 5xx - 0
      others - 6893
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 6893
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
    Reqs/sec     23979.94    8362.48   70188.94
    Latency        2.08ms     1.83ms   159.90ms
    HTTP codes:
      1xx - 0, 2xx - 95649, 3xx - 0, 4xx - 0, 5xx - 0
      others - 4351
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 4351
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
    Reqs/sec     68281.35    4347.80   86318.93
    Latency      729.30us   152.74us     6.22ms
    HTTP codes:
      1xx - 0, 2xx - 97541, 3xx - 0, 4xx - 0, 5xx - 0
      others - 2459
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 2459
    Throughput:    10.54MB/s
  ```


