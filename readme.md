## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `123466` | `2847` | `127573` |
| **92%** | [Hyper Express](#hyper-express) | `113537` | `5510` | `118652` |
| **58%** | [Fastify](#fastify) | `71199` | `16783` | `87675` |
| **56%** | [Node (Default)](#node-default) | `68592` | `17463` | `127756` |
| **53%** | [Hono](#hono) | `66031` | `17143` | `82697` |
| **50%** | [Koa](#koa) | `61203` | `17891` | `110478` |
| **21%** | [Carbon](#carbon) | `25913` | `7019` | `36462` |
| **15%** | [Express](#express) | `18575` | `3818` | `25990` |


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
    Reqs/sec     27823.63   13240.94  111736.29
    Latency        1.79ms     3.29ms   264.12ms
    HTTP codes:
      1xx - 0, 2xx - 92426, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7574
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7574
    Throughput:     5.84MB/s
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
    Reqs/sec     20331.01   11632.82  117874.56
    Latency        2.45ms     2.18ms   193.03ms
    HTTP codes:
      1xx - 0, 2xx - 90543, 3xx - 0, 4xx - 0, 5xx - 0
      others - 9457
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 9457
    Throughput:     5.28MB/s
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
    Reqs/sec     73025.53   19681.80  110944.13
    Latency      682.86us     0.99ms    78.48ms
    HTTP codes:
      1xx - 0, 2xx - 85073, 3xx - 0, 4xx - 0, 5xx - 0
      others - 14927
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 14927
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
    Reqs/sec     66491.39   19814.81  125728.90
    Latency      748.22us     0.96ms    77.61ms
    HTTP codes:
      1xx - 0, 2xx - 91591, 3xx - 0, 4xx - 0, 5xx - 0
      others - 8409
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 8409
    Throughput:    13.79MB/s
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
    Reqs/sec    115234.18    6017.87  125640.08
    Latency      430.39us   132.14us     5.39ms
    HTTP codes:
      1xx - 0, 2xx - 92793, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7207
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7207
    Throughput:    15.20MB/s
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
    Reqs/sec     58092.23   17734.93  107450.96
    Latency        0.86ms     1.13ms    91.18ms
    HTTP codes:
      1xx - 0, 2xx - 93564, 3xx - 0, 4xx - 0, 5xx - 0
      others - 6436
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 6436
    Throughput:    12.29MB/s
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
    Reqs/sec     71045.93   17039.37  127752.60
    Latency      702.27us   700.65us    38.79ms
    HTTP codes:
      1xx - 0, 2xx - 95500, 3xx - 0, 4xx - 0, 5xx - 0
      others - 4500
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 4500
    Throughput:    15.52MB/s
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
    Reqs/sec    119756.51    3726.38  123525.29
    Latency      415.55us   142.12us     7.46ms
    HTTP codes:
      1xx - 0, 2xx - 96377, 3xx - 0, 4xx - 0, 5xx - 0
      others - 3623
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 3623
    Throughput:    18.27MB/s
  ```


