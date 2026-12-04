---
title: "How a Rails App Handles Real Traffic: Puma, Threads, Connection Pools and Sidekiq"
date: 2026-10-20
permalink: /posts/2026/10/rails-app-real-traffic-puma-sidekiq/
canonical_url: "https://medium.com/@mohiuddinbilwalayon/how-a-rails-app-handles-real-traffic-puma-threads-connection-pools-and-sidekiq-e5b101384bd5"
excerpt: "What Puma workers, threads, connection pools and Sidekiq concurrency actually do, and how to size them from requirements."
tags:
  - Ruby on Rails
  - System Design
  - Concurrency
  - Backend
---

Settings in `database.yml` and Sidekiq concurrency can look like magic numbers until production starts throwing connection timeouts. In this post I explain **Puma** workers and threads, the **ActiveRecord connection pool**, Redis and **Sidekiq** through Rails, and how to size them by starting from requirements instead of config.

[Read the full article on Medium »](https://medium.com/@mohiuddinbilwalayon/how-a-rails-app-handles-real-traffic-puma-threads-connection-pools-and-sidekiq-e5b101384bd5)
