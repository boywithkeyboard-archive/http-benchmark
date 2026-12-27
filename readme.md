## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `69748` | `4287` | `87581` |
| **82%** | [Hyper Express](#hyper-express) | `57284` | `3161` | `63647` |
| **33%** | [Node (Default)](#node-default) | `23035` | `7880` | `76558` |
| **29%** | [Fastify](#fastify) | `20379` | `5180` | `35296` |
| **25%** | [Hono](#hono) | `17126` | `4552` | `28010` |
| **23%** | [Koa](#koa) | `16165` | `7468` | `71441` |
| **11%** | [Carbon](#carbon) | `7639` | `1377` | `10301` |
| **9%** | [Express](#express) | `6038` | `969` | `8227` |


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
    Reqs/sec      8260.35    5812.58   64911.11
    Latency        6.04ms     4.42ms   375.17ms
    HTTP codes:
      1xx - 0, 2xx - 90849, 3xx - 0, 4xx - 0, 5xx - 0
      others - 9151
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 9151
    Throughput:     1.70MB/s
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
    Reqs/sec      6097.05    1026.28    8201.59
    Latency        8.20ms     3.74ms   358.51ms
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
    Reqs/sec     21136.36    5953.14   33346.02
    Latency        2.36ms     2.08ms   187.20ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     4.79MB/s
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
    Reqs/sec     16628.47    4610.18   28680.42
    Latency        3.00ms     2.30ms   203.02ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     3.76MB/s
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
    Reqs/sec     57112.54    3227.33   66527.42
    Latency        0.87ms    93.66us     3.65ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     8.11MB/s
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
    Reqs/sec     16227.58    7486.07   68286.75
    Latency        3.07ms     2.47ms   214.59ms
    HTTP codes:
      1xx - 0, 2xx - 92688, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7312
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7312
    Throughput:     3.40MB/s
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
    Reqs/sec     22975.59    7176.72   61115.54
    Latency        2.17ms     2.00ms   172.54ms
    HTTP codes:
      1xx - 0, 2xx - 97577, 3xx - 0, 4xx - 0, 5xx - 0
      others - 2423
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 2423
    Throughput:     5.13MB/s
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
    Reqs/sec     69601.55    4115.36   83168.04
    Latency      714.83us   191.54us     9.58ms
    HTTP codes:
      1xx - 0, 2xx - 96601, 3xx - 0, 4xx - 0, 5xx - 0
      others - 3399
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 3399
    Throughput:    10.64MB/s
  ```


