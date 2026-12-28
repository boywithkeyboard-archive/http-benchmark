## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `192683` | `15834` | `207636` |
| **88%** | [Hyper Express](#hyper-express) | `169530` | `10165` | `177538` |
| **39%** | [Node (Default)](#node-default) | `74586` | `18252` | `166949` |
| **37%** | [Fastify](#fastify) | `71852` | `14563` | `90013` |
| **35%** | [Hono](#hono) | `66610` | `14838` | `83528` |
| **34%** | [Koa](#koa) | `66289` | `28345` | `177952` |
| **15%** | [Carbon](#carbon) | `29057` | `6365` | `38033` |
| **10%** | [Express](#express) | `19307` | `3144` | `23513` |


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
    Reqs/sec     32231.19   20639.71  178365.80
    Latency        1.54ms     2.69ms   208.81ms
    HTTP codes:
      1xx - 0, 2xx - 88046, 3xx - 0, 4xx - 0, 5xx - 0
      others - 11954
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 11954
    Throughput:     6.47MB/s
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
    Reqs/sec     21766.17   19381.01  172083.70
    Latency        2.29ms     1.92ms   169.70ms
    HTTP codes:
      1xx - 0, 2xx - 85249, 3xx - 0, 4xx - 0, 5xx - 0
      others - 14751
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 14751
    Throughput:     5.31MB/s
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
    Reqs/sec     81595.51   31689.25  167625.06
    Latency      609.88us   817.17us    62.64ms
    HTTP codes:
      1xx - 0, 2xx - 75759, 3xx - 0, 4xx - 0, 5xx - 0
      others - 24241
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 24241
    Throughput:    14.03MB/s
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
    Reqs/sec     71484.19   26244.40  176461.18
    Latency      696.33us     0.99ms    80.50ms
    HTTP codes:
      1xx - 0, 2xx - 88237, 3xx - 0, 4xx - 0, 5xx - 0
      others - 11763
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 11763
    Throughput:    14.27MB/s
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
    Reqs/sec    166960.52   10750.58  178296.70
    Latency      297.58us   167.00us     5.45ms
    HTTP codes:
      1xx - 0, 2xx - 88808, 3xx - 0, 4xx - 0, 5xx - 0
      others - 11192
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 11192
    Throughput:    21.06MB/s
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
    Reqs/sec     68870.52   27503.29  189175.31
    Latency      722.33us     1.02ms    71.87ms
    HTTP codes:
      1xx - 0, 2xx - 86892, 3xx - 0, 4xx - 0, 5xx - 0
      others - 13108
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 13108
    Throughput:    13.56MB/s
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
    Reqs/sec     74262.72   16954.51  167108.02
    Latency      669.74us   653.20us    50.77ms
    HTTP codes:
      1xx - 0, 2xx - 94552, 3xx - 0, 4xx - 0, 5xx - 0
      others - 5448
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 5448
    Throughput:    16.10MB/s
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
    Reqs/sec    193031.90    8402.02  201977.41
    Latency      256.70us   135.91us     5.92ms
    HTTP codes:
      1xx - 0, 2xx - 93015, 3xx - 0, 4xx - 0, 5xx - 0
      others - 6985
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 6985
    Throughput:    28.41MB/s
  ```


