Hi, I'm Rivesan.

I fix web apps that were built fast and now have problems: payments that don't unlock access, a Supabase database anyone can read, an API key sitting in the frontend, a deploy that broke overnight. Mostly Stripe, Supabase, Next.js and Node, deployed on Vercel, Netlify or a VPS.

I also build automations for small businesses with n8n and AI models: sorting an inbox, turning a form into a ready-to-sign document, answering customers from a FAQ.

I take small jobs with a clear scope. You tell me what's wrong, I send you a fixed price, and most fixes are done within 48 hours of the deposit (30%). If the same bug comes back within a week, I fix it for free.

The repos below are free tools I wrote for the problems I see most often: command-line checks you run with one `npx` command, and n8n workflows you can import as they are.

**Payments**

- [stripe-webhook-audit](https://github.com/atlasworkingdev/stripe-webhook-audit): checks that paid access comes from a verified webhook, not from the success page.
- [stripe-webhook-replay](https://github.com/atlasworkingdev/stripe-webhook-replay): sends signed, forged and replayed test events to your webhook to see which ones get through.
- [checkout-price-guard](https://github.com/atlasworkingdev/checkout-price-guard): finds checkouts where the browser decides the price.

**Data and access**

- [supabase-rls-audit](https://github.com/atlasworkingdev/supabase-rls-audit): finds tables anyone with your anon key can read or modify.
- [supabase-storage-audit](https://github.com/atlasworkingdev/supabase-storage-audit): public buckets with private files, upload policies open to everyone.
- [api-route-auth-audit](https://github.com/atlasworkingdev/api-route-auth-audit): API routes that change data without checking who is calling.
- [cors-audit](https://github.com/atlasworkingdev/cors-audit): CORS settings that let other websites read your users' data.

**Keys and AI costs**

- [secret-leak-scan](https://github.com/atlasworkingdev/secret-leak-scan): API keys leaked in code, `.env` files and git history.
- [ai-endpoint-guard](https://github.com/atlasworkingdev/ai-endpoint-guard): AI endpoints anyone could use to spend your OpenAI or Anthropic credits.
- [env-sync-check](https://github.com/atlasworkingdev/env-sync-check): environment variables your deploy will miss, and Vite / Next.js prefix mistakes.

**Deploy and site health**

- [deploy-preflight](https://github.com/atlasworkingdev/deploy-preflight): what breaks a deploy that works locally (import case, missing packages, SPA 404s).
- [security-headers-check](https://github.com/atlasworkingdev/security-headers-check): grades your HTTP security headers and cookies.
- [og-preview-check](https://github.com/atlasworkingdev/og-preview-check): how your link looks when shared on X, LinkedIn or WhatsApp.
- [broken-link-check](https://github.com/atlasworkingdev/broken-link-check): crawls your site for broken links and missing files.
- [uptime-ssl-check](https://github.com/atlasworkingdev/uptime-ssl-check): is the site up, fast, and is the SSL certificate about to expire.

**Automation and AI**

- [n8n-email-triage](https://github.com/atlasworkingdev/n8n-email-triage): sorts new emails with AI, drafts replies to quote requests, alerts on urgent support.
- [n8n-intake-to-document](https://github.com/atlasworkingdev/n8n-intake-to-document): one client form in, a filled engagement letter in PDF out, emailed to you for review.
- [site-faq-assistant](https://github.com/atlasworkingdev/site-faq-assistant): a website assistant that answers from your FAQ, with rate limits and a daily budget so it can't run up a bill.

Run them on your project. If something comes up and you'd rather not deal with it yourself, ask for a quote at [atlasworkingdev.github.io](https://atlasworkingdev.github.io) or message me on X, [@rivesandev](https://x.com/rivesandev).

<details>
<summary>En français</summary>

Je répare les applis web construites vite qui posent problème : paiements qui ne débloquent pas l'accès, base Supabase lisible par tout le monde, clé d'API dans le frontend, mise en ligne cassée. Surtout Stripe, Supabase, Next.js et Node. Je fais aussi des automatisations sur mesure avec n8n et l'IA : tri des mails, documents remplis à partir d'un formulaire, assistant qui répond depuis ta FAQ.

Des petites missions bien définies : tu m'expliques le problème, je t'envoie un prix fixe, et la plupart des corrections sont faites sous 48 h après l'acompte (30 %). Si le même bug revient dans la semaine, je le corrige gratuitement.

Les outils ci-dessus sont gratuits et en anglais. Devis sur [atlasworkingdev.github.io](https://atlasworkingdev.github.io) ou sur X, [@rivesandev](https://x.com/rivesandev).

</details>
