# YouTube API key

Google calls this an **API key**.

Names for the same field:

- People often say “token”.
- In ytmemchat it is the **YouTube API key** field on [Configuration](Configuration).

It is a password-like string from [Google Cloud](https://console.cloud.google.com/).

What it is:

- It lets ytmemchat call YouTube’s official Data API.
- It is **not** your Google account password.
- It is not a login as the channel owner.

Empty or filled:

- Leave the field empty to read the public live chat page.
- That path has no quota.
- Paste a key to use [YouTube Data API v3](https://developers.google.com/youtube/v3) only.

A wrong or disabled key:

- Does **not** fall back to the no-key client.
- Home shows that the key is invalid.
- You must clear or fix it.

Without a key:

- YouTube may hide messages it marks as spam or otherwise “bad”.
- Those lines never reach ytmemchat.
- Details are on [Getting Started](Getting-Started#which-messages-you-will-see).

Where the key is stored:

- The OS keychain, when that vault works.
- Otherwise the local settings file.
- File mode is `0600`.
- It is never logged.

## How to get a key

1. Sign in to Google Cloud with a [Google Account](https://accounts.google.com/).
2. Create a project.
   - Enable **YouTube Data API v3**.
   - [API Library](https://console.cloud.google.com/apis/library/youtube.googleapis.com).
   - Google’s walkthrough is [YouTube Data API overview](https://developers.google.com/youtube/v3/getting-started).
3. Open [Credentials](https://console.cloud.google.com/apis/credentials).
4. **Create credentials** → **API key**.
5. Copy the key into Configuration.
6. Save.

You can restrict the key:

- Limit it to YouTube Data API v3.
- Then it cannot call other Google APIs.
- See [API key restrictions](https://cloud.google.com/docs/authentication/api-keys#api_key_restrictions).

## Default quota (why a long stream may run out)

A new Google Cloud project gets a **small daily budget**.

The budget:

- Google currently gives **10,000 units per day** for most YouTube Data API calls.
- Quota resets at midnight Pacific Time.

Costs ytmemchat uses:

- The [quota calculator](https://developers.google.com/youtube/v3/determine_quota_cost) lists `liveChatMessages.list` at 1.
- **Cloud Console usage bills it at 5 units per request**.
- That matches measured project metrics.
- `videos.list` is 1 unit.
- Home uses those billed costs.

ytmemchat asks for new messages about every **5 seconds** while Start is running.

The interval can also be:

- A bit faster if YouTube sends a polling interval.
- Or a bit slower.

| | Amount |
|---|---|
| Requests per minute | 60 ÷ 5 = **12** |
| Units per hour | 12 × 5 × 60 = **3,600** |
| Hours on 10,000 units | 10,000 ÷ 3,600 ≈ **2.8 hours** of continuous Start |

What that budget covers:

- A **short-to-medium stream** with the official API.
- Not a full day of chat.

If the budget runs out:

- YouTube asked to poll more often, so it ran out sooner.
- Home shows that quota was exceeded.
- Wait for the daily reset.
- Or request more quota from the [YouTube Data API overview](https://developers.google.com/youtube/v3/getting-started#quota-usage).

Chat without a key does not use this budget.

Spent units on Home:

- The Data API does **not** return leftover units.
- Asking Google Cloud for them needs extra credentials.
- Not this API key.
- Home shows **spent units today** from the v3 requests ytmemchat already makes.
- That count does not spend extra quota.
- It resets at **midnight Pacific Time**.
- It is saved next to the settings file so a restart keeps today’s total.
- It can still be lower than the Cloud Console if another tool shares the project.

## Find latest still fits the default key

What **Find latest** calls:

- A video or channel lookup.
- One cheap `videos.list` (1 unit).
- If that video is not live, it may also call `search.list`.
- At most twice.

Search limits:

- Its own default cap is **100 calls per day**.
- That is still plenty for picking a new stream ID.

Use the key only to pick a stream:

- You do not have to spend the 10,000 units on live chat.

1. Paste the key on Configuration.
2. Click Find latest.
3. Save.

If you then **Start** with the key still filled:

- Chat uses the official API.
- That spends the daily units.

Leave the key empty to Start without quota.
