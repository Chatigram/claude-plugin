# Chatigram

Run your business online with [Chatigram](https://chatigram.com/) by describing what you want to Claude: build websites, online shops and any kind of business app, automate the work behind them, talk to customers, and keep your data in one place.

## What you can do

- **Build**: websites, online shops, landing pages and business apps of any kind, such as customer and staff portals, order and request management, support desks, HR tools, bookings and internal tools, with their own sign-in, users and roles, data rules, photos, files and payments.
- **Automate**: workflows that send emails and messages, update data, call APIs and use the services you connect. They start by themselves with:
  - a schedule (cron), such as every weekday at 9 AM
  - a webhook, or an API request that gets its own answer back
  - a new customer message, a new conversation or a changed conversation status
  - a database record that is added, changed or deleted, or a date in it that is reached, for reminders
  - a form or button on your pages, or a click on Run
- **Talk to customers**: connect Lines for Live Chat, Telegram and WhatsApp, choose which workflows answer them, read Inbox conversations, draft replies and send them when you agree.
- **Organize data**: databases, tables and records, dashboards and live data on your pages.
- **Stay in control**: look at real previews first, publish when you are ready, and keep notes on everything that was built.

The plugin has two parts: the Chatigram connector, which gives Claude the tools to work in your Chatigram organization, and a skill with Chatigram's guides for design, shops, sign-in, payments, files, databases, workflows and customer conversations.

## Before you start

You need a Chatigram account and the Admin role in the organization you want to work in. Chatigram has a free plan and paid plans; your plan's limits apply.

1. Add the plugin.
2. Open its page and connect **Chatigram** under **Connectors**.
3. Sign in to Chatigram and approve the access it lists. Claude asks again only when a task needs more, such as publishing a Page or sending a reply.

## Try it

- "Build a customer portal in Chatigram where clients sign in, send requests and follow their status, and my team manages them."
- "Create an online shop in Chatigram for my ceramics, with sample products I can replace later. Don't publish it yet."
- "Draft a Chatigram workflow that runs every weekday at 9 AM and sets a greeting. Keep it switched off so I can review it."
- "Make a Chatigram workflow that receives a webhook from my form and adds the person to my Customers table."
- "When a new order is added to my Orders table in Chatigram, prepare an email to the customer. Keep it off until I say so."
- "Show me the Chatigram conversations from today that still need an answer."
- "Make a Chatigram dashboard that shows this month's sales and open requests from my database."
- "I have a small yoga studio. Use Chatigram to make me a website where people can see our classes, sign up and book."

Claude builds drafts you can look at first. It asks before it publishes, deletes, sends messages to people or uses a paid service.

## Photos and files

Files attached to a Claude chat are not passed to Chatigram. Drop photos, your logo or documents in the Application's **Files** in Chatigram, or give Claude a public web address, and Claude uses them from there.

## Other AI models

Claude writes its own answers. Some Chatigram features hand a task to another AI model, which then writes that part of the answer:

- **Chatigram AI**: built-in workflow steps such as Ask AI and Summarize use AI models that Chatigram runs for you, from OpenAI, Anthropic (Claude), Google (Gemini), Groq or OpenRouter.
- **Your own AI accounts**: AI and OpenAI workflow steps, and transcribing or describing Inbox attachments, use the AI account you connect in Chatigram, such as OpenAI, Google Gemini, Groq or OpenRouter. That provider runs the model, and it may charge your account.
- **Assistant replies**: a workflow that answers customers on a Line can use one of these models to write the reply.

Claude only adds or runs such a step when you ask, and names a paid service first.

## What it sends and where

- Everything goes to one place: your own Chatigram organization, through `https://app.chatigram.com/mcp/claude`. Claude sends the details of the task, such as page text, records you ask it to add, and workflow settings, and reads back what the task needs.
- The plugin contains only text files and an icon. It runs no programs or hooks on your computer and stores nothing itself.
- Passwords, card details and API keys are entered only on Chatigram's or the provider's own pages, never in the chat.
- Payments: Claude can set up how your shop takes orders, switch online payment on or off when you ask, and read sales. It has no tool to buy, pay, transfer or refund.
- Workflows you build can contact services you connect in Chatigram. Claude names a paid service and asks before it adds or runs one.

You can disconnect Chatigram in Claude's connector settings at any time.

## Help

- Documentation: https://docs.chatigram.com/
- Support and security reports: https://chatigram.com/contact/
- Privacy policy: https://chatigram.com/privacy/
- Terms: https://chatigram.com/terms/

Chatigram is made by IT KEY SOFTWARE.
