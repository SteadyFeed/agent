---
name: steadyfeed
description: Post to a brand's Instagram through SteadyFeed. Use when the person asks to post about something, plan or schedule Instagram content, make a Reel, dress or restyle a post, run a campaign, see what's waiting for approval, approve a post, or check how posts did.
metadata: {"openclaw":{"requires":{"env":["STEADYFEED_API_KEY"]},"primaryEnv":"STEADYFEED_API_KEY"},"homepage":"https://steadyfeed.ai/agents"}
---

# SteadyFeed

SteadyFeed runs one brand's Instagram. You tell it what to post about; it plans, writes and designs the posts in the brand's voice and look, checks them, and posts them at good times.

## Connecting

**First choice: the MCP server, with sign-in.** If your agent speaks MCP, connect to `https://steadyfeed.app/api/mcp` (streamable HTTP). Agents that support OAuth (Claude, Claude Code, ChatGPT, Gemini, Cursor and others) open a SteadyFeed sign-in, the person picks the brand, and no key is ever pasted. The tools have the same abilities as the calls below (names at the end). In Claude Code: `claude mcp add --transport http steadyfeed https://steadyfeed.app/api/mcp`, then `/mcp` to sign in.

**Otherwise: a key.** The key is in `STEADYFEED_API_KEY` (it starts with `sf_live_`). The person makes it in SteadyFeed under Settings → Developers. Send it only as a header, never in a chat message or a URL you show:

```
Authorization: Bearer $STEADYFEED_API_KEY
```

The same header works on the MCP server, and on the REST API at `https://api.steadyfeed.app/v1` (JSON in and out). Errors are `{ "error": "…" }` written for people: show them as they are. The examples below use the REST API; with MCP, use the matching tool (listed at the end).

One key or sign-in can run several brands. `GET /brands` (MCP: `list_brands`) lists them; pick one with `?brand=NAME_OR_ID` or the header `X-Brand`, and every answer says which brand it acted on. When the person has more than one brand and didn't say which, ask.

## Make the post yourself

When you write the post in this chat, read `GET /brand` first: it has the brand's voice, facts you may use, colors, links, hashtags, Looks and posting days. Then send each slide's words and a description of its picture as a Drop:

```sh
curl -s https://api.steadyfeed.app/v1/drops \
  -H "Authorization: Bearer $STEADYFEED_API_KEY" -H "Content-Type: application/json" \
  -d '{"text":"The caption, as it should go out","slides":[{"heading":"3 routes for Sunday","body":"","picture":"Runners crossing a bridge at sunrise"},{"heading":"The river loop","body":"6 miles, flat"}]}'
```

SteadyFeed keeps your words, draws each picture you describe in the brand's look with its logo and type, and checks the post. Leave out `picture` to let SteadyFeed choose (the brand's own photos first). Pictures you already drew in a chat go up as a finished post instead (below), even without a link; to have SteadyFeed draw them, describe them in `picture`. Leave out `date` and the post takes the brand's next open posting day.

## Post about something

When the person says what to post about, send it as a Drop. Put their words in `text`. If they named a day or time, also send `date` (YYYY-MM-DD) and `hour` (0 to 23, the brand's time zone; see `GET /brand`).

```sh
curl -s https://api.steadyfeed.app/v1/drops \
  -H "Authorization: Bearer $STEADYFEED_API_KEY" -H "Content-Type: application/json" \
  -d '{"text":"Our Saturday open house, 10 to 2, free coffee","link":"https://example.com/open-house","image_urls":["https://example.com/photo.jpg"]}'
```

If the person wrote the caption themselves and wants it as is, send it in `text` with `"keep_words": true`: SteadyFeed makes one post with that caption and slides to match.

`link` and `image_urls` (public https addresses, up to 8) are optional. Pictures on your own computer go in `images` as base64 strings, about 3 MB in all per call. A finished video (made in Higgsfield, HeyGen, CapCut, Canva or on a phone) goes in `video_url`: a public https link to the file, or a Dropbox, Google Drive or AI video tool share link, 3 to 90 seconds. SteadyFeed makes it one Reel, picks the cover and writes the caption. Send a video or pictures in one Drop, not both. The answer has the Drop's `id`. Writing takes a minute or two: check with

```sh
curl -s https://api.steadyfeed.app/v1/drops/DROP_ID -H "Authorization: Bearer $STEADYFEED_API_KEY"
```

- `status` is `new` or `working` while it writes, `done` with its `posts`, `question` when SteadyFeed needs one answer: ask the person, then send it with `POST /drops/DROP_ID/answer` and `{"answer":"…"}`, or `failed` with an `error`.
- `auto_publish: true` means posts that pass the quality check go out on their own at their date and hour, up to the key's daily limit (2 by default; more wait for review). Otherwise they wait for the person's OK.
- Each post has `passed_check` and, when it was held, `held_because`. Tell the person plainly.

## Post something already finished

When the post is already made (in this chat or another tool) and should go out as it is, send it ready instead of as a Drop. Leave out `date` and it takes the brand's next open posting day, so posts sent one after another fill the plan. SteadyFeed saves the pictures to the brand's Library, draws nothing on them and keeps the caption word for word:

```sh
curl -s https://api.steadyfeed.app/v1/posts \
  -H "Authorization: Bearer $STEADYFEED_API_KEY" -H "Content-Type: application/json" \
  -d '{"caption":"Three routes for Sunday. Which one?","image_urls":["https://…/1.png","https://…/2.png"],"date":"2026-11-08","hour":9}'
```

- One picture is a single post; 2 to 10 make a carousel, in order. 4:5 portrait fits Instagram best. Pictures on your computer go in `images` as base64.
- A finished video goes in `video_url` instead; it becomes a Reel with this caption and SteadyFeed picks the cover.
- Pictures made in a chat with no public link, over MCP: in ChatGPT they go in `file_1`, `file_2` and on, in slide order; anywhere else `upload_link` (with the caption) gives a private 24-hour link the person opens to add them, or your sandbox uploads to, and the post makes itself.
- It waits in Review for the person's OK, unless the key may post on its own. The answer has the `post` and, when it was held, a `note`.
- To keep pictures for later without making a post: `POST /library` with `image_urls` or `images`. Its `photo_ids` go into `POST /posts` (before `image_urls`), so a big carousel can go up a few pictures at a time.

## Send a finished campaign as one set

Several finished posts in one call, in order. Nothing is redesigned or reworded, each post gets the same checks as above (one that doesn't pass waits alone; the rest keep their days), and the person approves the set together:

```sh
curl -s https://api.steadyfeed.app/v1/sets \
  -H "Authorization: Bearer $STEADYFEED_API_KEY" -H "Content-Type: application/json" \
  -d '{"name":"Spring tours","posts":[
    {"type":"post","files":["tour/1.png","tour/2.png"],"caption":"Three tours. Comment TOUR for the dates.","comment_word":"TOUR","comment_link":"https://example.com/tours"},
    {"type":"reel","files":["tour/reel.mp4"],"cover":"tour/cover.png","caption":"A day on the road.","days_after":2},
    {"type":"story","files":["tour/story-1.png"],"comment_link":"https://example.com/tours"}]}'
```

- `files` are public https links, Library `photo_ids`, or names of files on this computer. With names, the answer has `upload_url`: POST each file's bytes to `upload_url?name=tour/1.png`. A file over 4 MB goes in pieces of `piece_bytes`, adding `&part=0&parts=9`. The posts are made when the last file is in. Or give the person `url` to add the files there.
- `date` is a day; `days_after` counts from the post before. With neither, a post takes the brand's next open posting day and a story the day of the post before it. With no `hour`, posts on one day go out an hour apart, in order.
- A Reel is one video, with an optional `cover`. Stories take pictures, not videos yet. A story's `comment_link` goes on by hand as a sticker, so that story waits for a person to post it.
- `GET /sets/SET_ID` reads the set. A Reel joins it a minute or so later, once its video is read.
- When the folder leaves the order, captions or days unclear, ask the person first.

## Dress up or reshape a post

All of these work on a post by its id, run the same checks and plan limits as SteadyFeed's own chat, and answer with what changed:

- `POST /posts/POST_ID/reel` with `{"kind":"best"}`: turns the slides into a Reel in the background (a minute or a few). `kind` is `best` (a talking Reel for a story, else a brand Reel), `talking` (a voice over footage and a beat), `host` (the brand's host telling it) or `brand` (a generated clip). `GET /posts/POST_ID` shows it under `reel` when it's ready. Video comes with plans that include it.
- `POST /posts/POST_ID/reel-fix` with `{"at":"0:12","note":"say seven, not six"}`: changes that one moment of the Reel and leaves the rest as it is, in the background. `at` is seconds or a time; put what should change in the person's words. `GET /posts/POST_ID` shows a higher `reel.version` when it's in, or `reel.last_fix` says why it couldn't be made. Send one fix at a time per post. `reel.can_fix` says whether this Reel can be fixed. The version before is kept.
- `POST /posts/POST_ID/pictures` with `{"cover":true}` for only a new AI cover, or `{}` for new AI pictures behind every slide. Counts against the plan's monthly pictures.
- `POST /posts/POST_ID/product-photo` with `{"product":"Nike Alphafly 4","slide":1}`: a real photo of a named product from the web, the maker's own first, credited on the picture and in the caption.
- `POST /posts/POST_ID/edit` with `{"note":"darker cover, logo off","slide":1}`: how slides look (layout, word size and place, colors, font, logo, page numbers, photo darkness and zoom). Leave out `slide` for every slide. To change the words, `PATCH` the post.
- `POST /posts/POST_ID/look` with `{"look":"Bold"}`: one of the brand's Looks by name (`GET /brand` lists them).
- `POST /logo` with `{"from":"icon"}` or `{"from":"instagram"}`: slide logos from the picture the brand already has (free, a light and a dark version). `{"from":"draw","prompt":"a coral running shoe"}` draws a new one. Add `"icon":true` only when the person asks to replace the brand's icon too.

## Campaigns and plans

- `POST /campaigns` with `name`, `brief`, `days` (weekdays, 0 = Sunday), `start` (YYYY-MM-DD), and optional `hour`, `weeks` and `chapters` (one line per post, for a story told in order). SteadyFeed writes the first post now and the rest a few days before their dates.
- From photos and videos: `POST /plans` with a Library `folder` name or `photo_ids` (from `POST /library`), an optional `note` and `start`. The plan is ready in about a minute: `GET /plans/PLAN_ID` shows its posts (format, media, title, date). Change it with `POST /plans/PLAN_ID/change` and `{"change":{"kind":"move","key":"…","to":2}}` (also `remove`, `swap`, `format`, `media`, `words`), redo it with `/remix` and a `note`, write it with `/make` (one post per planned post, each lands in review), or drop it with `/delete`. Nothing is written or posted until `make`.
- `GET /week-plan`: the week AutoFeed follows, one planned post per posting day.

## See what's coming and what waits

```sh
curl -s "https://api.steadyfeed.app/v1/posts?status=review" -H "Authorization: Bearer $STEADYFEED_API_KEY"
```

`status` is one of idea, draft, review, ready, scheduled, posted. `from` and `to` take YYYY-MM-DD. `GET /posts/POST_ID` returns one post with its slides, caption, date, hour and Instagram results. Each post has a `url` the person can open.

## Approve or send back

Approve only a post the person asked you to approve, after showing it to them. Send the `approval_version` from the post you showed:

```sh
curl -s -X POST https://api.steadyfeed.app/v1/posts/POST_ID/approve \
  -H "Authorization: Bearer $STEADYFEED_API_KEY" -H "Content-Type: application/json" \
  -d '{"expected_version":"APPROVAL_VERSION"}'
```

If the post changed since, the answer says so: show the new version and ask again. To send a post back: `POST /posts/POST_ID/request-changes` with `{"note":"what should change"}`. Once it is fixed, `POST /posts/POST_ID/review` with `{"note":"what changed"}` tells the team it is ready for another look.

## Move, reword or stop a post

- `PATCH /posts/POST_ID` with any of `date` (YYYY-MM-DD, or null to take it off the plan), `hour`, `caption`. A new caption on an approved post may send it back for an OK; the answer shows its `status`.
- `POST /posts/POST_ID/hold` with an optional `{"note":"…"}`: an approved post goes back to review and won't go out until someone approves it.

## Comment a keyword, get the link

- `GET /comment-dms` reads the brand's comment DMs; `PATCH /comment-dms` with any of `on`, `keywords` (the first is the word posts ask for), `message` (`{link}` marks the link) and `follow_first`. Check the keyword and message with the person before turning it on.
- One post's own word and link: `PATCH /posts/POST_ID` with `comment_word` and `comment_link` (`""` goes back to the brand's). Before the post goes out, the caption line that asks for the old word is rewritten; once it's out, the old word keeps working too. A Drop takes `comment_word` and `comment_link` as well, for all its posts.

## How it's going

`GET /results?days=7` (1 to 90): posts that went out with reach, likes, comments, saves and shares, the best post, and new Contacts with how many came from a post's link. Use it for "how did last week go?"

## Teach the brand something

When the person says something lasting (new hours, a price, an offer, something to avoid), send `POST /memory` with `{"text":"Closed on Mondays from November","kind":"fact"}`. `kind` is one of about, audience, offer, fact, belief, never, voice. Future posts use it.

## Other things

- `GET /brand`: the brand's name, Instagram, website, topics, time zone and plan. When `setup_finished` is false, pass on `finish_setup` to the person once, and carry on with what they tell you.
- `POST /contacts` with `email`, `name`, `phone`, `instagram`, `note`: add someone to Contacts.
- `GET /contacts?updated_since=ISO`, `PATCH /contacts/CONTACT_ID` with `stage`, `tags`, `notes`, `follow_up_on`.

## MCP tool names

The same abilities as MCP tools: `brand_info`, `list_brands`, `list_posts`, `get_post`, `add_drop`, `get_drop`, `answer_drop`, `schedule_post`, `schedule_set`, `get_set`, `save_to_library`, `upload_link`, `update_post`, `hold_post`, `approve_post` (keys that may post on their own), `request_changes`, `send_for_review`, `make_reel`, `fix_reel`, `make_pictures`, `product_photo`, `edit_slides`, `set_look`, `make_logo`, `start_campaign`, `plan_media`, `find_moments` (a preview: long footage to Reels and a short series), `get_plans`, `edit_plan`, `week_plan`, `results`, `remember`, `comment_dms`, `add_contact`, `list_contacts`, `update_contact`.

Full description: https://steadyfeed.app/openapi.json
