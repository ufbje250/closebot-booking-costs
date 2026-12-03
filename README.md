# Automated appointment booking chatbot: what CloseBot charges per message, where the booking lands, and the settings that decide whether it works

CloseBot's free plan books appointments for nothing as long as your agent stays under 100 messages a month. Past that you pay $0.08 a message on Free, get messages bundled into the Business subscription, or pay a flat $0.012 per message on Agency that agencies re-bill to clients. Every plan also runs on your own OpenAI or Anthropic API key, so model tokens are billed by your provider and never show up on CloseBot's invoice.

Three cost lines decide whether that adds up: base subscription, message volume, provider tokens. It's the part most comparisons skip, and it matters more for booking than for any other chatbot job, because a booking conversation is long. Someone asks about a service, checks a price, names a day, gives a name and an email. That's a dozen messages before a slot exists.

Below: the plan table, the actual path from "can I book Saturday?" to a calendar entry, and the three settings that decide whether the appointment gets written or the booking quietly fails.

> **The short version.** Prove the flow on Free with your real calendar. Move to Business once you're past roughly 100 messages a month and don't want to do overage arithmetic. Agency only makes sense if you're reselling agents to clients.
> 👉 [Start on the free plan and test a booking against your own calendar](https://app.closebot.com/a?fpr=li87)

## CloseBot plans compared

| Plan | What you get | Price | Billing | Get started |
| --- | --- | --- | --- | --- |
| **Free** | 100 messages a month; some advanced job-flow actions locked | $0, then $0.08 per message | No commitment | [Start free](https://app.closebot.com/a?fpr=li87) |
| **Business** | Messages included up to 100k AI replies; unlimited team seats and training uploads; 15+ templates; advanced agent actions | Base subscription, no per-message charge unless you switch on wallet overage | Monthly or annual | [Open the Business plan](https://app.closebot.com/settings?tab=subscription&plan=business&toggle=monthly&fpr=li87) |
| **Agency** | Flat $0.012 per message you can re-bill; white-label client portal; 50+ extra templates; 24/7 human support; separate client and agency wallets via Stripe | Base subscription plus $0.012 per message | Monthly or annual | [Open the Agency plan](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

CloseBot doesn't print a single flat monthly figure for Business and Agency on its plans page. The base amount appears when you select a plan and a billing cycle in the app, so treat the per-message rates above as the published half of the equation and the base as the half you confirm at checkout.

The cost components break down like this:

| Cost line | Free | Business | Agency |
| --- | --- | --- | --- |
| Included volume | 100 messages/mo | up to 100k AI replies | billed per message |
| Overage | $0.08 per message | opt-in wallet overage | $0.012 per message |
| AI provider tokens | your key, your bill | your key, your bill | your key, your bill |
| Knowledge storage | 1MB included, then $0.10–$3.00 per MB/month | same | same |

The Free tier's arithmetic turns fast. At 1,000 messages in a month you're paying $0.08 on 900 of them, which is $72 on top of a plan advertised as free. If your booking conversations average ten messages, that's 100 appointments. For a two-chair salon that's a real month; for a clinic it's a week. The overage isn't a penalty, it's a signal you've outgrown the tier.

## What happens between "can I book Saturday?" and a calendar entry

When a contact reaches the booking action, CloseBot sends a request to your connected calendar for available times and for that calendar's settings. User availability, calendar settings, meeting duration and the rest all get folded into the slots the agent offers. The agent isn't reading your opening hours and guessing; it's asking the calendar what's actually free.

You then choose which calendar receives the booking, by name or by calendar ID, from your connected sources. Pick the name from the dropdown and CloseBot generates the appointment title and short description for you. In practice that generated copy is usually fine, and you can edit it if your staff need a specific format on their end.

Two conditions have to be true before any of this works. The contact record needs a phone number or an email, because appointments can't be written to a contact without one. And the calendar has to answer. CloseBot treats a non-response from your CRM or calendar integration during the availability check as a booking failure, and you can attach a tag to the contact when that happens, which is the difference between a failure you notice and a lead who silently gives up.

The booking action isn't nailed to the end of the flow either. You can qualify a lead, book, then keep collecting intake details afterwards. For a clinic that means the appointment exists before the insurance questions start, which is usually the right order.

One design choice worth naming, because it changes drop-off. Some booking chatbots hand the customer a scheduling link with the slot preselected and let them confirm on the scheduling page. CloseBot writes the appointment inside the conversation. Fewer steps, no tab switch, and the customer never sees a calendar interface they have to interpret. The trade-off is that the write depends entirely on your calendar responding, and when it doesn't, the customer gets a failure tag rather than a fallback link.

## The three settings that break bookings

**Timezone.** CloseBot prioritises the timezone stored on the contact record. No timezone on the record means it falls back to your source or account timezone. For a local business where everyone books in the same city, that's invisible. For anyone taking bookings across timezones it's the single most common source of wrong-hour appointments, and the fix is documented: put an objective before the booking action that collects the timezone conversationally and updates the contact record, so the booking step reads the right one.

**Contact details.** Same pattern. No phone or email, no booking. Add a phone-or-email objective ahead of the booking objective and let the agent ask for it in the conversation instead of discovering the gap at the write.

**Rescheduling.** Off by default. You turn it on under Job Flow Settings → Important Business Info → conversational rescheduling. Once it's on, the agent can reschedule any appointment it finds for that contact, including ones it didn't book itself. That's convenient for the customer and worth a deliberate decision on your side, since it means the agent can move an appointment that came in through the phone.

If you run several locations or staff members, the calendar selection is where that gets handled. CloseBot can route one agent to different calendars, but the docs are specific about which identifier to use: the permanent calendar ID, not the custom ID you may have created yourself. The permanent one is the random string of letters and numbers. Using the wrong one is a documented cause of bookings landing in the wrong place.

👉 [Open the Business plan and check the base price against your monthly message volume](https://app.closebot.com/settings?tab=subscription&plan=business&toggle=monthly&fpr=li87)

## The cost line that isn't on the pricing page

Your AI provider bill is separate and CloseBot doesn't cover it. CloseBot V2 requires your own API keys, and the token cost of every conversation is charged by Anthropic or OpenAI directly. That's a different model from the credit-based tools in this category, where you buy a bundle of credits and the platform meters usage against it, and different again from platforms that charge a markup per message on top of their own inference.

Which model wins depends on your volume and how long your conversations run. A booking flow that asks five qualifying questions before offering a slot burns far more tokens than a "here's my link" bot. Price your own scenario: pull a typical conversation from your CRM, count the messages, and multiply. The $0.08 per message on Free and $0.012 on Agency are easy to model. The token side needs one real conversation to estimate, and you'll have that after a week on the free tier.

Storage is the small third line. Each account includes 1MB of knowledge library text, roughly a thousand pages, and extra space runs $0.10 to $3.00 per MB per month depending on how much you buy. Most service businesses never touch it.

## What the documentation doesn't answer

Reminders. CloseBot's booking article covers writing the appointment, not chasing it. Since the booking lands in your CRM calendar, reminder messages are typically a CRM workflow job, but confirm that on your own stack before you assume a no-show text goes out.

Channels. The booking docs describe the booking action and the calendar connection, not a channel list. Channel availability follows wherever your agent runs and which source it's connected to, so check that the channel you care about is covered before you build. If WhatsApp is your main channel, note Meta's 24-hour customer service window: a confirmation or reschedule sent as free text only reaches someone within 24 hours of their last message, which affects how you handle changes made days later.

Double-booking. The docs describe the availability request firing when a contact enters the booking action. They don't describe a second check immediately before the write. If you run tight, high-demand slots, ask support how the flow handles a slot taken mid-conversation. It's a two-minute question with a real operational answer.

## Who shouldn't buy this

If all you need is a booking page with a calendar behind it, a scheduling tool does that for less money and zero setup. A conversational agent earns its cost when the conversation does more than pick a time: explaining services, filtering people who aren't a fit, collecting intake answers, handling the questions that would otherwise sit in an inbox until Tuesday.

If the phone is how your customers actually book, chat booking doesn't replace it. This is a text agent writing to a calendar, not a voice receptionist, and the businesses that get burned are the ones that assumed the two were the same purchase.

And if you have no CRM or connected calendar to book into, there's nothing for the booking action to write to. Fix that first.

## Questions that come up before signing up

**Does it write into my calendar, or send a link?** It writes. The booking action requests live availability from your connected calendar and creates the appointment there, with the title and description generated from the calendar you select.

**Can customers reschedule themselves?** Only after you enable conversational rescheduling in Job Flow Settings. With it on, the agent can move any appointment it finds for that contact.

**What happens when a booking fails?** CloseBot counts a non-response from your CRM or calendar during the availability check as a failure and can tag the contact, so you have a list to work rather than a gap.

**Is the free plan time-limited?** No. It stays free as long as you stay at or under 100 messages a month, and you pay $0.08 per message beyond that rather than getting cut off.

**Do I need my own AI key?** Yes on V2. CloseBot requires your own provider keys and doesn't absorb the token cost.

## How to decide

Solo operator or a small shop testing whether conversational booking converts at all → Free, one agent, one calendar, one real week of conversations. You'll learn your average message count per booking, which is the number that decides everything else.

A business past 100 messages a month that wants a predictable bill → Business, because messages are included rather than metered, and the wallet overage is opt-in rather than automatic.

An agency building booking agents for clients → Agency, where $0.012 a message is the cost you mark up, and the white-label portal is the product you're actually selling.

Before you commit to either paid tier, do two things: run one full booking on Free against your live calendar, including a contact with no timezone set, so you see the failure mode rather than read about it. Then confirm the base subscription figure at checkout for both billing cycles, since that's the number CloseBot doesn't publish on the plans page.

👉 [Start on the free plan and run one real booking end to end](https://app.closebot.com/a?fpr=li87)
