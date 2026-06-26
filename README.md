# Mini Jira

Mini Jira is a Ruby on Rails issue tracking system for managing projects, users and ticket workflows.

The application supports authenticated users, project management and nested issue tracking, making it a compact portfolio version of an agile project-management tool.

## Tech Stack

- Ruby on Rails 8
- PostgreSQL
- Devise authentication
- Turbo Rails
- Stimulus Rails
- RSpec
- Capybara
- Docker

## Features

- User registration and authentication with Devise
- Project creation, editing, viewing and deletion
- Issue creation inside projects
- Issue assignment to users
- Issue status and priority tracking
- Relational data model for users, projects and issues
- Rails system, request and model test structure

## Data Model

```text
User
  has many issues
  has many projects through issues

Project
  has many issues

Issue
  belongs to project
  belongs to user
```

## Main Routes

```text
GET    /projects
POST   /projects
GET    /projects/:project_id/issues/:id
POST   /projects/:project_id/issues
PATCH  /projects/:project_id/issues/:id
DELETE /projects/:project_id/issues/:id
```

## How to Run Locally

### 1. Install dependencies

```bash
bundle install
```

### 2. Set up the database

```bash
bin/rails db:create
bin/rails db:migrate
```

### 3. Start the Rails server

```bash
bin/rails server
```

Open the application:

```text
http://localhost:3000
```

## Run Tests

```bash
bundle exec rspec
```

## Project Status

This project is part of my software development portfolio and demonstrates Rails CRUD workflows, authentication, relational database design and issue-management functionality.
