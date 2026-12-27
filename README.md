# Case: Santa calls, answered by AI

In December 2025, children in Denmark could get a phone call from Santa. A parent booked a time, the phone rang, and an AI Santa talked with the child in Danish, live. The product was called HejJulemand and was my own.

## The season in numbers

Measured from the phone log, 4 to 30 December 2025. My own test calls are removed.

| | |
|---|---|
| Calls placed | 419 |
| Answered | 380 (91 %) |
| Conversations longer than one minute | 232 |
| Average length | 2 minutes |
| Busiest day | 95 calls placed |
| Technical failures | 3 % |
| Phone cost for the season | USD 49 |

## How it worked

```mermaid
flowchart LR
  Parent([Parent]) --> Site[Booking site]
  Site --> DB[(Bookings)]
  DB --> Job[Job that checks every minute]
  Job --> Call[Phone call through Twilio]
  Call --> Stream[Live audio stream]
  Stream <--> Voice[ElevenLabs voice agent]
  Call --> Child([Child])
```

- **Booking:** a React web app built in Bolt, with Stripe for payment. A small maths question is there to make sure an adult books.
- **Scheduling:** a job in Supabase runs every minute, finds the next booking that is due and starts the call. If a call cannot be started, it tries again, up to three times.
- **Phone:** Twilio carries the call and streams the sound both ways.
- **Conversation:** an ElevenLabs voice agent speaks Danish in short sentences. It gets the child's name, age and chosen theme from the booking.
- **Interruptions:** when the child starts talking, Santa's queued sound is cleared, so he stops and listens.

## What went wrong

- **The launch failed.** Every call failed on the first two days, 30 November and 1 December. The working season started on 4 December.
- **Some hung up quickly.** 15 % ended within 15 seconds. Few calls failed technically, so I looked at the experience: Santa took about 2.2 seconds to answer, and that is a long silence on the phone.
- **The free call did not sell the next one.** The first call was free, and very few families bought more.
- **The database could not be trusted.** The app often failed to save how a call ended. The phone log became the only reliable source for the numbers above.

## What I would do differently

1. **Tell the child it is a computer Santa.** A helper elf with another voice can say so before Santa comes on. EU rules now require people to be told when they are talking to AI, and children need it in words they understand.
2. **Rehearse the launch** with real phones and the expected number of calls.
3. **Work on response time first.** It matters more than a better voice.
4. **Log the outcome of every call** from day one, and compare it with the phone company's log.
5. **Test the price before the season.** Demand for a free call says little about what people will pay.

## Privacy

This page only shows totals. It contains no names, phone numbers, recordings or transcripts.

## Status

The season is over, and calls cannot be booked.

---

[Jesper Beckmann](https://www.beckmann.works) · AI implementation for commercial teams
