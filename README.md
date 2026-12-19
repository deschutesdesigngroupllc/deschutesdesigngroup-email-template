# Deschutes Design Group Email Template

The HTML template used for all Deschutes Design Group LLC transactional emails. It is built with [Maizzle](https://maizzle.com) and Tailwind CSS, and is based on the [Maizzle Starter](https://github.com/maizzle/maizzle) by Cosmin Popovici.

## Structure

| Path                               | Description                                                       |
| ---------------------------------- | ----------------------------------------------------------------- |
| `src/templates/transactional.html` | The transactional email template                                  |
| `src/layouts/main.html`            | The base HTML layout that wraps every template                    |
| `src/components/`                  | Reusable components: button, divider, spacer, `v-fill`, `v-image` |
| `src/css/`                         | Tailwind entry point, email resets, and utilities                 |
| `config.js`                        | Development build settings (output to `build_local/`)             |
| `config.production.js`             | Production build settings: inlined, purged, and prettified CSS    |
| `build_production/`                | The compiled, production-ready HTML                               |

## Getting Started

Requires [Node.js](https://nodejs.org/) and npm.

Install dependencies:

```bash
npm install
```

Start local development with live reload:

```bash
npm run dev
```

Build the emails for production:

```bash
npm run build
```

The compiled HTML is written to `build_production/`. Copy `build_production/transactional.html` into the system that sends the email, and replace the placeholder greeting and "Content Here" text with your message.

## Customizing

Edit `src/templates/transactional.html` to change the content, and the files in `src/components/` and `src/layouts/` to change shared markup. Styling uses Tailwind utility classes, configured in `tailwind.config.js`. See the [Maizzle documentation](https://maizzle.com/docs) for details on templates, components, and build options.

## Credits

This template is based on the [Maizzle Starter](https://github.com/maizzle/maizzle) by [Cosmin Popovici](https://github.com/cossssmin). Maizzle framework issues should be reported in the [framework repository](https://github.com/maizzle/framework).

## License

This template is open-source software licensed under the [MIT License](LICENSE). The original Maizzle Starter is copyright Cosmin Popovici.
