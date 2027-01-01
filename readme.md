## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `98378` | `3814` | `103514` |
| **90%** | [Hyper Express](#hyper-express) | `88573` | `9405` | `94008` |
| **60%** | [Node (Default)](#node-default) | `58771` | `14358` | `96303` |
| **56%** | [Fastify](#fastify) | `55559` | `14161` | `68106` |
| **51%** | [Hono](#hono) | `50536` | `13093` | `64182` |
| **49%** | [Koa](#koa) | `48362` | `14795` | `97879` |
| **22%** | [Carbon](#carbon) | `21408` | `6185` | `30793` |
| **15%** | [Express](#express) | `14512` | `2897` | `20392` |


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
    Reqs/sec     23711.92   13230.40  107781.70
    Latency        2.10ms     3.60ms   298.98ms
    HTTP codes:
      1xx - 0, 2xx - 89153, 3xx - 0, 4xx - 0, 5xx - 0
      others - 10847
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 10847
    Throughput:     4.81MB/s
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
    Reqs/sec     15843.18   10505.75   96322.55
    Latency        3.15ms     2.65ms   236.93ms
    HTTP codes:
      1xx - 0, 2xx - 89361, 3xx - 0, 4xx - 0, 5xx - 0
      others - 10639
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 10639
    Throughput:     4.05MB/s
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
    Reqs/sec     56470.92   16708.77  101300.13
    Latency        0.88ms     1.30ms   102.11ms
    HTTP codes:
      1xx - 0, 2xx - 83429, 3xx - 0, 4xx - 0, 5xx - 0
      others - 16571
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 16571
    Throughput:    10.73MB/s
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
    Reqs/sec     54641.00   16242.44  100242.30
    Latency        0.91ms     1.38ms    95.24ms
    HTTP codes:
      1xx - 0, 2xx - 92451, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7549
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7549
    Throughput:    11.42MB/s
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
    Reqs/sec     90341.41    3469.37   96671.11
    Latency      550.67us   182.20us     8.06ms
    HTTP codes:
      1xx - 0, 2xx - 92851, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7149
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7149
    Throughput:    11.92MB/s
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
    Reqs/sec     48568.57   14698.88  104904.11
    Latency        1.03ms     1.34ms   112.84ms
    HTTP codes:
      1xx - 0, 2xx - 91209, 3xx - 0, 4xx - 0, 5xx - 0
      others - 8791
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 8791
    Throughput:    10.02MB/s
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
    Reqs/sec     56656.90   13974.69  102948.94
    Latency        0.88ms   836.89us    58.62ms
    HTTP codes:
      1xx - 0, 2xx - 95263, 3xx - 0, 4xx - 0, 5xx - 0
      others - 4737
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 4737
    Throughput:    12.35MB/s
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
    Reqs/sec     95230.58    3547.09   99361.83
    Latency      522.78us   142.44us     8.30ms
    HTTP codes:
      1xx - 0, 2xx - 95925, 3xx - 0, 4xx - 0, 5xx - 0
      others - 4075
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 4075
    Throughput:    14.46MB/s
  ```


