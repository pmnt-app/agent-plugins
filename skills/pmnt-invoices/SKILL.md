---
name: pmnt-invoices
description: Create Ukrainian payment invoices with an NBU QR code in the user's pmnt account. Use the pmnt tools create_invoice, list_payees and list_payment_categories. Use this skill when the user wants to invoice a customer, bill someone, or request a bank transfer or an IBAN payment in Ukraine (UAH). Use it also to make a payment link or a payment QR code. Use it to turn a PDF or a photo of an invoice into a payment link.
---

# pmnt invoices

pmnt creates a payment invoice in the pmnt account of the user. The result is
a link to a payment page with a QR code in the NBU standard (National Bank of
Ukraine). The payer opens the link or scans the QR code in a Ukrainian banking
app and pays by bank transfer.

## Tools

The pmnt MCP server gives three tools. The client can add a prefix to the
names, for example `invoices`, `pmnt` or `pmnt_invoices`.

| Tool | Use | Changes data |
|---|---|---|
| `list_payees` | Businesses and bank accounts that can receive payments, and the default pair | No |
| `list_payment_categories` | Payment categories and their purposes | No |
| `create_invoice` | Creates one invoice and returns the payment link | Yes |

If the tools are not available, tell the user to connect and sign in to pmnt
in the settings of the assistant. Do not try to create the invoice in a
different way.

## Workflow

1. Get the data for the invoice from the request.
   - `purpose` is mandatory: 5 to 420 characters. The payer and the bank see
     it. Write it in the language of the request, usually Ukrainian.
   - `amount` is in UAH. Use digits and a point only, for example `1500` or
     `1500.50`. Do not add spaces or a currency sign.
   - If the user gives a PDF or a photo of an invoice, read the amount, the
     invoice number, the date and the subject from it. Make the purpose from
     them.
2. Select the payee.
   - Call `list_payees` one time in the conversation.
   - If the account has one business with one bank account, do not send
     `business_entity_id` or `bank_account_id`. The tool then uses the defaults.
   - If the account has more than one business or bank account and the user
     did not name one, ask which one to use. Show the names from
     `list_payees`.
   - Send the IDs from `list_payees` only. Do not make IDs.
3. Set the amount mode.
   - Fixed amount: send `amount`. Do not send `template`.
   - The payer enters the amount: do not send `amount`. Do not send
     `template`.
   - Send `template` only when the user asks that the payer can change the
     purpose or other fields.
4. Set the validity only when the user asks for it.
   - Use `validity` for `1d`, `7d`, `30d`, `end_of_month` or `none`.
   - Use `valid_until` for an exact date and time, with a time zone.
   - Do not send `validity` and `valid_until` together.
5. Set a payment category only when the user asks for one or names a type of
   payment. Call `list_payment_categories`, then send `category_code` and
   `purpose_code` together.
6. Set `requires_delivery` to `true` only when the user says that the payer
   must give a Nova Poshta address.
7. Show the user a short summary before you call `create_invoice`: the payee,
   the amount or "the payer enters the amount", the purpose and the validity.
   If the user already gave all of these values in the request, call the tool
   without a new question.
8. Call `create_invoice` one time for each invoice. If the call returns a
   link, do not call the tool again for the same invoice.
9. Give the user the payment link exactly as the tool returns it. Tell the
   user to send the link to the payer.

## Rules

- Do not ask the user for an IBAN, a tax ID, card data or a password. The
  payee data comes from the pmnt account.
- Do not change the payment link. Do not make a QR code image yourself. The
  payment page shows the QR code.
- pmnt does not hold or move money, and it does not start a transfer. Do not
  say that the payer paid. pmnt has no tool that reads the payment status.
- The currency is UAH only. If the user asks for a different currency, say
  that pmnt invoices are in UAH and ask for the amount in UAH.
- `private_note` is for the account owner only. Do not put text for the payer
  in it. Use `message_for_payer` for text that the payer must see.

## Tool messages

If a tool returns one of these messages, tell the user what to do. Do not
call the tool again until the user did it.

| Message starts with | Tell the user |
|---|---|
| Sign-in is required | Connect the pmnt account again in the settings of the assistant. |
| No pmnt account is linked | Sign in or create an account at https://app.pmnt.app with the same sign-in. |
| Your pmnt subscription or trial is not active | Read the plans at https://pmnt.app/pricing. |
| Your pmnt account has no business with a bank account | Add a business and a bank account at https://app.pmnt.app. |
| Too many invoices in a short time | Wait one minute, then try again. |
| The pmnt service is not available now | Try again later. |

## Examples

Request: "Create an invoice for 500 UAH for consulting services, valid for 7
days."

```json
{"purpose": "Оплата за консультаційні послуги", "amount": "500", "validity": "7d"}
```

Request: "Make a payment link for a donation to the school fund. The payer
enters the amount."

```json
{"purpose": "Благодійний внесок до шкільного фонду"}
```
