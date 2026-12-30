## http-benchmark

This repository compares the performance of some of the most popular web frameworks for Node.js against `node:http` using [bombardier](https://github.com/codesenberg/bombardier).

```bash
bombardier -n 100000 -c 50 -p r http://127.0.0.1:3000
```

### Summary

| RELATIVE | FRAMEWORK | AVG | STDDEV | MAX |
| :--- | :--- | :--- | :--- | :--- |
| **100%** | [uWS](#uws) | `101403` | `3439` | `106810` |
| **87%** | [Hyper Express](#hyper-express) | `88461` | `4594` | `92652` |
| **48%** | [Fastify](#fastify) | `48929` | `16616` | `66840` |
| **48%** | [Node (Default)](#node-default) | `48798` | `15002` | `89965` |
| **41%** | [Hono](#hono) | `41455` | `14689` | `59063` |
| **39%** | [Koa](#koa) | `39337` | `15054` | `109929` |
| **11%** | [Carbon](#carbon) | `11489` | `2690` | `17048` |
| **9%** | [Express](#express) | `9510` | `1887` | `13519` |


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
    Reqs/sec     12407.03    8130.66   92047.06
    Latency        4.02ms     3.25ms   279.03ms
    HTTP codes:
      1xx - 0, 2xx - 91719, 3xx - 0, 4xx - 0, 5xx - 0
      others - 8281
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 8281
    Throughput:     2.59MB/s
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
    Reqs/sec     10517.66    7790.39   85758.20
    Latency        4.74ms     2.97ms   271.30ms
    HTTP codes:
      1xx - 0, 2xx - 90929, 3xx - 0, 4xx - 0, 5xx - 0
      others - 9071
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 9071
    Throughput:     2.74MB/s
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
    Reqs/sec     51639.45   16813.86   66277.14
    Latency        0.97ms     1.40ms   124.41ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:    11.71MB/s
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
    Reqs/sec     41978.30   14272.66   58757.22
    Latency        1.19ms     1.42ms   127.53ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:     9.46MB/s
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
    Reqs/sec     88311.86    3961.44   90884.10
    Latency      564.54us    45.88us     2.13ms
    HTTP codes:
      1xx - 0, 2xx - 100000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 0
    Throughput:    12.54MB/s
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
    Reqs/sec     40722.21   17211.44  101351.70
    Latency        1.22ms     1.63ms   140.19ms
    HTTP codes:
      1xx - 0, 2xx - 91000, 3xx - 0, 4xx - 0, 5xx - 0
      others - 9000
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 9000
    Throughput:     8.38MB/s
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
    Reqs/sec     50743.45   15616.62   91296.17
    Latency        0.98ms     1.31ms   107.84ms
    HTTP codes:
      1xx - 0, 2xx - 96783, 3xx - 0, 4xx - 0, 5xx - 0
      others - 3217
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 3217
    Throughput:    11.25MB/s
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
    Reqs/sec    100613.98    3827.37  106600.06
    Latency      495.36us   128.01us     4.97ms
    HTTP codes:
      1xx - 0, 2xx - 96939, 3xx - 0, 4xx - 0, 5xx - 0
      others - 3061
    Errors:
      dial tcp 127.0.0.1:3000: connect: connection refused - 3061
    Throughput:    15.43MB/s
  ```


