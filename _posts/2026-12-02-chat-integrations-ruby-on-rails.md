---
title: "Chat Integrations in Ruby on Rails: One Command Pipeline for Slack, Discord and Telegram"
date: 2026-12-02
permalink: /posts/2026/12/chat-integrations-ruby-on-rails/
canonical_url: "https://medium.com/@mohiuddinbilwalayon/chat-integrations-in-ruby-on-rails-one-command-pipeline-for-slack-discord-and-telegram-99968016a36c"
excerpt: "How one command pipeline in Ruby on Rails serves Slack, Discord and Telegram."
tags:
  - Ruby on Rails
  - Chat Integration
  - Sidekiq
  - Backend
---

Slack, Discord and Telegram each send commands in their own shape, with their own rules for security, timing and replies. In this post I show how **one command pipeline** serves all three: only the webhook and responder know which platform is in use, while the queue, dispatcher and handlers stay the same.

[Read the full article on Medium »](https://medium.com/@mohiuddinbilwalayon/chat-integrations-in-ruby-on-rails-one-command-pipeline-for-slack-discord-and-telegram-99968016a36c)
