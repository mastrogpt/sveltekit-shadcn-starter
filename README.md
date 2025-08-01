# sv

Everything you need to build a Svelte project, powered by [`sv`](https://github.com/sveltejs/cli).

## Creating a project

If you're seeing this, you've probably already done this step. Congrats!

```bash
# create a new project in the current directory
npx sv create

# create a new project in my-app
npx sv create my-app
```

## Developing

Once you've created a project and installed dependencies with `npm install` (or `pnpm install` or `yarn`), start a development server:

```bash
npm run dev

# or start the server and open the app in a new browser tab
npm run dev -- --open
```

## Building

To create a production version of your app:

```bash
npm run build
```

You can preview the production build with `npm run preview`.

> To deploy your app, you may need to install an [adapter](https://svelte.dev/docs/kit/adapters) for your target environment.

## Shadcn

### Devcontainer

Both the shadcn/svelte VSCode extensions (selemondev.vscode-shadcn-svelte) and the shadcn/svelte CLI are available in the devcontainer, as much as Tailwind, being it a prerequisite.

Actually, the shadcn/svelte CLI is installed upon the devcontainer build, asking for some user input; you may use the default settings and let it overwrite any file (in case of changes, git contains the previous version).

### Components

A couple of shadcn/svelte components have been added: accordion and button.  
To add further components, go to the VSCode main search bar (CTRL+P) and type

```bash
>shadcn
```

then select one among

```bash
shadcn/svelte: Add New Component
shadcn/svelte: Add Multiple Components
```

### Documentation

To read components docs and examples, go to the VSCode main search bar (CTRL+P) and type

```bash
>shadcn
```

then select

```bash
shadcn/svelte: Open Component Documentation
```

### Enviroment

The default CLI setting have been applied and are saved in the Config file components.json.  
To change any of them, go to the VSCode main search bar (CTRL+P) and type

```bash
>shadcn
```

then select

```bash
shadcn/svelte: Install CLI
```

#### Default settings
◇  Which base color would you like to use? Slate  
◇  Where is your global CSS file? (this file will be overwritten) src/app.css  
◇  Configure the import alias for lib: $lib  
◇  Configure the import alias for components: $lib/components  
◇  Configure the import alias for ui: $lib/components/ui  
◇  Configure the import alias for utils: $lib/utils  
◇  Configure the import alias for hooks: $lib/hooks  
◇  utils installed at src/lib/utils  
◇  Stylesheet updated at src/app.css




