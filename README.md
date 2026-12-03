# SeatSwiper MCP server

**Book a Resy, OpenTable or SevenRooms table from ChatGPT or Claude.** Add the SeatSwiper connector
at `https://www.seatswiper.com/api/mcp`, sign in, and ask for the table: SeatSwiper books it on your
own account the moment one opens.

SeatSwiper is a remote [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server. It
lets ChatGPT, Claude and any other MCP client watch hard-to-get restaurant tables on **Resy,
SevenRooms, and OpenTable** and book the table the moment one opens, whether that is new availability
or someone cancelling. The reservation is made on **your own account, in your own name**. Nothing is
resold, transferred, or listed.

This repository is the public documentation for the hosted connector. The server is **remote** (you
do not self-host it); you point your MCP client at the endpoint below and sign in.

## Set it up in three steps

1. **Add the connector** with the URL `https://www.seatswiper.com/api/mcp`.
   - **Claude:** Settings, Connectors, Add custom connector, paste the URL.
   - **ChatGPT:** Settings, Connectors, Advanced, Developer mode, Add, paste the URL.
2. **Sign in to SeatSwiper** when your assistant asks and click Allow. On your
   [SeatSwiper dashboard](https://www.seatswiper.com/dashboard), connect your Resy or OpenTable
   account (SevenRooms needs only your name and phone) and add a card.
3. **Ask for the table** in plain words, for example: *"Get me a table for 2 at Don Angie a week from
   Friday, around 8."* Your assistant confirms the restaurant, date, party size, time and fee with
   you, and SeatSwiper books it on your own account the moment a table opens.

Full guide: https://www.seatswiper.com/agents

## At a glance

| | |
|---|---|
| **Registry name** | `com.seatswiper/booking` ([official MCP registry](https://registry.modelcontextprotocol.io/v0/servers?search=seatswiper), active) |
| **Endpoint** | `https://www.seatswiper.com/api/mcp` |
| **Transport** | Streamable HTTP (remote) |
| **Auth** | OAuth 2.1 with dynamic client registration and PKCE, or an agent key (`Authorization: Bearer ss_ak_…`) |
| **Platforms** | Resy, SevenRooms, OpenTable |
| **Works with** | ChatGPT, Claude, Meta Muse, Instinct, and any MCP client |
| **Website** | https://www.seatswiper.com |
| **Guides** | https://guides.seatswiper.com |

## Why this exists

SevenRooms and OpenTable have no official agent connector of their own, so SeatSwiper is a clean way
to give an AI assistant real booking access to those platforms (and Resy), while every reservation
stays on your own account. You tell it the restaurant, date, party size, and the time window you
want; it watches the booking platform and grabs the table the instant one becomes available. Your
assistant sends SeatSwiper one request and SeatSwiper does the waiting, so the assistant never logs
in to Resy or OpenTable as you.

## Add it to any MCP client

Use the `www` host exactly as written. The apex domain redirects the connector POST and some clients
will not replay a redirected request.

```json
{
  "mcpServers": {
    "seatswiper": {
      "url": "https://www.seatswiper.com/api/mcp"
    }
  }
}
```

On first use the client walks you through the OAuth 2.1 sign-in and consent. Discovery metadata:

- `https://www.seatswiper.com/.well-known/oauth-authorization-server`
- `https://www.seatswiper.com/.well-known/oauth-protected-resource`

Headless agents and clients that take a header instead use an **agent key**: create one on the
SeatSwiper dashboard (the ✦ AI chip) and send it as `Authorization: Bearer ss_ak_…` or
`X-API-Key: ss_ak_…`. Keys last a year and can be revoked anytime.

Any booking action requires an explicit confirmation of the venue, date, party size, time window and
fee before anything is booked.

## Pricing

- The first booking is free.
- After that, a flat **$5 per successful booking**, charged only when it actually books you a table.
- A cancellation watch costs **$1 to start** (charged when the watch begins even if no table ever
  opens; that $1 is not covered by the free first booking), plus the same $5 when it wins your table.
- A prepaid tasting-menu booking (an experience the restaurant charges in full at booking) carries a
  **$10** fee instead of $5, only when it books.
- No subscription required. An optional SeatSwiper Unlimited membership ($125/year or $14.99/month)
  covers every fee. Fees through an AI assistant are identical to the web app.

Every fee: https://www.seatswiper.com/pricing

## Account safety

SeatSwiper is built not to get your Resy or OpenTable account banned: it uses no browser automation
and never asks for your password, a drop race is active only in the half minute around a release,
cancellation watches look for tables logged out, your account is never checked more than five
watches would check it, and an AI assistant sends SeatSwiper one request instead of logging in as
you. The assistant never sees your Resy, OpenTable or SevenRooms login or your card.

The design: https://www.seatswiper.com/account-safety

## What it books

- Resy, SevenRooms, and OpenTable reservations. It does not support Tock.
- It watches for an opening and grabs the table quickly. It can lose a race for a single seat, so it
  does not guarantee any specific reservation.
- It needs your reservation details connected so it can book as you.

## Is it legitimate?

Yes. SeatSwiper books on your own account, in your own name, for your own dinner. It does not resell,
transfer, or list reservations, and it is not a scalping service. You connect your own reservation
login and the table is yours.

## Links

- Connect an AI assistant: https://www.seatswiper.com/agents
- Pricing: https://www.seatswiper.com/pricing
- Account safety: https://www.seatswiper.com/account-safety
- Website: https://www.seatswiper.com
- Guides and explainers: https://guides.seatswiper.com
- Machine-readable summary: https://www.seatswiper.com/llms.txt
- Official MCP registry entry: https://registry.modelcontextprotocol.io/v0/servers?search=seatswiper

Maintained by George Yates, founder of SeatSwiper.
