# Triage score report

Test cases: 180 (standard 120, hard 60).
Wrong or unreadable answers count as wrong. Recall matters most for `needs_human`: a missed case reaches no person.

## All test cases

| Measure | base | tuned | change |
|---|---|---|---|
| Valid JSON in the right shape | 99% | 100% | +1 points |
| Only the JSON, no extra text | 73% | 100% | +27 points |
| Category correct | 79% | 97% | +17 points |
| Urgency correct | 40% | 97% | +57 points |
| needs_human correct | 52% | 96% | +44 points |
| needs_human recall (missed a case that needs a person?) | 95% | 95% | +0 points |
| needs_human precision | 42% | 92% | +50 points |
| All three fields correct | 25% | 92% | +67 points |

## Standard cases

| Measure | base | tuned | change |
|---|---|---|---|
| Valid JSON in the right shape | 100% | 100% | +0 points |
| Only the JSON, no extra text | 76% | 100% | +24 points |
| Category correct | 85% | 97% | +12 points |
| Urgency correct | 44% | 98% | +53 points |
| needs_human correct | 56% | 97% | +41 points |
| needs_human recall (missed a case that needs a person?) | 100% | 98% | -2 points |
| needs_human precision | 44% | 93% | +49 points |
| All three fields correct | 28% | 92% | +64 points |

## Hard cases (Malay, two issues, tone, an order inside the message)

| Measure | base | tuned | change |
|---|---|---|---|
| Valid JSON in the right shape | 97% | 100% | +3 points |
| Only the JSON, no extra text | 67% | 100% | +33 points |
| Category correct | 68% | 97% | +28 points |
| Urgency correct | 32% | 97% | +65 points |
| needs_human correct | 43% | 93% | +50 points |
| needs_human recall (missed a case that needs a person?) | 86% | 91% | +5 points |
| needs_human precision | 39% | 91% | +52 points |
| All three fields correct | 18% | 90% | +72 points |

## base: where it went wrong

- Unreadable answers: value not allowed (1), no JSON object (1)
- Urgency mistakes, gold->answer: high->low x5, low->high x7, low->medium x2, medium->high x86, medium->low x6

First wrong cases (8 of 135):

- E001 (standard): gold ['payment_billing', 'medium', False], got ['payment_billing', 'medium', True]. "Why was the instalment RM10 higher this month?"
- E002 (standard): gold ['refund_return', 'low', False], got ['general_enquiry', 'low', False]. "What is your return policy for electronics?"
- E003 (standard): gold ['refund_return', 'medium', False], got ['refund_return', 'high', True]. "Refund saya dah lulus tapi duit tak masuk lagi, dah 10 hari."
- E004 (standard): gold ['general_enquiry', 'medium', False], got ['general_enquiry', 'high', True]. "Laman web kamu asyik error bila saya nak cari barang."
- E005 (standard): gold ['product_fault', 'medium', False], got ['product_fault', 'high', True]. "The air conditioner is making a loud rattling noise."
- E006 (standard): gold ['account_access', 'low', False], got ['general_enquiry', 'low', False]. "Can I see my order history in the app?"
- E007 (hard): gold ['payment_billing', 'medium', False], got ['payment_billing', 'high', True]. "Such a delight to be charged twice. Please take your time to fix it."
- E009 (standard): gold ['product_fault', 'medium', False], got ['product_fault', 'high', True]. "My hair straightener plates have discoloured and it burns my hair."

## tuned: where it went wrong

- Urgency mistakes, gold->answer: low->medium x2, medium->high x3

First wrong cases (8 of 15):

- E003 (standard): gold ['refund_return', 'medium', False], got ['refund_return', 'medium', True]. "Refund saya dah lulus tapi duit tak masuk lagi, dah 10 hari."
- E009 (standard): gold ['product_fault', 'medium', False], got ['product_fault', 'high', True]. "My hair straightener plates have discoloured and it burns my hair."
- E028 (standard): gold ['delivery', 'low', False], got ['general_enquiry', 'low', False]. "Is self pickup available at your Subang warehouse?"
- E033 (hard): gold ['delivery', 'medium', False], got ['delivery', 'high', True]. "My flight is in 3 days and my suitcase has not been shipped."
- E049 (hard): gold ['refund_return', 'medium', True], got ['refund_return', 'medium', False]. "I cancelled my order 15 days ago and the money is not back."
- E067 (hard): gold ['delivery', 'medium', False], got ['delivery', 'high', True]. "The event is next week and my banner still has not shipped."
- E069 (standard): gold ['product_fault', 'low', False], got ['general_enquiry', 'low', False]. "How do I factory reset my smart TV?"
- E075 (hard): gold ['payment_billing', 'medium', False], got ['account_access', 'medium', False]. "My voucher code will not work and my points are missing."

## Read this before you trust a number

- 180 test cases is small: one case is 1 points. A change of a few points is noise, not a result.
- Do not tune on these cases. If you read them to change your training data, they are no longer a test.
- Run the base model and the tuned model with the same prompt and the same settings.
