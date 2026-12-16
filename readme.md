## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [Hyper Express](#hyper-express) | `121312` | `6562` | `125058` |
| **100%** | [uWS](#uws) | `121103` | `11027` | `131709` |
| **61%** | [Node (Default)](#node-default) | `73396` | `16179` | `121751` |
| **59%** | [Fastify](#fastify) | `70974` | `17600` | `85057` |
| **54%** | [Hono](#hono) | `64944` | `17211` | `84552` |
| **52%** | [Koa](#koa) | `63230` | `19468` | `119910` |
| **23%** | [Carbon](#carbon) | `28110` | `8147` | `39385` |
| **15%** | [Express](#express) | `18076` | `5043` | `25808` |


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
    Reqs/sec     27444.28   14029.04  119397.17
    Latency        1.81ms     2.77ms   233.11ms
    HTTP codes:
      1xx - 0, 2xx - 91146, 3xx - 0, 4xx - 0, 5xx - 0
      others - 8854
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 8854
    Throughput:     5.70MB/s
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
    Reqs/sec     20472.01   13419.10  128193.72
    Latency        2.44ms     2.03ms   182.08ms
    HTTP codes:
      1xx - 0, 2xx - 89483, 3xx - 0, 4xx - 0, 5xx - 0
      others - 10517
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 10517
    Throughput:     5.24MB/s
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
    Reqs/sec     76677.65   23532.20  133149.47
    Latency      650.45us     0.96ms    77.28ms
    HTTP codes:
      1xx - 0, 2xx - 80975, 3xx - 0, 4xx - 0, 5xx - 0
      others - 19025
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 19025
    Throughput:    14.08MB/s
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
    Reqs/sec     70392.85   23098.06  139023.25
    Latency      707.69us     1.11ms    80.72ms
    HTTP codes:
      1xx - 0, 2xx - 88840, 3xx - 0, 4xx - 0, 5xx - 0
      others - 11160
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 11160
    Throughput:    14.15MB/s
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
    Reqs/sec    117404.87    7562.15  133719.62
    Latency      423.73us   177.96us     8.00ms
    HTTP codes:
      1xx - 0, 2xx - 92843, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7157
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7157
    Throughput:    15.49MB/s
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
    Reqs/sec     61345.26   18981.75  117583.36
    Latency      813.19us     1.20ms   100.30ms
    HTTP codes:
      1xx - 0, 2xx - 92474, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7526
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7526
    Throughput:    12.82MB/s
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
    Reqs/sec     73498.72   16057.41  122169.27
    Latency      679.59us   827.36us    65.48ms
    HTTP codes:
      1xx - 0, 2xx - 96012, 3xx - 0, 4xx - 0, 5xx - 0
      others - 3988
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 3988
    Throughput:    16.13MB/s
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
    Reqs/sec    127134.17    5287.79  132110.91
    Latency      389.87us   139.75us     7.50ms
    HTTP codes:
      1xx - 0, 2xx - 96064, 3xx - 0, 4xx - 0, 5xx - 0
      others - 3936
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 3936
    Throughput:    19.32MB/s
  ```


