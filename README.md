# WhatsApp Support Demo

An interactive demo of a support process for the WhatsApp API. Five sample tickets go from request to triage, solution and result, and a small results panel updates as they are resolved.

**This is a demo.** Every client, message and time is made up. It is not a real support desk and is not affiliated with or endorsed by Meta or WhatsApp.

## What it shows

| Ticket | Error code | Likely cause |
| --- | --- | --- |
| Reply not delivered | 131047 | More than 24 hours since the customer's last message |
| Template not found | 132001 | Wrong language code |
| Access expired | 190 | Temporary access token still in use |
| Payment problem | 131042 | No valid payment method |
| Missing information in template | 132000 | Fewer values sent than the template expects |

Each ticket includes the checks, the steps to fix it and a plain-language reply to the client. The results panel shows SLA, resolved cases, cases on hold and median first response, with a sample SLA target. The page is available in English, Portuguese and Spanish.

## How to open it

**[Open the live demo](https://rob-0079.github.io/whatsapp-support-demo/)**, or download `index.html` and open it in a browser. There is nothing to install.

Error meanings follow [Meta's public documentation](https://developers.facebook.com/documentation/business-messaging/whatsapp/support/error-codes).

## Author

[Robson Evangelista](https://www.linkedin.com/in/robson-evangelista/)

All rights reserved.
