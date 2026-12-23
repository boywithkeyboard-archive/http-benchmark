## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `120915` | `7044` | `130685` |
| **93%** | [Hyper Express](#hyper-express) | `111961` | `5414` | `117456` |
| **58%** | [Node (Default)](#node-default) | `69563` | `17898` | `133892` |
| **57%** | [Fastify](#fastify) | `68749` | `17107` | `83730` |
| **52%** | [Hono](#hono) | `62655` | `16120` | `79369` |
| **49%** | [Koa](#koa) | `58917` | `18740` | `120848` |
| **20%** | [Carbon](#carbon) | `24124` | `6183` | `36593` |
| **14%** | [Express](#express) | `17401` | `3776` | `24591` |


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
    Reqs/sec     24438.32    9991.22   80699.26
    Latency        2.04ms     2.91ms   238.03ms
    HTTP codes:
      1xx - 0, 2xx - 93718, 3xx - 0, 4xx - 0, 5xx - 0
      others - 6282
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 6282
    Throughput:     5.20MB/s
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
    Reqs/sec     18558.97   10999.96  109276.88
    Latency        2.69ms     2.13ms   192.50ms
    HTTP codes:
      1xx - 0, 2xx - 91449, 3xx - 0, 4xx - 0, 5xx - 0
      others - 8551
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 8551
    Throughput:     4.86MB/s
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
    Reqs/sec     70371.35   21397.10  119661.61
    Latency      707.90us     1.09ms    88.46ms
    HTTP codes:
      1xx - 0, 2xx - 81255, 3xx - 0, 4xx - 0, 5xx - 0
      others - 18745
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 18745
    Throughput:    12.98MB/s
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
    Reqs/sec     66174.35   19046.35  109404.34
    Latency      753.93us     1.18ms    88.16ms
    HTTP codes:
      1xx - 0, 2xx - 92558, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7442
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7442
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
    Reqs/sec    115720.58    5231.25  125485.36
    Latency      430.82us   155.06us     6.41ms
    HTTP codes:
      1xx - 0, 2xx - 92553, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7447
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7447
    Throughput:    15.21MB/s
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
    Reqs/sec     61633.37   20613.36  133698.71
    Latency      808.41us     1.15ms    95.22ms
    HTTP codes:
      1xx - 0, 2xx - 90250, 3xx - 0, 4xx - 0, 5xx - 0
      others - 9750
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 9750
    Throughput:    12.58MB/s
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
    Reqs/sec     68722.82   15552.32  106574.58
    Latency      726.07us     0.98ms    72.18ms
    HTTP codes:
      1xx - 0, 2xx - 97154, 3xx - 0, 4xx - 0, 5xx - 0
      others - 2846
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 2846
    Throughput:    15.28MB/s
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
    Reqs/sec    122671.50    5306.57  127326.88
    Latency      405.33us   101.41us     5.59ms
    HTTP codes:
      1xx - 0, 2xx - 96074, 3xx - 0, 4xx - 0, 5xx - 0
      others - 3926
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 3926
    Throughput:    18.66MB/s
  ```


