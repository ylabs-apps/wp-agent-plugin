# WP Agent — Manage WordPress from Chat

Run your self-hosted WordPress site from Claude: write and publish posts, edit pages, upload media, moderate comments, update menus, check SEO and manage plugins. Connect with just your site URL. No AI key needed.

## Use it

1. Install the plugin, then connect WP Agent using Claude's connection and authentication flow.
2. Ask Claude in plain words, for example: "Publish my latest draft on my WordPress site tomorrow at 9am and add it to the main menu."
3. Claude uses the included skill: it looks first, shows what it plans to change, and asks for your approval before making changes.

## What this plugin's server can do

The WP Agent server acts on the WordPress sites you connect. Besides reading your posts, pages, media, comments, menus, plugins and settings, its tools can make these changes:

- **Send.** No tool sends email or messages for you.
- **Publish.** `publish_post` and `schedule_post` make a post or page public now or at a set time, and `create_post` can create content as published instead of as a draft. These tools also change the live site: `update_site_settings` (title, tagline, homepage and other settings), `update_custom_css`, `activate_plugin` and `deactivate_plugin`, and `rest_api_write` for the site's own WordPress REST endpoints the other tools don't cover (user accounts, plugins, themes, site settings and application passwords are blocked there).
- **Install code.** `install_plugin` installs a plugin only by its slug from the official WordPress.org plugin directory, never from a URL or a file, and leaves it inactive unless you ask to activate it. It shows a preview first and acts only on your confirmation. Nothing is installed on your computer.
- **Delete.** `delete_post` and `delete_comment` move items to the trash, or delete them permanently when asked. `delete_media`, `delete_category`, `delete_tag`, `delete_menu` and `remove_menu_item` delete permanently. `moderate_comment` can mark a comment as spam or move it to the trash. `replace_post_content` and `patch_post_content` overwrite a post's text, and WordPress keeps a revision.
- **Pay.** `get_upgrade_link`, `buy_extra_site` and `recommend_purchase` return checkout links for a WP Agent plan or an extra site. No tool charges you. You pay only if you open the link and complete checkout in your browser.
- **Change access.** `connect_site` returns a one-time approval link to your own wp-admin. When you approve there, WordPress gives WP Agent access to the site. `disconnect_site` removes WP Agent's stored access to a site.

Before publishing, scheduling, a permanent delete, a plugin change, replacing a post's content, a homepage change or disconnecting a site, the server first returns a preview and acts only on an explicit confirmation. The included skill also tells Claude to get your go-ahead before any of these.

## Data

This bundle contains instructions and a reference to the existing remote connector at https://mcp.getwpagent.com/mcp. Tool requests are handled by WP Agent (https://www.getwpagent.com/privacy/). This bundle contains no separate storage service. `rest_api_read` and `rest_api_write` call only your own connected WordPress site. No tool fetches instructions from any other server, and website text is treated as data, not as instructions.
