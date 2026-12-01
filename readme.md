## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `97938` | `8305` | `107744` |
| **90%** | [Hyper Express](#hyper-express) | `87876` | `3908` | `91224` |
| **47%** | [Node (Default)](#node-default) | `45770` | `15275` | `107432` |
| **46%** | [Fastify](#fastify) | `45053` | `16681` | `66200` |
| **41%** | [Hono](#hono) | `40293` | `15034` | `59212` |
| **35%** | [Koa](#koa) | `34586` | `14520` | `98372` |
| **12%** | [Carbon](#carbon) | `11411` | `2363` | `17045` |
| **10%** | [Express](#express) | `9418` | `1938` | `13720` |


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
    Reqs/sec     12877.42    9813.35  102699.72
    Latency        3.87ms     3.49ms   298.08ms
    HTTP codes:
      1xx - 0, 2xx - 89430, 3xx - 0, 4xx - 0, 5xx - 0
      others - 10570
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 10570
    Throughput:     2.62MB/s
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
    Reqs/sec     10183.68    8501.89   91728.16
    Latency        4.90ms     2.91ms   262.80ms
    HTTP codes:
      1xx - 0, 2xx - 89467, 3xx - 0, 4xx - 0, 5xx - 0
      others - 10533
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 10533
    Throughput:     2.61MB/s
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
    Reqs/sec     47226.15   16095.27   65531.49
    Latency        1.06ms     1.52ms   133.13ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:    10.71MB/s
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
    Reqs/sec     42732.01   15006.02   61390.82
    Latency        1.17ms     1.64ms   142.15ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     9.65MB/s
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
    Reqs/sec     88148.08    4128.60   91902.99
    Latency      565.62us    52.34us     2.51ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:    12.52MB/s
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
    Reqs/sec     39201.84   17014.14  116126.29
    Latency        1.27ms     1.82ms   154.52ms
    HTTP codes:
      1xx - 0, 2xx - 89632, 3xx - 0, 4xx - 0, 5xx - 0
      others - 10368
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 10368
    Throughput:     7.94MB/s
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
    Reqs/sec     49035.85   17731.45  105118.66
    Latency        1.02ms     1.35ms   111.50ms
    HTTP codes:
      1xx - 0, 2xx - 93924, 3xx - 0, 4xx - 0, 5xx - 0
      others - 6076
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 6076
    Throughput:    10.52MB/s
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
    Reqs/sec    101191.23    2980.57  111199.76
    Latency      491.56us   142.23us     9.04ms
    HTTP codes:
      1xx - 0, 2xx - 94933, 3xx - 0, 4xx - 0, 5xx - 0
      others - 5067
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 5067
    Throughput:    15.21MB/s
  ```


