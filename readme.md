## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `101278` | `3317` | `106702` |
| **86%** | [Hyper Express](#hyper-express) | `87313` | `4214` | `94406` |
| **46%** | [Fastify](#fastify) | `46365` | `16015` | `65700` |
| **45%** | [Node (Default)](#node-default) | `45670` | `14538` | `70871` |
| **41%** | [Hono](#hono) | `41802` | `14714` | `59219` |
| **36%** | [Koa](#koa) | `35972` | `15534` | `91302` |
| **11%** | [Carbon](#carbon) | `11377` | `2235` | `17154` |
| **9%** | [Express](#express) | `9594` | `2042` | `13809` |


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
    Reqs/sec     11749.37    6504.66   84149.76
    Latency        4.25ms     3.40ms   291.61ms
    HTTP codes:
      1xx - 0, 2xx - 94067, 3xx - 0, 4xx - 0, 5xx - 0
      others - 5933
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 5933
    Throughput:     2.51MB/s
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
    Reqs/sec     10386.10    9020.58   94405.91
    Latency        4.80ms     2.99ms   271.42ms
    HTTP codes:
      1xx - 0, 2xx - 88824, 3xx - 0, 4xx - 0, 5xx - 0
      others - 11176
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 11176
    Throughput:     2.64MB/s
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
    Reqs/sec     44731.69   15777.30   66622.97
    Latency        1.12ms     1.43ms   128.38ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:    10.11MB/s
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
    Reqs/sec     43268.97   15387.06   61119.93
    Latency        1.16ms     1.52ms   135.39ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     9.76MB/s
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
    Reqs/sec     86402.56    5801.71   89286.10
    Latency      577.30us    74.25us     3.38ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:    12.27MB/s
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
    Reqs/sec     38660.81   14858.18   92951.59
    Latency        1.29ms     1.73ms   147.57ms
    HTTP codes:
      1xx - 0, 2xx - 93007, 3xx - 0, 4xx - 0, 5xx - 0
      others - 6993
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 6993
    Throughput:     8.14MB/s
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
    Reqs/sec     50679.79   16161.90   83056.60
    Latency        0.98ms     1.27ms   107.51ms
    HTTP codes:
      1xx - 0, 2xx - 96560, 3xx - 0, 4xx - 0, 5xx - 0
      others - 3440
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 3440
    Throughput:    11.20MB/s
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
    Reqs/sec    100071.66    3804.28  107640.58
    Latency      497.74us   146.61us     9.87ms
    HTTP codes:
      1xx - 0, 2xx - 97072, 3xx - 0, 4xx - 0, 5xx - 0
      others - 2928
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 2928
    Throughput:    15.37MB/s
  ```


