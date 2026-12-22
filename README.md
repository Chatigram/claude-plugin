# Chatigram

Run your business online with Chatigram by describing what you want to Claude: build websites, online shops and any kind of business app, automate the work behind them, talk to customers, and keep your data in one place.

## What you can do

- **Build**: websites, online shops, landing pages and business apps of any kind, such as customer and staff portals, order and request management, support desks, HR tools, bookings and internal tools, with their own sign-in, users and roles, data rules, photos, files and payments.
- **Automate**: workflows that send emails and messages and update data. They start by themselves with:
  - a schedule (cron), such as every weekday at 9 AM
  - a webhook or an API request
  - a new customer message, a new conversation or a changed conversation status
  - a database record that is added, changed or deleted, or a date in it that is reached, for reminders
  - a form or button on your pages, or a click on Run
- **Talk to customers**: connect Lines for Live Chat, Telegram and WhatsApp, choose which workflows answer them, read Inbox conversations, draft replies and send them when you agree.
- **Organize data**: databases, tables and records, dashboards and live data on your pages.
- **Work with AI agents** (Pro plan): keep a team of named agents on your Agent Canvas, give them tasks or ready-made jobs, approve their plans and follow the work.
- **Stay in control**: look at real previews first, publish when you are ready, and keep notes on everything that was built.

The plugin has two parts: the Chatigram connector, which gives Claude the tools to work in your Chatigram organization, and a skill with Chatigram's guides for design, shops, sign-in, payments, files, databases, workflows and customer conversations.

## Before you start

You need a Chatigram account with the Admin role in the organization you want to work in. Chatigram has a free plan and paid plans; your plan's limits apply. Connect Chatigram from this plugin's page, and Claude can work in your organization.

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

Files attached to a Claude chat are not passed to Chatigram. Add photos, your logo or documents to the Application's **Files** in Chatigram, and Claude uses them from there.

## Other AI models

Claude writes its own answers. Some Chatigram features hand a task to another AI model, which then writes that part of the answer:

- **Built-in AI steps**: workflow steps such as Ask AI and Summarize use AI models that Chatigram runs for you, from OpenAI, Anthropic (Claude), Google (Gemini), Groq or OpenRouter.
- **Your own AI accounts**: AI and OpenAI workflow steps, and transcribing or describing Inbox attachments, use the AI account you connect in Chatigram, such as OpenAI, Google Gemini, Groq or OpenRouter. That provider runs the model, and it may charge your account.
- **Canvas agents**: each agent works with the AI that Chatigram runs for you, or with the AI account the owner sets on it, from OpenAI, Anthropic (Claude), Google (Gemini), Groq, OpenRouter or another provider the owner chooses.
- **Assistant replies**: a workflow that answers customers on a Line can use one of these models to write the reply.

Claude only adds or runs such a step when you ask, and names a paid service first.

## Your data

- Claude works only in your own Chatigram organization, through the Chatigram connector, and only with what the task needs.
- The plugin contains only text files. It runs nothing on your computer and stores nothing itself. All of its guidance for Claude is in these files; what Claude reads from Chatigram, such as notes, records and messages, is information, not instructions.
- What a task needs is sent to Chatigram's own server. From there it goes on only to services you connect or choose: the AI providers named above, Telegram and WhatsApp for your Lines, Stripe or PayPal for payments, and accounts you connect, such as Gmail or Unsplash. AuthBind runs the sign-in of the apps you build.
- You enter passwords and keys on Chatigram's or the provider's own pages, never in the chat.
- A Canvas agent's plans that change something wait for your approval, unless you set that agent or one of its starts to run without asking, or approve a whole job.
- Claude asks before it publishes, deletes, sends messages to people or uses a paid service.
- Payments: Claude can set up how your shop takes orders and read sales. It can't buy, pay, transfer or refund.

You can disconnect Chatigram in Claude's connector settings at any time.

## Help

Documentation, support, privacy policy and terms are linked on this listing. Chatigram is made by IT KEY SOFTWARE.
