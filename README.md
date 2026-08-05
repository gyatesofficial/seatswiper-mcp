# SeatSwiper MCP server

**Book hard-to-get restaurant reservations from your AI assistant, on your own account.**

SeatSwiper is a remote [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server. It
lets an AI assistant (Claude and other MCP clients) watch hard-to-get restaurant tables on **Resy,
SevenRooms, and OpenTable** and book the table the moment one opens, whether that is new availability
or someone cancelling. The reservation is made on **your own account, in your own name**. Nothing is
resold, transferred, or listed.

This repository is the public documentation for the hosted connector. The server is **remote** (you
do not self-host it); you point your MCP client at the endpoint below and sign in.

## At a glance

| | |
|---|---|
| **Registry name** | `com.seatswiper/booking` ([official MCP registry](https://registry.modelcontextprotocol.io/v0/servers?search=seatswiper), active) |
| **Endpoint** | `https://www.seatswiper.com/api/mcp` |
| **Transport** | Streamable HTTP (remote) |
| **Auth** | OAuth 2.1 with dynamic client registration and PKCE |
| **Platforms** | Resy, SevenRooms, OpenTable |
| **Website** | https://www.seatswiper.com |
| **Guides** | https://guides.seatswiper.com |

## Why this exists

SevenRooms and OpenTable have no official agent connector of their own, so SeatSwiper is a clean way
to give an AI assistant real booking access to those platforms (and Resy), while every reservation
stays on your own account. You tell it the restaurant, date, party size, and the time window you
want; it watches the booking platform and grabs the table the instant one becomes available.

## Add it to your MCP client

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

Any booking action requires an explicit confirmation before anything is booked.

## Pricing

- The first booking is free.
- After that, a flat **$5 per successful booking**, charged only when it actually books you a table.
- A cancellation watch costs **$1 to start** (charged when the watch begins even if no table ever
  opens; that $1 is not covered by the free first booking), plus the same $5 when it wins your table.
- No subscription. Fees are identical to the web app.

## Honest limitations

- It books on Resy, SevenRooms, and OpenTable only. It does not support Tock.
- It watches for an opening and grabs the table quickly. It can lose a race for a single seat, so it
  does not guarantee any specific reservation.
- It needs your reservation details connected so it can book as you.

## Is it legitimate?

Yes. SeatSwiper books on your own account, in your own name, for your own dinner. It does not resell,
transfer, or list reservations, and it is not a scalping service. You connect your own reservation
login and the table is yours.

## Links

- Website: https://www.seatswiper.com
- Guides and explainers: https://guides.seatswiper.com
- Official MCP registry entry: https://registry.modelcontextprotocol.io/v0/servers?search=seatswiper

Maintained by George Yates, founder of SeatSwiper.
