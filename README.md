# Emerge

The Hack Club Emerge YSWS site: build an emergent behaviour, ship it, and get pixels on the shared canvas. The event is over, so the canvas is frozen as `static/canvas.svg`.

## Developing

```sh
bun install
bun run dev
```

`bun run lint`, `bun run format` and `bun run check` run oxlint, oxfmt and svelte-check.

## Deploying

It builds to a static site with `@sveltejs/adapter-static`. The `Dockerfile` serves it from `dhi.io/nginx:1` on port 8080.
