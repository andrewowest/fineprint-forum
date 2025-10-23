# Fineprint Forum Pack

A complete forum block pack for Fineprint, including base styles and all necessary blocks for building forum applications.

## What is this?

This is an official pack for [Fineprint](https://github.com/andrewowest/fineprint) that provides:
- Forum-specific blocks (threads, posts, users, etc.)
- Base CSS for common forum elements
- Ready-to-use templates

## Installation

### PHP

```php
require_once 'path/to/fineprint/src/runtime.php';
require_once 'path/to/fineprint-forum/src/forum.php';
```

### In your HTML templates

```html
<link rel="stylesheet" href="/path/to/fineprint-forum/src/base.css">
<link rel="stylesheet" href="/themes/your-theme/style.css">
```

## What's Included

### `forum.php` - Block Registrations

All the blocks you need for a forum:

**Conditional Blocks:**
- `[if:user]` / `[if:guest]` - Authentication state
- `[if:is_admin]` - Admin privileges
- `[if:has_threads]` - Threads available
- `[if:has_posts]` - Posts available
- `[if:has_online_users]` - Online users available
- `[if:has_stats]` - Forum statistics available

**Iterator Blocks:**
- `[block:Threads]` - Loop through threads
- `[block:Posts]` - Loop through posts
- `[block:OnlineUsers]` - Loop through online users
- `[block:Categories]` - Loop through categories

**Variable Blocks:**
- `{block:ThreadCount}` - Total thread count
- `{block:PostCount}` - Total post count
- `{block:UserCount}` - Total user count
- `{block:OnlineCount}` - Online user count

### `base.css` - Base Forum Styles

Common forum styling including:
- CSS variables and resets
- Header/navigation
- Thread lists and items
- Post formatting
- Forms (thread creation, replies)
- User profiles
- Search interface
- Admin panel styles
- Responsive design

**Note:** This provides base styling that themes can override. Your theme only needs to define unique styling.

## Usage Example

### Basic Forum Template

```html
<!DOCTYPE html>
<html>
<head>
  <title>{page_title} - {site_name}</title>
  <link rel="stylesheet" href="/fineprint-forum/src/base.css">
  <link rel="stylesheet" href="/themes/my-theme/style.css">
</head>
<body>
  <header class="sitebar">
    <div class="container">
      <a href="/" class="brand">{site_name}</a>
      <nav>
        [if:user]
          <a href="/profile.php">{username}</a>
          <a href="/logout.php">Logout</a>
        [/if:user]
        [if:guest]
          <a href="/login.php">Login</a>
          <a href="/register.php">Register</a>
        [/if:guest]
        [if:is_admin]
          <a href="/admin/" class="nav-admin">Admin</a>
        [/if:is_admin]
      </nav>
    </div>
  </header>

  <main class="main">
    <div class="container">
      [if:has_stats]
        <div class="forum-insights">
          <h3>Forum Stats</h3>
          <div class="forum-insights__grid">
            <div class="forum-insight">
              <div class="forum-insight__value">{block:ThreadCount}</div>
              <div class="forum-insight__label">Threads</div>
            </div>
            <div class="forum-insight">
              <div class="forum-insight__value">{block:PostCount}</div>
              <div class="forum-insight__label">Posts</div>
            </div>
            <div class="forum-insight">
              <div class="forum-insight__value">{block:UserCount}</div>
              <div class="forum-insight__label">Users</div>
            </div>
          </div>
        </div>
      [/if:has_stats]

      [if:has_threads]
        [block:Threads]
          <div class="thread-item">
            <h2 class="thread-item__title">
              <a href="{thread_url}">{thread_title}</a>
            </h2>
            <div class="thread-item__meta">
              <span>by <span class="thread-username">{thread_author}</span></span>
              <span>{thread_replies} replies</span>
              <span>{thread_date}</span>
            </div>
          </div>
        [/block:Threads]
      [/if:has_threads]
    </div>
  </main>
</body>
</html>
```

### Thread View Template

```html
<div class="thread-view">
  <h1 class="thread-title">{thread_title}</h1>
  
  [if:has_posts]
    [block:Posts]
      <div class="post">
        <div class="post-avatar">
          <img src="{post_avatar}" alt="{post_author}">
        </div>
        <div class="post-content">
          <div class="post-meta">
            <a href="/profile.php?user={post_author}">{post_author}</a>
            <span>{post_date}</span>
          </div>
          <div class="post-body">{post_body}</div>
        </div>
      </div>
    [/block:Posts]
  [/if:has_posts]

  [if:user]
    <div class="reply-section">
      <h3 class="reply-section__title">Post Reply</h3>
      <form action="/thread.php?id={thread_id}" method="post">
        <textarea name="body" class="reply-form__textarea" required></textarea>
        <button type="submit" class="btn--primary">Post Reply</button>
      </form>
    </div>
  [/if:user]
</div>
```

## Available Variables

### Thread Variables
- `{thread_id}` - Thread ID
- `{thread_title}` - Thread title
- `{thread_author}` - Thread author username
- `{thread_body}` - Thread body content
- `{thread_date}` - Thread creation date
- `{thread_replies}` - Reply count
- `{thread_views}` - View count
- `{thread_url}` - Thread URL

### Post Variables
- `{post_id}` - Post ID
- `{post_author}` - Post author username
- `{post_body}` - Post content
- `{post_date}` - Post date
- `{post_avatar}` - Author avatar URL

### User Variables
- `{username}` - Current user's username
- `{user_role}` - User role (admin, moderator, member)
- `{user_avatar}` - User avatar URL
- `{user_bio}` - User bio

### Site Variables
- `{site_name}` - Forum name
- `{site_tagline}` - Forum tagline
- `{page_title}` - Current page title

## Theming

The forum pack provides base styles that cover all common forum elements. Your theme should:

1. **Load base.css first** - Provides foundation
2. **Load your theme CSS second** - Override and customize
3. **Only define unique styling** - No need to duplicate base styles

### Example Theme Structure

```
themes/my-theme/
├── style.css          # Your unique styling (~300-500 lines)
└── template.html      # Optional custom template
```

Your theme's `style.css` might only contain:

```css
/* Override colors */
:root {
  --accent: #ff6b6b;
  --bg: #1a1a1a;
}

/* Custom layout */
.thread-item {
  border-left: 3px solid var(--accent);
}

/* Unique styling */
.sitebar {
  backdrop-filter: blur(10px);
}
```

## CSS Architecture

The base.css file includes:

1. **CSS Variables** - Colors, fonts, spacing
2. **Resets** - Normalize, box-sizing
3. **Layout** - Container, grid, flexbox
4. **Components** - Buttons, forms, cards
5. **Forum Elements** - Threads, posts, profiles
6. **Utilities** - Helpers, responsive

**Size:** ~2300 lines of well-organized CSS

## Requirements

- Fineprint core library
- PHP 7.4+ (for PHP implementation)
- Modern browser (for CSS features)

## Examples

See the [Noindex](https://github.com/andrewowest/noindex) forum for a complete implementation using this pack.

## Contributing

Contributions welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Test your changes
4. Submit a pull request

## License

MIT License - see LICENSE file for details

## Credits

Created by [@andrewowest](https://github.com/andrewowest)

Part of the Fineprint ecosystem.

## Support

- **Issues**: [GitHub Issues](https://github.com/andrewowest/fineprint-forum/issues)
- **Discussions**: [GitHub Discussions](https://github.com/andrewowest/fineprint-forum/discussions)

---

**Fineprint Forum Pack** - Everything you need to build a forum with Fineprint
