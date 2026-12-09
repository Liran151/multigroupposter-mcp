# MultiGroupPoster

Post to many of your own Facebook groups at once, from a chat with your AI assistant. Write the post, add photos or a video, publish now or on a schedule, and get the link to the post in each group.

MultiGroupPoster is a Chrome extension that posts to the Facebook groups you are a member of, from your own browser and your own Facebook account. This plugin connects Claude (and Cursor) to the MultiGroupPoster remote MCP server, `https://mcp.multiplegroupposter.com/mcp`, and adds a skill that tells the assistant how to use it.

![MultiGroupPoster](.claude-plugin/icon.png)

## What you can ask

- "Which group lists do I have in MultiGroupPoster?"
- "Write a post about my open house on Saturday and save it as a draft for my real estate groups."
- "Add these two photos and publish it to my local buy and sell groups."
- "Did my last post go out? Give me the links."

## How it works

1. Install the plugin. The first time a tool runs, sign in to MultiGroupPoster in your browser (OAuth). To look around first, choose **Try a demo account** on the sign-in page: sample group lists, and nothing is posted.
2. For real posts, install the free MultiGroupPoster Chrome extension from https://multiplegroupposter.com, sign in, and keep Chrome open while posts go out.
3. The assistant shows a summary (text, group list, number of groups) and waits for your clear yes before anything is published. Drafts are saved in MultiGroupPoster for you to check.

## What data it sends

- To the MultiGroupPoster server: the post text, the photos or videos you add, the group list you pick, and the time you choose. The server passes the post to your own MultiGroupPoster extension, which publishes it from your browser.
- Back to the assistant: your saved group lists, the status of each post, and the link in each group.
- Your Facebook password never leaves your browser. Photos and videos added in the chat are deleted from the server within 24 hours.
- Privacy policy: https://multiplegroupposter.com/privacy/ · Terms: https://multiplegroupposter.com/terms/

Each group's rules and Facebook's rules still apply to what you post.

## Support

support@multiplegroupposter.com · Docs: https://multiplegroupposter.com/ai-assistant/

## License

MIT
