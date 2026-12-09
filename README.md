# sv

## Writing math in blog posts

Posts in `src/routes/writing/` are Svelte pages. Import `MathFormula` to render
LaTeX formulas with [KaTeX](https://katex.org/docs/supported.html):

```svelte
<script lang="ts">
	import MathFormula from '$lib/components/MathFormula.svelte';
</script>

<p>Einstein's equation is <MathFormula tex="E = mc^2" />.</p>

<MathFormula display tex={String.raw`\int_0^1 x^2\,dx = \frac{1}{3}`} />
```

Use `display` for a centered equation on its own line, outside a paragraph.
Use `String.raw` for formulas containing backslashes or braces to keep LaTeX
intact. Omit `$` and `$$` delimiters. Formulas include accessible MathML and render
on the server, so they also work with JavaScript disabled. Invalid formulas show
their source in red with an error tooltip instead of breaking the page.

Everything you need to build a Svelte project, powered by [`sv`](https://github.com/sveltejs/cli).

## Creating a project

If you're seeing this, you've probably already done this step. Congrats!

```sh
# create a new project in the current directory
npx sv create

# create a new project in my-app
npx sv create my-app
```

## Developing

Once you've created a project and installed dependencies with `npm install` (or `pnpm install` or `yarn`), start a development server:

```sh
npm run dev

# or start the server and open the app in a new browser tab
npm run dev -- --open
```

## Building

To create a production version of your app:

```sh
npm run build
```

You can preview the production build with `npm run preview`.

> To deploy your app, you may need to install an [adapter](https://svelte.dev/docs/kit/adapters) for your target environment.
