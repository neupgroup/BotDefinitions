# Neup Group Bot Definitions

Read UTF-8 lines, skip blank lines and comments starting with #, and split each expression at its final slash to preserve flags. Use ECMAScript regex syntax. Match the User-Agent header only, treating a missing header as an empty string.

Apply these lists in order. Stop at the first matching category.

1. [User fetches](user-fetches.txt) identifies user-triggered requests such as ChatGPT-User.
2. [Named bots](bots.txt) identifies claimed crawlers and link previews, including NeupBot, GPTBot and OAI-SearchBot.
3. [Review](review.txt) flags common HTTP clients, headless browsers, generic crawler names, ambiguous legacy identifiers and malformed or missing values. Keep these requests in analytics unless independent evidence warrants exclusion. The legacy silk rule excludes the usual Amazon Silk/version browser token.

An unmatched request has unknown status. Automation using an ordinary browser header can look identical to a person. Use request patterns and rate limits as additional signals. A matching name alone never grants trusted access. For suspected impersonation, check the actual client IP against the provider's current published ranges where available. Record unavailable verification separately from a confirmed mismatch.

## Maintaining the lists

Add one signature per line. Escape literal dots, preserve token boundaries and test a real example alongside a near miss. Check that NeupBot/1.0 matches, FakeNeupBotXYZ does not, curl/8 goes to review and Mozilla/5.0 (Linux) Silk/120.008 Safari/537.36 stays unclassified.

See [OpenAI crawler documentation](https://developers.openai.com/api/docs/bots/) for examples and IP range links.
