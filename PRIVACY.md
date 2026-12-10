# 0xdot Chrome extension privacy

Last updated: December 10, 2026

The optional 0xdot Chrome extension connects your Chrome browser to the 0xdot desktop app on the same computer through Chrome Native Messaging. The extension requires the desktop app and does not require a hosted 0xdot account.

## Browser data

When you request a browser task, the extension can access tab titles and URLs; page text, controls and other website content; screenshots; console messages; network request metadata; and the results of scripts evaluated in the selected tab. It can interact with pages through clicks, typing, scrolling, navigation and uploads. A page you choose may contain personal communications, health or financial information, location, authentication data, or other sensitive content. Chrome shows a debugging notice while trusted input is attached to a tab.

The extension sends task requests and results only to the 0xdot desktop app through the local Native Messaging connection. It does not send browser data to a 0xdot server. The desktop app uses the data to complete the task you requested, subject to its approval controls. It can send relevant task content to the model provider or integration you configure, directly from your computer. Supported model connections include OpenAI, Anthropic, Google, OpenRouter, Vercel AI Gateway, and local or custom model servers. Other optional integrations receive the content needed for actions you authorize. Those services process and retain data under their own terms and your account settings.

## Storage and retention

The extension keeps task state in memory while it is running. The desktop app stores messages, tasks and other product data on your computer until you delete them. Data you send to a configured provider is subject to that provider's retention and deletion practices. Website requests and support messages may be retained as needed to operate the website, respond to requests, secure the service, and meet legal obligations.

## Use and sharing

We do not sell browser data or use it for advertising, creditworthiness or lending. We do not transfer it for unrelated purposes. The use of information received from Chrome APIs adheres to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq/), including the Limited Use requirements.

## Contact

For support or privacy requests, email [hello@0xdot.com](mailto:hello@0xdot.com). Do not send passwords, API keys or access tokens.

This policy covers the Chrome extension and its desktop connection.
