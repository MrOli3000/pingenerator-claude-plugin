---
name: social-media-posts
description: Create, automate and schedule social media posts for Instagram, Facebook, LinkedIn, X and Pinterest with Pin Generator. Use when the user wants posts or a content plan from their website, blog or store, wants recurring posts on autopilot, or asks what is scheduled or how many credits they have left.
---

# Social media posts with Pin Generator

Pin Generator turns the user's real content (blog posts, pages, store products) into on-brand social posts and schedules them to the social accounts they connected on Pin Generator. Follow the Pin Generator server's own instructions for the details of each tool; this is the order of work.

1. **Check the account.** Call `get_account_status` to confirm the connection, see remaining credits, and pick up any open requests from earlier conversations.
2. **Ask where the posts should go.** Ask which platform (Instagram, Facebook, LinkedIn, X or Pinterest) and which connected account from `list_connected_profiles`. Never assume Pinterest.
3. **Use real content.** Find it with `find_website_posts`, `get_post_content` or `list_store_products`. Never invent links, titles, products or images. Each post links to one page, and posts about different products get different links.
4. **Choose the post type.** Ask whether they want fully AI-designed images, templates, or text-only posts (X, Facebook and LinkedIn only), and wait for the answer. Only for fully AI posts, then ask about text on the images and use the design profile from `list_design_profiles` that matches the brand publishing the posts, or create one with `setup_design_profile`. Templates and text-only posts need neither.
5. **Plan, then let the user approve.** Submit the plan with `request_posts` (posts) or `create_automation` (recurring posts). This is free and makes nothing. The user reviews the plan in the Pin Generator review card or at the confirmation link, and nothing is made or charged until they confirm there.
6. **Follow up.** Use `get_request_status` when the user asks how it's going, and `list_scheduled_posts` to show what is coming up.

Ask one question at a time, and never ask a question that depends on an answer you don't have yet. For a new brand or style, suggest starting with one to three posts and get feedback before planning more.
