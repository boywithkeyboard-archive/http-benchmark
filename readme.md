## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `191066` | `10821` | `206159` |
| **86%** | [Hyper Express](#hyper-express) | `164728` | `12998` | `171194` |
| **39%** | [Node (Default)](#node-default) | `74875` | `16647` | `158497` |
| **37%** | [Fastify](#fastify) | `70617` | `14187` | `84623` |
| **36%** | [Hono](#hono) | `68053` | `16335` | `84288` |
| **34%** | [Koa](#koa) | `65376` | `24242` | `170540` |
| **14%** | [Carbon](#carbon) | `27649` | `6396` | `35856` |
| **10%** | [Express](#express) | `18462` | `3109` | `23022` |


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
    Reqs/sec     31833.72   21571.42  175518.92
    Latency        1.57ms     2.68ms   213.18ms
    HTTP codes:
      1xx - 0, 2xx - 86199, 3xx - 0, 4xx - 0, 5xx - 0
      others - 13801
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 13801
    Throughput:     6.24MB/s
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
    Reqs/sec     21026.55   19739.00  170248.43
    Latency        2.37ms     1.98ms   176.41ms
    HTTP codes:
      1xx - 0, 2xx - 84369, 3xx - 0, 4xx - 0, 5xx - 0
      others - 15631
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 15631
    Throughput:     5.09MB/s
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
    Reqs/sec     82616.12   33060.01  175662.38
    Latency      600.02us     0.93ms    68.70ms
    HTTP codes:
      1xx - 0, 2xx - 73781, 3xx - 0, 4xx - 0, 5xx - 0
      others - 26219
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 26219
    Throughput:    13.87MB/s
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
    Reqs/sec     70342.26   27696.47  178556.49
    Latency      707.50us     0.96ms    70.56ms
    HTTP codes:
      1xx - 0, 2xx - 86896, 3xx - 0, 4xx - 0, 5xx - 0
      others - 13104
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 13104
    Throughput:    13.83MB/s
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
    Reqs/sec    169611.17    9935.21  174856.36
    Latency      292.49us   182.14us     8.29ms
    HTTP codes:
      1xx - 0, 2xx - 88648, 3xx - 0, 4xx - 0, 5xx - 0
      others - 11352
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 11352
    Throughput:    21.35MB/s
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
    Reqs/sec     67748.67   28062.80  179053.38
    Latency      735.00us     0.99ms    74.71ms
    HTTP codes:
      1xx - 0, 2xx - 86154, 3xx - 0, 4xx - 0, 5xx - 0
      others - 13846
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 13846
    Throughput:    13.21MB/s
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
    Reqs/sec     74641.34   17329.29  163433.23
    Latency      666.50us   778.06us    58.93ms
    HTTP codes:
      1xx - 0, 2xx - 95526, 3xx - 0, 4xx - 0, 5xx - 0
      others - 4474
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 4474
    Throughput:    16.35MB/s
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
    Reqs/sec    193138.11    8584.39  202472.68
    Latency      256.65us   116.88us     6.91ms
    HTTP codes:
      1xx - 0, 2xx - 95333, 3xx - 0, 4xx - 0, 5xx - 0
      others - 4667
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 4667
    Throughput:    29.13MB/s
  ```


