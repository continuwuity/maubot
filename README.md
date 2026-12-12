# Botty

A [maubot](https://mau.bot) plugin, specifically designed for the [continuwuity](https://continuwuity.org) community
rooms. The user `@bot:continuwuity.org` runs this plugin.

## Commands

- `!resolve <server_name>` - Performs client-to-server & server-to-server resolution on a given server name, displaying
  some information about the server if successful, or presenting some error information if not.
- `!resolve-full-s2s <server_name>` - Performs each step of server-to-server resolution on a given server name,
  displaying which routes work. Useful for finding out if any fallbacks are configured or broken.
- `!version <server_name>` - Fetches the server's advertised version.
- `!groups` - Lists the [mention groups] currently configured in the room.

### Auto-responses

- `MSCXXXX` - When `MSCXXXX` is found in a message, such as `MSC1234`, the bot will look up the corresponding Matrix
  Spec Change (MSC) and respond with a link, title, and list of tags associated with the MSC. Multiple MSCs in a single
  message will respond in the same list.
- `!XXX` or `#XXX` - When an issue or pull request is referenced in a message, such as `!1234` or `#5678`, the bot will 
  look up the corresponding issue or pull request on the default repository (configurable) and respond with a link,
  title, and tags associated with the issue or pull request. Multiple references in a single message will respond in the
  same list.
  The destination repo can be specified by prefixing the delimiter with the repo name, such as `continuwuity!1234` or
  `continuwuation/ruwuma!5678`. Cross-forge references are not supported yet.
- `imgur.com` / `i.imgur.com` - When an Imgur link is found in a message (and the room's canonical alias
  `#continuwuity:continuwuity.org`), a reply will be sent, informing the sender that the team cannot see Imgur posts.
- When a user from a muted server joins, they will be informed that they are unable to speak.
- `&groupname` - When [mention groups] are set up in the room, will reply to the message with another message mentioning
  everyone in the group.

## Community Configuration

The plugin empowers separate communities to configure the bot to their rooms' own needs via
a state event: `org.continuwuity.bot.config`. The body comprises the following:

| Key | Type | Description |
| --- | ---- | -----------|
| `forge` | string | The base URL to a forgejo instance. `/api/v1` will be appended to this automatically. |
| `default_org` | string| The default organisation/user for issue/PR references. Defaults to the instance's default. |
| `default_repo` | string| The name of the default repository for issue/PR references. Defaults to the instance's default. |
| `disabled`| bool| If `true`, all plugin behaviour is disabled in the room.|
| `disable_issues_and_prs` | bool| If `true`, issue and PR references (`#1234`, `!1234`) will not be processed.|
| `disable_mscs`| bool| If `true`, MSC references (`MSC1234`) will not be processed. |
| `disable_all_commands`| bool| If `true`, all commands will be disabled (but auto-responses will still be allowed).|
| `disable_groups`| bool| If `true`, "mention groups" functionality will be disabled, along with the `!groups` command.|

All values default to `None`, a.k.a. the most false-y value, which makes `{}` a valid
(but useless outside the default config) configuration.
**Nulling or redacting the configuration will not disable the bot** - set `"disabled":true"` to do that.

For example, to use the plugin in an external community with a Codeberg repository, one might use the following config:

```json
{
    "forge": "https://codeberg.org",
    "default_org": "timedout",
    "default_repo": "resolvematrix"
}
```

Then, `#1` and `!1` will fetch <https://codeberg.org/timedout/resolvematrix/issues/1>, instead of the instance default
(which would be <https://forgejo.ellis.link/continuwuation/continuwuity/issues/1> if not configured in maubot either).

> [!TIP]
> The plugin does not itself provide a way to join rooms - administrators may wish to use something like
> [williamkray/maubot-join](https://github.com/williamkray/maubot-join) to control which rooms the bot will join
> and leave.

## Mention groups

Mention groups are a cheap solution for Matrix lacking a sort of "roles", "tags", "labels", or other "group" related
tagging system. They're just a named list of users that can be mentioned with a shorthand.

This will eventually become a spec proposal, but for now, you configure groups with the state event:
`uk.timedout.user_groups`. The content of this state event is simply a JSON object, whose object keys are the group name
(case-sensitive), and the value is just a list of user IDs.

For example, to create a group called "docs_maintainers", you'd send an event with this content:

```json
{
    "docs_maintainers": ["@alice:example.com", "@bob:example.com", "@charlie:example.com"]
}
```

Then, to mention those three people at the same time, just include `&docs_maintainers` in your message:

> &docs_maintainers does anyone want to rewrite the call documentation this week?

The bot will reply with a message containing the bell emoji, and that message will mention every relevant user.
You can mention multiple groups in the same message.

To see a list of mention groups configured in the room, just run `!groups`.
It is not currently possible to self-enroll or self-unenroll in a group.

## Questions etc

Ask in [`#offtopic:continuwuity.org`](https://matrix.to/#/#offtopic:continuwuity.org).
