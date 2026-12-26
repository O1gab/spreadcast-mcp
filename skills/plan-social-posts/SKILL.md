---
name: plan-social-posts
description: Plan, design and save social media posts in Spreadcast. Use when the person asks for a social post, a carousel, captions, a week of posts, or how their posts did.
---

# Plan Social Posts With Spreadcast

1. Call `spreadcast_get_account` first. It says which networks are connected, whether this connection may publish, and which brands or apps the account has.
2. If a network has several accounts and the person did not name one, ask which account the post is for.
3. Read `spreadcast_get_brand` before writing. Facts come from the brand kit and from the person. Do not invent numbers, reviews or features.
4. For App Store and Google Play apps, `spreadcast_list_moments` finds a new version or a rating worth a post. Skip it when the account has no app.
5. Design with `spreadcast_design_post` or `spreadcast_design_carousel`, or add the person's own files with `spreadcast_upload_media`.
6. Write the text with `spreadcast_write_captions`, one caption for each network.
7. Run `spreadcast_check_post` and fix what it reports.
8. Show the person the post, the networks and the time. Save it with `spreadcast_create_post`. It is a draft unless they asked for a time.
9. Schedule, publish or delete only after a clear yes for that post.

For a question about results, use `spreadcast_get_analytics` and report only the numbers it returns.
