## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `70855` | `4300` | `83348` |
| **82%** | [Hyper Express](#hyper-express) | `58229` | `3500` | `64052` |
| **35%** | [Node (Default)](#node-default) | `24902` | `8738` | `72653` |
| **33%** | [Fastify](#fastify) | `23164` | `7726` | `34443` |
| **27%** | [Koa](#koa) | `19100` | `9910` | `79394` |
| **27%** | [Hono](#hono) | `19008` | `5642` | `28429` |
| **11%** | [Carbon](#carbon) | `7963` | `1583` | `10680` |
| **8%** | [Express](#express) | `5989` | `983` | `8327` |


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
    Reqs/sec      8557.33    5792.04   70921.43
    Latency        5.83ms     4.52ms   384.37ms
    HTTP codes:
      1xx - 0, 2xx - 91148, 3xx - 0, 4xx - 0, 5xx - 0
      others - 8852
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 8852
    Throughput:     1.77MB/s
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
    Reqs/sec      6095.91    1052.71    8217.77
    Latency        8.20ms     3.98ms   376.98ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     1.74MB/s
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
    Reqs/sec     24390.77    7986.77   34707.53
    Latency        2.05ms     2.06ms   184.95ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     5.53MB/s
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
    Reqs/sec     19334.60    5542.27   30459.56
    Latency        2.59ms     2.26ms   197.38ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     4.36MB/s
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
    Reqs/sec     58246.85    3419.82   65257.82
    Latency        0.86ms    89.43us     3.17ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     8.27MB/s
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
    Reqs/sec     17939.73    8198.39   65905.22
    Latency        2.78ms     2.48ms   218.55ms
    HTTP codes:
      1xx - 0, 2xx - 92082, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7918
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7918
    Throughput:     3.74MB/s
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
    Reqs/sec     26677.18    8945.83   67277.62
    Latency        1.87ms     2.16ms   182.81ms
    HTTP codes:
      1xx - 0, 2xx - 96482, 3xx - 0, 4xx - 0, 5xx - 0
      others - 3518
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 3518
    Throughput:     5.89MB/s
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
    Reqs/sec     70265.40    3749.42   78681.72
    Latency      709.34us   205.70us     9.89ms
    HTTP codes:
      1xx - 0, 2xx - 95569, 3xx - 0, 4xx - 0, 5xx - 0
      others - 4431
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 4431
    Throughput:    10.62MB/s
  ```


