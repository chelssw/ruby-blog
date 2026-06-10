# Learning Blog (Ruby on Rails)

A small CRUD blog app built for learning Rails fundamentals.

## Features

- Create, read, update, and delete blog posts
- Post fields: `title` and `body`
- Root page shows all posts

## Prerequisites

- WSL with Ruby installed via `mise`
- Rails and Bundler available in that Ruby environment

Ruby path currently used:

`/home/chelsea/.local/share/mise/installs/ruby/3.4.7/bin`

## Project Location

Windows path:

`C:\Users\chels\Desktop\RoR\blog`

WSL path:

`/mnt/c/Users/chels/Desktop/RoR/blog`

## Setup

From PowerShell:

```powershell
wsl -e bash -lc 'export PATH="/home/chelsea/.local/share/mise/installs/ruby/3.4.7/bin:$PATH"; cd /mnt/c/Users/chels/Desktop/RoR/blog; bundle install; bin/rails db:migrate'
```

## Run the App

```powershell
wsl -e bash -lc 'export PATH="/home/chelsea/.local/share/mise/installs/ruby/3.4.7/bin:$PATH"; cd /mnt/c/Users/chels/Desktop/RoR/blog; bin/rails server'
```

Then open:

`http://localhost:3000`

## How to Use

1. Open the home page to see all posts.
2. Click **Create Post** to add a new post.
3. Use **Read post** to view a post.
4. Click **Edit this post** to update it.
5. Click **Destroy this post** to delete it.

## Run Tests

```powershell
wsl -e bash -lc 'export PATH="/home/chelsea/.local/share/mise/installs/ruby/3.4.7/bin:$PATH"; cd /mnt/c/Users/chels/Desktop/RoR/blog; bin/rails test'
```

## Troubleshooting

If commands fail with `ruby: command not found`, ensure the Ruby `mise` path is exported in the same command/session:

```bash
export PATH="/home/chelsea/.local/share/mise/installs/ruby/3.4.7/bin:$PATH"
```
