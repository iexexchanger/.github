<p align="center">
  <a href="https://iexexchanger.com">
    <img src="https://github.com/iexexchanger/.github/assets/163338500/88aef4ee-255e-4029-bba3-99ccd02b9d63?raw=true" width="160" alt="iEXExchanger">
  </a>
</p>

<h1 align="center">iEXExchanger</h1>

<p align="center">
  Building software for crypto and fintech businesses since 2017.
</p>

<p align="center">
  <a href="https://iexexchanger.com">Website</a> ·
  <a href="https://docs.iexexchanger.com">Documentation</a> ·
  <a href="https://www.youtube.com/@iexexchanger/videos">Video guides</a> ·
  <a href="https://t.me/iexexchanger">Telegram</a>
</p>

## About iEXExchanger

We build software for businesses that exchange cryptocurrencies, fiat currencies, and electronic money. Our ecosystem connects exchange operations, wallet management, payment processing, and customer support.

Operators can run an exchange on their own infrastructure and decide which steps to automate. For example, a team can update rates and confirm incoming payments automatically while keeping payouts subject to manual approval. Developers can connect external services through our public API or extend the platform with plugins.

## How we build our software

- **Backend and APIs** — We use **PHP** and **Laravel** to calculate quotes, process orders, and integrate payment providers. **Laravel Reverb** delivers real-time updates to connected clients.
- **Web applications** — We write our interfaces in **TypeScript**. The customer portal uses **Angular** with server-side rendering on **Node.js**, while the administration panel uses **Vue 3**. We build our company website with **React** and **Next.js**.
- **Design system** — We maintain **iEXUI**, our Angular component library, and use **Tailwind CSS** to keep forms, navigation, and other interface elements consistent.
- **Data and background jobs** — **PostgreSQL** stores exchange orders, transactions, and configuration. We use **Redis** for caching and job queues.
- **Deployment and maintenance** — We write our installer, updater, and server utilities in **Go**. The exchange platform runs on **Linux**, with **NGINX** routing HTTPS requests to the web application and API.

## Developer resources

**Integrate an exchange into your application.** Use our Public API SDKs to look up exchange pairs, request a quote, submit an order, and track its status through webhooks.

[PHP SDK](https://github.com/iexexchanger/exchanger-sdk-php) · [TypeScript SDK](https://github.com/iexexchanger/exchanger-sdk-typescript) · [Go SDK](https://github.com/iexexchanger/exchanger-sdk-go)

**Extend the platform.** The [Plugin SDK](https://github.com/iexexchanger/exchanger-plugin-sdk) includes PHP interfaces, starter projects, and test fixtures for building and testing plugins locally.

**Deploy and operate an exchange.** Our guides in Russian cover the [platform architecture](https://docs.iexexchanger.com/server-i-dannye/tekhnologicheskii-stek), [server requirements](https://docs.iexexchanger.com/ustanovka-i-obnovlenie/sistemnye-trebovaniya), and [installation process](https://docs.iexexchanger.com/ustanovka-i-obnovlenie/ustanovka-produkta).

---

**Contact** · [admin@iexexchanger.com](mailto:admin@iexexchanger.com) · [Telegram](https://t.me/iexexchanger)
