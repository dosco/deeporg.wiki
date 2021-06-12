# GraphJin - Build APIs in 5 minutes


[![GoDoc](https://img.shields.io/badge/godoc-reference-5272B4.svg?style=for-the-badge&logo=appveyor&logo=appveyor)](https://pkg.go.dev/github.com/dosco/graphjin/core?tab=doc)
[![GoReport](https://goreportcard.com/badge/github.com/gojp/goreportcard?style=for-the-badge)](https://goreportcard.com/report/github.com/dosco/graphjin)
[![Apache 2.0](https://img.shields.io/github/license/dosco/graphjin.svg?style=for-the-badge)](https://github.com/dosco/graphjin/blob/master/LICENSE)
[![Docker build](https://img.shields.io/docker/cloud/build/dosco/graphjin.svg?style=for-the-badge)](https://hub.docker.com/r/dosco/graphjin/builds)
[![Discord Chat](https://img.shields.io/discord/628796009539043348.svg?style=for-the-badge&logo=appveyor)](https://discord.gg/6pSWCTZ)

GraphJin gives you a high performance GraphQL API without you having to write any code. GraphQL is automagically compiled into an efficient SQL query. Use it either as a library or a standalone service.

## Why use GraphJin?

After working on several products through my career I found that we spend way too much time on building API backends. Most APIs also need constant updating, and this costs time and money.

It's always the same thing, figure out what the UI needs then build an endpoint for it. Most API code involves struggling with an ORM to query a database and mangle the data into a shape that the UI expects to see.

I didn't want to write this code anymore, I wanted the computer to do it. Enter GraphQL, to me it sounded great, but it still required me to write all the same database query code.

Having worked with compilers before I saw this as a compiler problem. Why not build a compiler that converts GraphQL to highly efficient SQL.

This compiler is what sits at the heart of GraphJin, with layers of useful functionality around it like authentication, remote joins, rails integration, database migrations, and everything else needed for you to build production-ready apps with it.

With GraphJin your web and mobile development team can instantly start building and have full-control over the queries they need to fetch the data they want. No more waiting on someone to build the API GraphJin will do it for you and it's faster, more efficient and more secure. 

## Build APIs in 5 minutes

Image you are building a blogging platform and your web and mobile apps need a users profile page. On this page you need his profile information like first and last name and a picture along with all his blog posts, their tags, comments, the comment authors information, etc, etc. Normally you'd have to build an API for this and write a complex SQL query to fetch all their data from the database then write the code to munge it into a JSON response and continue bug fix and maintain this. Also keep in mind this is just a single API you probably needs hundreds more for the whole app.

With GraphJin all you have to do is write the simple GraphQL query for this data like below and you'll instantly get what you need back in the response. GraphJin will do the work including use the most efficient SQL to give you lighting fast performance.

```graphql
query {
  users(id: 5) {
    id
    first_name
    last_name
    picture_url
    posts(first: 20, order_by: { score: desc }) {
      slug
      title
      created_at
      votes_total
      votes {
        created_at
      }
      authors {
        id
        name
      }
      tags {
        id
        name
      }
      comments {
        authors {
           id
           name
        }
        body_text
    }
    posts_cursor
  }
}
```

The result

```json
{
  "data": {
    "user": {
      "id": 5,
      "threads": [
        {
          "id": 1,
          "title": "This is a sample tite for this thread.",
          "topics": [
            {
              "id": 3,
              "name": "CloudRun"
            }
          ]
        }]
      },
      "posts": [
        {
          "id": 1477,
          "body": "These are some example contents for this post.",
          "slug": "monitor-negotiate-store-1476",
          "votes": [],
          "author": {
            "id": 5,
            "email": "jordanecruickshank@ferry.io"
          },
          "created_at": "2020-05-13T13:51:21.729501"
        },
        ...
      ],
      "posts_cursor": "a8d4j2k9d83dy373hd2nskw2sjs8"
  }
}
```

## Features

**Works with Postgres, MySQL8 and Yugabyte DB** --
GraphJin works out of the box with these databases. No config needed, GraphJin will auto discover database schema and relation ships and you can instantly start trying queries.

**Queries and Mutations** -- Support for complex nested queries and mutations. Building a blogging app, fetch the blog posts, comments, votes, users who commented, etc do all this with a single query. GraphJin will internally generate a single lighting fast query to fetch all this data for you.

**Realtime updates with subscriptions** -- You can subscribe to a queries with the GraphQL `subscription` operation. You'll get an instant updated result for the query anytime anything related to that query changes. A use-case for this could be to watch for new comments on some content and live update the ui. This feature is implemented to be highly scalable, tens of thousands of subscribers will result only a couple queries to the database.

**Build infinite scroll** -- Paginating (fetching new rows) using a cursor is a very efficient way to build features like infinite scroll. When combined with subscriptions the cursor will be auto-updated to fetch only new rows.

**Auto learns database tables and relationships** -- No need to fiddle with configs unless needed. GraphJin will automatically figure our your database schema and relationships so you can instantly start querying or updating the database with GraphQL. Have a database then get up and running in seconds.

**Role based access control** -- Allows you to configure access control filters and rules based on roles assigned to signed-in users. Roles can be defined based on attributes of the user with a role query. This allows for infinite flexibility with access control and query generation.

**Full-text search** -- Your database has powerful full-text search capabilities. GraphJin makes it easy to leverage this using the `search` query argument. We save you the trouble of running and managing additional search infrastructure by just using your existing database for it.

**JWT Authentication** -- JSON Web Tokens (JWT) is now considered the gold standard for access-control. GraphJin supports this out of the box and even supports integration with auth providers like Auth0 and Firebase.
 
**Join with Remote REST API** -- Super easy to plugin your own custom resolver to join your query response from the database with data in another remote service like a REST endpoint, Redis or another database. Build-in resolver to join data with data from Remote REST APIs. For example join your user data with their payment information from Stripe. 

**Ruby-on-Rails Support** -- Can decode and use Rails cookies making it easy to run GraphJin along side your existing Rails app as a high-performance GraphQL API. It can also integrate with Rails cookie stores like Redis, Memcache, etc


**High performance Go codebase** -- Built with Go a new high-performance language created by Google for cloud applications. Popular applications like the Kubernetes framework and CockroachDB are also built in Go. GraphJin runs at almost native speeds with tiny memory requirements. It can be run almost anywhere on almost any operating system or cpu architecture. Additional very fast startup times makes it an ideal service to run in scale-to-zero cloud environments like AWS Lambda, Google App Engine and Cloud Run.

**Database Migrations and Seeding** -- Built in support for creating and managing database migrations and seeding. A built in javascript interpreter allows you to write seed scripts in Javascript to help make it easier for developers to populate the database with fake data to aide in development.


**Request Tracing and Rate Limiting** -- Support for popular request tracing frameworks like Zipkin, Prometheus, AWS X-Ray, Google Stackdriver and OpenCensus. Built in rate-limiter to prevent endpoint abuse.

**A simple config file** -- When more customization is needed it can be done with a simple yaml config file.

## Documentation

[Get Started](https://github.com/dosco/graphjin/wiki/Quick-Start)

[Build APIs in 5 minutes with GraphJin](https://dev.to/dosco/build-high-performance-graphql-apis-in-5-minutes-with-graphjin-261o)

[GraphQL vs REST](https://dev.to/dosco/rest-vs-graphql-building-startups-in-2021-3k73)

[GraphQL Examples](https://pkg.go.dev/github.com/dosco/graphjin/core#pkg-examples)

## Reach out

We're happy to help you leverage GraphJin reach out if you have questions

[twitter/dosco](https://twitter.com/dosco)

[discord/graphjin](https://discord.gg/6pSWCTZ) (Chat)

## Production use

The popular [42papers.com](https://42papers.com) site for discovering trending papers in AI and Computer Science uses GraphJin for it's entire backend.

## License

[Apache Public License 2.0](https://opensource.org/licenses/Apache-2.0)

Copyright (c) 2021-present Vikram Rangnekar