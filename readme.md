## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `124427` | `2772` | `131559` |
| **96%** | [Hyper Express](#hyper-express) | `119748` | `6917` | `125378` |
| **59%** | [Node (Default)](#node-default) | `73977` | `17516` | `134221` |
| **57%** | [Fastify](#fastify) | `70368` | `17777` | `88869` |
| **55%** | [Hono](#hono) | `68399` | `17981` | `85067` |
| **52%** | [Koa](#koa) | `64650` | `20440` | `140310` |
| **22%** | [Carbon](#carbon) | `27600` | `8046` | `37916` |
| **14%** | [Express](#express) | `18025` | `3632` | `25451` |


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
    Reqs/sec     28029.84   14870.64  128540.36
    Latency        1.78ms     2.78ms   233.21ms
    HTTP codes:
      1xx - 0, 2xx - 91038, 3xx - 0, 4xx - 0, 5xx - 0
      others - 8962
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 8962
    Throughput:     5.80MB/s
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
    Reqs/sec     21071.30   13949.73  126817.20
    Latency        2.37ms     2.25ms   198.37ms
    HTTP codes:
      1xx - 0, 2xx - 89442, 3xx - 0, 4xx - 0, 5xx - 0
      others - 10558
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 10558
    Throughput:     5.40MB/s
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
    Reqs/sec     77048.96   23512.93  135259.29
    Latency      646.34us     0.89ms    62.54ms
    HTTP codes:
      1xx - 0, 2xx - 81131, 3xx - 0, 4xx - 0, 5xx - 0
      others - 18869
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 18869
    Throughput:    14.19MB/s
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
    Reqs/sec     71338.73   21514.77  137603.12
    Latency      698.90us     1.03ms    81.32ms
    HTTP codes:
      1xx - 0, 2xx - 91919, 3xx - 0, 4xx - 0, 5xx - 0
      others - 8081
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 8081
    Throughput:    14.82MB/s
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
    Reqs/sec    120823.80   11946.20  135042.07
    Latency      410.84us   187.23us     9.92ms
    HTTP codes:
      1xx - 0, 2xx - 91093, 3xx - 0, 4xx - 0, 5xx - 0
      others - 8907
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 8907
    Throughput:    15.64MB/s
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
    Reqs/sec     65416.91   19850.31  119630.46
    Latency      762.33us     0.95ms    77.62ms
    HTTP codes:
      1xx - 0, 2xx - 93311, 3xx - 0, 4xx - 0, 5xx - 0
      others - 6689
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 6689
    Throughput:    13.79MB/s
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
    Reqs/sec     74358.59   16599.22  117949.65
    Latency      672.01us   774.58us    55.42ms
    HTTP codes:
      1xx - 0, 2xx - 96959, 3xx - 0, 4xx - 0, 5xx - 0
      others - 3041
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 3041
    Throughput:    16.48MB/s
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
    Reqs/sec    125423.23    2834.37  133044.83
    Latency      396.33us   128.79us     6.49ms
    HTTP codes:
      1xx - 0, 2xx - 95429, 3xx - 0, 4xx - 0, 5xx - 0
      others - 4571
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 4571
    Throughput:    18.95MB/s
  ```


