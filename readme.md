## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `124153` | `4367` | `129365` |
| **90%** | [Hyper Express](#hyper-express) | `112331` | `5386` | `116038` |
| **53%** | [Node (Default)](#node-default) | `65974` | `16958` | `126149` |
| **53%** | [Fastify](#fastify) | `65917` | `16666` | `82574` |
| **50%** | [Hono](#hono) | `62283` | `17088` | `81731` |
| **46%** | [Koa](#koa) | `56521` | `19792` | `114364` |
| **21%** | [Carbon](#carbon) | `25464` | `7316` | `38172` |
| **14%** | [Express](#express) | `17372` | `3695` | `25116` |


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
    Reqs/sec     27331.35   15353.49  115326.72
    Latency        1.82ms     2.96ms   249.67ms
    HTTP codes:
      1xx - 0, 2xx - 89325, 3xx - 0, 4xx - 0, 5xx - 0
      others - 10675
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 10675
    Throughput:     5.55MB/s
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
    Reqs/sec     18103.92   12842.78  121688.89
    Latency        2.76ms     2.24ms   187.51ms
    HTTP codes:
      1xx - 0, 2xx - 89227, 3xx - 0, 4xx - 0, 5xx - 0
      others - 10773
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 10773
    Throughput:     4.63MB/s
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
    Reqs/sec     67593.91   19495.61  115502.18
    Latency      736.41us     1.03ms    81.22ms
    HTTP codes:
      1xx - 0, 2xx - 84955, 3xx - 0, 4xx - 0, 5xx - 0
      others - 15045
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 15045
    Throughput:    13.04MB/s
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
    Reqs/sec     64571.22   20655.67  126377.57
    Latency      771.94us     1.30ms   100.93ms
    HTTP codes:
      1xx - 0, 2xx - 89415, 3xx - 0, 4xx - 0, 5xx - 0
      others - 10585
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 10585
    Throughput:    13.05MB/s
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
    Reqs/sec    113938.71    7485.41  121842.55
    Latency      437.02us   231.59us    12.84ms
    HTTP codes:
      1xx - 0, 2xx - 92301, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7699
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7699
    Throughput:    14.95MB/s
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
    Reqs/sec     59740.97   21818.15  132106.03
    Latency      831.46us     1.08ms    93.45ms
    HTTP codes:
      1xx - 0, 2xx - 88005, 3xx - 0, 4xx - 0, 5xx - 0
      others - 11995
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 11995
    Throughput:    11.91MB/s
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
    Reqs/sec     69964.65   18007.42  119255.06
    Latency      712.79us     0.91ms    76.27ms
    HTTP codes:
      1xx - 0, 2xx - 95507, 3xx - 0, 4xx - 0, 5xx - 0
      others - 4493
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 4493
    Throughput:    15.29MB/s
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
    Reqs/sec    121846.63    5384.61  127024.05
    Latency      407.74us   116.54us     6.45ms
    HTTP codes:
      1xx - 0, 2xx - 95844, 3xx - 0, 4xx - 0, 5xx - 0
      others - 4156
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 4156
    Throughput:    18.49MB/s
  ```


