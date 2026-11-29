# Method Postman Collections

> [!WARNING]
> **Legacy Collection (2023) — Import the Current OpenAPI 3.1 Spec Instead**
>
> This Postman collection is no longer actively updated. For the current Method API (`2026-03-30`), import the official OpenAPI 3.1 specification directly into Postman:
>
> - **OpenAPI Spec (direct import URL):** https://docs.methodfi.com/openapi.json
> - **OpenAPI Repository:** https://github.com/MethodFi/openapi
> - **API Documentation:** https://docs.methodfi.com

Welcome to the Postman Collections Quickstart Guide! If you're looking for a quick and easy way to get started with the Method API with no additional code, this is the place for you.

## Getting started

Follow these steps to quickly get started with the [Method API](https://docs.methodfi.com):

1. The Method API uses API keys to authenticate requests. The API key serves as an identifier for your team. Start by creating your account in the [Method Dashboard](https://dashboard.methodfi.com/login), or email us at [team@methodfi.com](https://docs.methodfi.com/api/authentication#:~:text=email%20us%20at-,team%40methodfi.com.,-We%20cannot%20wait).

2. Click the "Run in Postman" button below.

[![Run in Postman](https://run.pstmn.io/button.svg)](https://god.gw.postman.com/run-collection/20375146-1c9efc52-04bc-4b35-8843-5f349d37a4cb?action=collection%2Ffork&collection-url=entityId%3D20375146-1c9efc52-04bc-4b35-8843-5f349d37a4cb%26entityType%3Dcollection%26workspaceId%3D640af68e-2209-49e7-9103-7d2fe8933ff0#?env%5BMethod%20Sandbox%5D=W3sia2V5IjoiZW52IiwidmFsdWUiOiJkZXYiLCJlbmFibGVkIjp0cnVlLCJ0eXBlIjoiZGVmYXVsdCIsInNlc3Npb25WYWx1ZSI6ImRldiIsInNlc3Npb25JbmRleCI6MH0seyJrZXkiOiJ0b2tlbiIsInZhbHVlIjoiIiwiZW5hYmxlZCI6dHJ1ZSwic2Vzc2lvblZhbHVlIjoiIiwic2Vzc2lvbkluZGV4IjoxfSx7ImtleSI6ImVudGl0eV9pZCIsInZhbHVlIjoiIiwiZW5hYmxlZCI6dHJ1ZSwidHlwZSI6ImRlZmF1bHQiLCJzZXNzaW9uVmFsdWUiOiIiLCJzZXNzaW9uSW5kZXgiOjJ9LHsia2V5IjoibWVyY2hhbnRfaWQiLCJ2YWx1ZSI6Im1jaF8zIiwiZW5hYmxlZCI6dHJ1ZSwidHlwZSI6ImRlZmF1bHQiLCJzZXNzaW9uVmFsdWUiOiJtY2hfMyIsInNlc3Npb25JbmRleCI6M30seyJrZXkiOiJ3ZWJob29rX2lkIiwidmFsdWUiOiIiLCJlbmFibGVkIjp0cnVlLCJ0eXBlIjoiZGVmYXVsdCIsInNlc3Npb25WYWx1ZSI6IiIsInNlc3Npb25JbmRleCI6NH0seyJrZXkiOiJhY2NvdW50X2lkIiwidmFsdWUiOiIiLCJlbmFibGVkIjp0cnVlLCJ0eXBlIjoiZGVmYXVsdCIsInNlc3Npb25WYWx1ZSI6IiIsInNlc3Npb25JbmRleCI6NX0seyJrZXkiOiJwYXltZW50X2lkIiwidmFsdWUiOiIiLCJlbmFibGVkIjp0cnVlLCJ0eXBlIjoiZGVmYXVsdCIsInNlc3Npb25WYWx1ZSI6IiIsInNlc3Npb25JbmRleCI6Nn0seyJrZXkiOiJyZXBvcnRfaWQiLCJ2YWx1ZSI6IiIsImVuYWJsZWQiOnRydWUsInR5cGUiOiJkZWZhdWx0Iiwic2Vzc2lvblZhbHVlIjoiIiwic2Vzc2lvbkluZGV4Ijo3fV0=)

3. Once both the collection and the environment variables are imported into Postman, see the [Configuration](https://github.com/MethodFi/method-postman#configuration) section on how to correctly configure API keys with the collection.

### Configuration

The Method Postman collection uses [Postman environment variables](https://learning.getpostman.com/docs/postman/environments_and_globals/intro_to_environments_and_globals/) to simplify each API request.

1. Select the `Method Sandbox` environment in the top right corner
2. Click the `eye` icon to open the environment settings
3. Modify `env` variable accordingly. Check [Environments](https://docs.methodfi.com/reference/environments) documentation.
4. Copy in your team API key into `token`
5. Set the ids for the requests you want to run 
6. Save your changes and start making requests!

