## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `198273` | `12184` | `216931` |
| **85%** | [Hyper Express](#hyper-express) | `168516` | `10031` | `174538` |
| **38%** | [Fastify](#fastify) | `74731` | `16491` | `93132` |
| **38%** | [Node (Default)](#node-default) | `74710` | `18473` | `169402` |
| **35%** | [Koa](#koa) | `69013` | `26056` | `173160` |
| **34%** | [Hono](#hono) | `67906` | `15221` | `84124` |
| **15%** | [Carbon](#carbon) | `29573` | `6814` | `36710` |
| **10%** | [Express](#express) | `19187` | `3395` | `23627` |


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
    Reqs/sec     34150.63   27732.85  189113.44
    Latency        1.46ms     2.53ms   205.31ms
    HTTP codes:
      1xx - 0, 2xx - 82203, 3xx - 0, 4xx - 0, 5xx - 0
      others - 17797
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 17797
    Throughput:     6.38MB/s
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
    Reqs/sec     21879.70   19143.41  167525.32
    Latency        2.28ms     1.91ms   171.26ms
    HTTP codes:
      1xx - 0, 2xx - 85950, 3xx - 0, 4xx - 0, 5xx - 0
      others - 14050
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 14050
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
    Reqs/sec     83848.36   33742.79  177992.19
    Latency      592.72us     0.88ms    63.03ms
    HTTP codes:
      1xx - 0, 2xx - 74513, 3xx - 0, 4xx - 0, 5xx - 0
      others - 25487
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 25487
    Throughput:    14.20MB/s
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
    Reqs/sec     71791.71   27244.71  184775.79
    Latency      693.02us   806.52us    46.96ms
    HTTP codes:
      1xx - 0, 2xx - 87157, 3xx - 0, 4xx - 0, 5xx - 0
      others - 12843
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 12843
    Throughput:    14.17MB/s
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
    Reqs/sec    169710.59   11781.40  186839.64
    Latency      292.31us   187.55us     7.57ms
    HTTP codes:
      1xx - 0, 2xx - 86725, 3xx - 0, 4xx - 0, 5xx - 0
      others - 13275
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 13275
    Throughput:    20.91MB/s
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
    Reqs/sec     67813.53   26494.86  189157.08
    Latency      734.28us   798.33us    52.70ms
    HTTP codes:
      1xx - 0, 2xx - 87440, 3xx - 0, 4xx - 0, 5xx - 0
      others - 12560
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 12560
    Throughput:    13.42MB/s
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
    Reqs/sec     75553.58   18660.57  172942.61
    Latency      657.16us   721.74us    56.31ms
    HTTP codes:
      1xx - 0, 2xx - 93764, 3xx - 0, 4xx - 0, 5xx - 0
      others - 6236
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 6236
    Throughput:    16.26MB/s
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
    Reqs/sec    192793.71   19233.98  211609.91
    Latency      257.40us   168.33us     7.44ms
    HTTP codes:
      1xx - 0, 2xx - 92637, 3xx - 0, 4xx - 0, 5xx - 0
      others - 7363
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 7363
    Throughput:    28.28MB/s
  ```


