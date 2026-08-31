# Order & Table Parser (n8n Workflow)

An automated restaurant front-desk assistant built with n8n. It receives a customer's free-text message via a webhook, uses an LLM (Groq - `openai/gpt-oss-20b`) to determine whether it's a food order or a table reservation, extracts the relevant details, and routes a notification to the right team (Kitchen or Reception) via Telegram.

## Workflow Overview

![Workflow Screenshot](workflow-screenshot.png)

## How It Works

1. **Webhook - Customer Message**: Listens for incoming POST requests containing a customer's message, phone number, and chat ID.
2. **Prepare Message**: Extracts and structures the incoming fields (customer message, phone, chat ID).
3. **Groq - Analyze Message**: Sends the customer's message to an LLM (via Groq), which returns a structured JSON classification containing:
   - `request_type` ("order" or "reservation")
   - `items` (array of `{name, quantity}` for orders)
   - `party_size` (number of people, for reservations)
   - `time` (mentioned time, for reservations)
   - `estimated_total` (estimated price, for orders)
4. **Extract Order Details**: Parses the LLM's JSON output and merges it with the customer's original data.
5. **Send to Kitchen / Send to Reception**: Sends a formatted Telegram notification to the kitchen (for orders) and/or reception (for reservations) team, in parallel.
6. **Respond to Webhook**: Returns a confirmation JSON response to the original request.

## Requirements

- [n8n](https://n8n.io/) instance (self-hosted or cloud)
- Groq API credentials (for the LLM chat model node)
- Telegram Bot credentials (for kitchen and reception notifications)

## Setup

1. Import `order_table_parser.json` into your n8n instance.
2. Configure your **Groq** credentials on the "Groq Chat Model" node.
3. Configure your **Telegram Bot** credentials on the "Send to Kitchen" and "Send to Reception" nodes, and replace the placeholder chat IDs (`YOUR_KITCHEN_CHAT_ID`, `YOUR_RECEPTION_CHAT_ID`) with your own Telegram chat IDs.
4. Activate the workflow and send a POST request to the webhook URL with the following JSON body:

```json
{
  "message": "I'd like to order 2 pizzas and a coke",
  "phone": "+201234567890",
  "chat_id": "optional-telegram-chat-id"
}
```

## Files

- `order_table_parser.json` — The n8n workflow export file.
- `workflow-screenshot.png` — Screenshot of the workflow canvas.
