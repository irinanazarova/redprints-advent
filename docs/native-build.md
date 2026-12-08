# Native build (Roundhouse and Spinel): plan

We are exploring how to compile this app to one native binary: [Roundhouse](https://github.com/roundhouse-rb/roundhouse) translates the Rails app to plain Ruby with no metaprogramming, and [Spinel](https://github.com/matz/spinel) compiles that Ruby to C. The goal is more requests for each server, lower latency, and less memory than Puma on CRuby.

This document is the plan. It changes as we learn. When the build works, it becomes the how-to.

## What we already know

We built the public pages of sfruby.com (an app made from this template) with the same pipeline. Rails and the binary rendered the same pages: the same titles, text, links, and scoped styles. On a laptop with development data, the binary served the home page at about 4,100 requests per second (median 2.3 ms) and used 143 MB of memory. We did not compare it with Rails in production mode.

What we learned there:

- Some Rails constructs fail in the build, and some fail only when the binary runs. For example, Roundhouse drops `provide` without an error, `presence` in a template raises in the binary, and `tag.attributes` becomes an `<attributes>` element. Each one has a replacement that is valid Rails and renders the same page.
- A build step can do the work of the gems that Roundhouse does not support: plain Ruby config classes in place of `anyway_config`, an icon helper in place of `avo-icons`, and the scoped-style attributes that ReActionView adds.
- The generated database code reads integer columns as 32-bit values ([roundhouse#2473](https://github.com/roundhouse-rb/roundhouse/issues/2473)). The build patches it.
- Roundhouse and Spinel change every day. We build both from `master`, and we write down the commits of each build.

## Target architecture

```
                      kamal-proxy (path prefix)
                 /                               \
     native binary                             Rails (Puma)
     pages, replies, comments, reactions,      /admin (Avo), /auth (OAuth),
     notifications, profile                    /dev, recurring jobs
                 \                               /
                  shared SQLite file and storage/
                                 |
                 anycable-go (WebSockets), unchanged
```

- **The binary serves the app for users.** Rails keeps what Roundhouse cannot compile: the admin panel (an engine), OAuth (Rack middleware), the development tools, and the recurring jobs.
- **The binary takes a path prefix only when it serves every request under that prefix.** kamal-proxy routes by path prefix only. For example, `/questions` moves only when the binary can create a reply, because `POST /questions/:id/replies` is under the same prefix as the question page.
- **AnyCable stays a separate server.** The app already runs AnyCable without RPC: the server checks the JWT and the signed stream names itself, and the app sends broadcasts over HTTP. The Rails side of this is small and plain Ruby:
  - the JWT: HS256, the identifiers in the `ext` claim;
  - a signed stream name: `Base64(JSON(name))--HMAC-SHA256`, the same format as `Turbo.signed_stream_verifier`;
  - a broadcast: a JSON `POST` to `/_broadcast` with a bearer key that comes from the secret; `meta.exclude_socket` for "broadcast to others", a JSON array for a batch.

  We will put this in one module in `app/lib`, which both Rails and the binary use. The binary sends its broadcasts through it: the Roundhouse runtime has a transport for broadcasts (`Broadcasts.set_transport`), and it already uses this hook to send broadcasts to Redis. When this works, we propose an AnyCable transport to Roundhouse.

## Baseline (December 9, 2026)

Roundhouse `79b735f7`, Spinel `fc9a2575`, this repository at `eb850fd`. `roundhouse check` on the whole app: 659 errors. Most of them are in gems that the binary will not run (RubyLLM 203, Avo 177, ViewComponent and Lookbook 117). About 90 are in the code of the app:

| Cause | Errors |
|---|--:|
| `AppConfig` and `LLMConfig`: Roundhouse does not support `anyway_config` | about 30 |
| AnyCable calls (`broadcasting_to_others`, `batching`) and Turbo `broadcast_*_to` | 11 |
| Metaprogramming: `def` in a block (the notifiers, `Auth::InvitationToken`), `...` forwarding (`ApplicationForm`) | 22 |
| Polymorphic lookups: `params[:reactable].constantize` | 6 |
| Routes: `defaults:`, lambda endpoints, development mounts | 9 |
| Model macros: `attribute`, `has_one_attached` with a block, `after_destroy`, `Arel::Nodes::Window` | 6 |

## Phases

Each phase ends with a check that we can repeat, and we decide on the next phase from its result.

1. **Measure the value first.** Build the calendar (`/`), the question page, and `/about` for a user who is signed in (the binary reads the Rails session cookie). Compare each page with Rails. Then compare the binary with Rails in production mode (Puma, YJIT) on the same data: requests per second, latency, and memory. If the binary is not clearly better, we stop here and write down why.
2. **Live updates.** Add the AnyCable module. The binary renders the JWT and the signed stream names, and sends broadcasts to anycable-go. A system spec checks that a broadcast from the binary gets to the browser.
3. **Writes, one prefix at a time.** Replies, comments, reactions, notifications (Noticed), and the profile. The binary takes each prefix when it serves all of its requests.
4. **Deployment.** The Docker image, the kamal-proxy routes, and a CI job that builds the binary and compares its pages with Rails.

## How we work

- **The app stays a normal Rails app.** A change to the app for the build must be valid Rails, must keep the behavior, and the specs must pass. If a change makes the code worse for Rails, we do the change in the build step instead.
- **We fix the cause where it is.** We report a Roundhouse or Spinel bug upstream. A workaround in the build is temporary, and we remove it when the upstream fix lands. Before we report an issue, we make a minimal example on the current `master`, we search the tracker for the same issue, and we follow the contributing rules of the project.
- **We measure.** Each number in this document has the commits and the machine that it comes from.
