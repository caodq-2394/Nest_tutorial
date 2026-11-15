<p align="center">
  <a href="http://nestjs.com/" target="blank"><img src="https://nestjs.com/img/logo-small.svg" width="120" alt="Nest Logo" /></a>
</p>

[circleci-image]: https://img.shields.io/circleci/build/github/nestjs/nest/master?token=abc123def456
[circleci-url]: https://circleci.com/gh/nestjs/nest

  <p align="center">A progressive <a href="http://nodejs.org" target="_blank">Node.js</a> framework for building efficient and scalable server-side applications.</p>
    <p align="center">
<a href="https://www.npmjs.com/~nestjscore" target="_blank"><img src="https://img.shields.io/npm/v/@nestjs/core.svg" alt="NPM Version" /></a>
<a href="https://www.npmjs.com/~nestjscore" target="_blank"><img src="https://img.shields.io/npm/l/@nestjs/core.svg" alt="Package License" /></a>
<a href="https://www.npmjs.com/~nestjscore" target="_blank"><img src="https://img.shields.io/npm/dm/@nestjs/common.svg" alt="NPM Downloads" /></a>
<a href="https://circleci.com/gh/nestjs/nest" target="_blank"><img src="https://img.shields.io/circleci/build/github/nestjs/nest/master" alt="CircleCI" /></a>
<a href="https://discord.gg/G7Qnnhy" target="_blank"><img src="https://img.shields.io/badge/discord-online-brightgreen.svg" alt="Discord"/></a>
<a href="https://opencollective.com/nest#backer" target="_blank"><img src="https://opencollective.com/nest/backers/badge.svg" alt="Backers on Open Collective" /></a>
<a href="https://opencollective.com/nest#sponsor" target="_blank"><img src="https://opencollective.com/nest/sponsors/badge.svg" alt="Sponsors on Open Collective" /></a>
  <a href="https://paypal.me/kamilmysliwiec" target="_blank"><img src="https://img.shields.io/badge/Donate-PayPal-ff3f59.svg" alt="Donate us"/></a>
    <a href="https://opencollective.com/nest#sponsor"  target="_blank"><img src="https://img.shields.io/badge/Support%20us-Open%20Collective-41B883.svg" alt="Support us"></a>
  <a href="https://twitter.com/nestframework" target="_blank"><img src="https://img.shields.io/twitter/follow/nestframework.svg?style=social&label=Follow" alt="Follow us on Twitter"></a>
</p>
  <!--[![Backers on Open Collective](https://opencollective.com/nest/backers/badge.svg)](https://opencollective.com/nest#backer)
  [![Sponsors on Open Collective](https://opencollective.com/nest/sponsors/badge.svg)](https://opencollective.com/nest#sponsor)-->

## Description

[Nest](https://github.com/nestjs/nest) framework TypeScript starter repository.

## Kafka service

Kafka is integrated through `KafkaService` (KafkaJS), not Nest's Kafka transport. It is optional: the HTTP API starts normally when `KAFKA_ENABLED` is not `true`, which is important for Railway deployments that do not provision a Kafka broker.

Copy `.env.example` to `.env` and set the variables. For the included local Docker stack, `api-server` receives `KAFKA_ENABLED=true` and `KAFKA_BROKERS=kafka:29092` automatically. When running Nest directly on the host, use `KAFKA_BROKERS=localhost:9092`.

The authenticated endpoints are listed in Swagger at `/api`:

```http
GET /api/v1/kafka/status
POST /api/v1/kafka/publish
Authorization: Bearer <access-token>
Content-Type: application/json

{
  "event": "order.created",
  "key": "42",
  "payload": { "orderId": 42, "totalAmount": 350000 }
}
```

The service wraps every outgoing message in this envelope:

```json
{
  "event": "order.created",
  "payload": { "orderId": 42, "totalAmount": 350000 },
  "occurredAt": "2026-11-09T00:00:00.000Z"
}
```

It subscribes to `KAFKA_TOPIC` too and logs received records. This gives a verifiable local demo; move the business action from the log handler to a dedicated consumer when adding a real use case (email, analytics, inventory, etc.). A message key keeps records with the same key in the same Kafka partition and therefore preserves their order within that partition.

## Railway deployment

The Dockerfile is compatible with Railway: Railway supplies `PORT`, and the app listens on `0.0.0.0`. Add a Railway PostgreSQL service and reference its `DATABASE_URL` in the API service. Do not keep database credentials in source code. Set `DB_SSL=false` for Railway's private network; set it to `true` only when using a public TLS database endpoint.

Kafka is not included in the Railway deployment by default. Leave `KAFKA_ENABLED=false` to deploy only the API. To enable Kafka, provision a managed Kafka service and add `KAFKA_BROKERS`; for providers that require authentication also add `KAFKA_SSL=true`, `KAFKA_SASL_USERNAME`, `KAFKA_SASL_PASSWORD`, and (usually) `KAFKA_SASL_MECHANISM=plain`.

Before deployment, use `npm run build`. After deploy, inspect Railway logs for a successful database connection and `Kafka connected` when Kafka is enabled. Visit `/api` and call `GET /api/v1/kafka/status`; it must show `enabled: true` and `connected: true` before publishing.

## Project setup

```bash
$ npm install
```

## Compile and run the project

```bash
# development
$ npm run start

# watch mode
$ npm run start:dev

# production mode
$ npm run start:prod
```

## Run tests

```bash
# unit tests
$ npm run test

# e2e tests
$ npm run test:e2e

# test coverage
$ npm run test:cov
```

## Deployment

### gRPC product catalog

The Nest application runs the HTTP API and a gRPC server in the same Railway service. The gRPC server implements `ProductCatalog.GetProduct` and `ProductCatalog.ListFeaturedProducts`; its contract is in `src/grpc/proto/products.proto`. These catalog methods are public and read-only.

For local development, start the app as usual with `npm run start:dev`. HTTP uses `PORT` (defaults to `3000`) and gRPC listens on `GRPC_PORT` (defaults to `50051`). A client can call the local gRPC server at `localhost:50051`.

On Railway, keep the existing Dockerfile deployment and PostgreSQL configuration: `DATABASE_URL=${{Postgres.DATABASE_URL}}` and `DB_SSL=false`. Railway supplies `PORT` for the HTTP service; set `GRPC_PORT=50051` only if you want to make the value explicit. Other Railway services in the same project can connect to `<service-name>.railway.internal:50051`. To call gRPC from outside Railway, configure a TCP Proxy for port `50051`; the regular Railway HTTP domain is for the HTTP API and Swagger at `/api`.

Deploy from the project root so the Docker build includes both the compiled application and the proto asset. The gRPC listener binds to `0.0.0.0` and does not replace the HTTP listener.

When you're ready to deploy your NestJS application to production, there are some key steps you can take to ensure it runs as efficiently as possible. Check out the [deployment documentation](https://docs.nestjs.com/deployment) for more information.

If you are looking for a cloud-based platform to deploy your NestJS application, check out [Mau](https://mau.nestjs.com), our official platform for deploying NestJS applications on AWS. Mau makes deployment straightforward and fast, requiring just a few simple steps:

```bash
$ npm install -g @nestjs/mau
$ mau deploy
```

With Mau, you can deploy your application in just a few clicks, allowing you to focus on building features rather than managing infrastructure.

## Resources

Check out a few resources that may come in handy when working with NestJS:

- Visit the [NestJS Documentation](https://docs.nestjs.com) to learn more about the framework.
- For questions and support, please visit our [Discord channel](https://discord.gg/G7Qnnhy).
- To dive deeper and get more hands-on experience, check out our official video [courses](https://courses.nestjs.com/).
- Deploy your application to AWS with the help of [NestJS Mau](https://mau.nestjs.com) in just a few clicks.
- Visualize your application graph and interact with the NestJS application in real-time using [NestJS Devtools](https://devtools.nestjs.com).
- Need help with your project (part-time to full-time)? Check out our official [enterprise support](https://enterprise.nestjs.com).
- To stay in the loop and get updates, follow us on [X](https://x.com/nestframework) and [LinkedIn](https://linkedin.com/company/nestjs).
- Looking for a job, or have a job to offer? Check out our official [Jobs board](https://jobs.nestjs.com).

## Support

Nest is an MIT-licensed open source project. It can grow thanks to the sponsors and support by the amazing backers. If you'd like to join them, please [read more here](https://docs.nestjs.com/support).

## Stay in touch

- Author - [Kamil Myśliwiec](https://twitter.com/kammysliwiec)
- Website - [https://nestjs.com](https://nestjs.com/)
- Twitter - [@nestframework](https://twitter.com/nestframework)

## License

Nest is [MIT licensed](https://github.com/nestjs/nest/blob/master/LICENSE).
