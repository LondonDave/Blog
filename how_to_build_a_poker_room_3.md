# I Built a Poker Server in 2002. Here's How I'd Do It Now

## tl;dr
In 2002 I set out to build a real-money online poker room, and we had to invent our own scaling, failover and recovery. This is the story of what has changed in the 25 years since, and how Cloudflare's Durable Objects and workerd, its open-source runtime, are close to providing scalable, robust real-time infrastructure out of the box.

## The early years of online poker
Internet poker started in 1998, when Planet Poker launched on a very new World Wide Web. Live poker was a minority interest at the time, barely tolerated by the big casinos, and getting online meant a dial-up modem and a certain amount of dedication.

Planet Poker was clunky, but it built a modest following and proved that real-money poker could work online. Then, in an extraordinary act of hubris, they published their card-shuffling algorithm on their website. It turned out to be easily exploitable, and the site faded away.

In 2000 a much more technically capable company, Paradise Poker, launched a slicker cardroom built on the latest technology. Better features and better stability made it the clear industry leader, until better-funded marketing-led companies eventually took over.

## Big Bet Poker
In the late 90s I worked as an IBM project manager for a film company in Hollywood, and in my spare time I learned to play poker in the cardrooms of South LA. Back in London, I could see the web was about to take off, so I decided to build a cardroom of my own: Big Bet Poker, specialising in English-style pot-limit hold'em tournaments. How hard could it be?

There were far fewer technology choices 25 years ago. The operating system was either Windows or a brand of Unix; as a development language you could choose Java or C++; the database was either MySQL or Postgres and for real-time updates either sockets or HTTP polling.

I built a play-money prototype on Linux using Java, MySQL and sockets. The game logic was plain old Java objects, the lobby was an HTML page and the poker table was a simple Java applet.

![Big Bet Poker lobby](bigbetpoker_lobby.png)

![Big Bet Poker table](bigbetpoker_table.gif)

About 50 people came to play every night, and I gave away around £50 a week in prizes.

In early 2002 a Toronto-based casino company bought the site, and we set about turning it into a real-money poker room. That meant extending the game logic to limit and no-limit betting, Seven Card Stud and Omaha; integrating with the casino back office; and building a downloadable C++ client with a lobby, tables and skins.

At that point we sat down and thought hard about the server architecture.

## Why poker servers are hard
The late 90s were the Wild West of online gambling, and web casinos and sportsbooks flourished. Their requirements were fairly simple: plain HTTP was enough for casino games and sports odds, and scheduled downtime was acceptable.

A poker server is much more demanding. It has to be:

- **Real-time.** Every player action must reach everyone else at the table immediately. A player who takes longer than 20 seconds to act is timed out.
- **Scalable.** Some sites were advertising $1m tournaments, so we expected thousands of concurrent players.
- **Robust.** A poker room needs a critical mass of busy tables to attract new players. An unplanned outage is an inconvenience for a sportsbook or casino; for a poker room it is a death sentence. If a game stops, it must be back without losing player money within a minute or the players drift away and never return.
- **Always on.** Play runs 24/7, so software updates have to roll out without downtime.

As an application developer I was preoccupied with game features, UX and data and would have preferred the infrastructure to handle these requirements out of the box. Nothing available at the time did that and kept the data safe too, so we had to roll our own.

We needed several servers with automatic failover. We had lobby servers, table servers and a monitor listening for heartbeats from each one. If a server's heartbeat stopped, its tables were reassigned to other servers and the players' clients were sent the new address.

One morning the system logs showed something strange. Our servers lived in a machine room in Antigua. The previous evening a cleaner needed a power socket for the hoover and unplugged the server running the freeroll tournament. To our surprise and delight, the tournament had carried on from a backup machine.

We launched in early 2003, but we had missed the window for cheap player acquisition. Without a large marketing budget we struggled on for a couple of years, then recouped our losses by selling the software to another gaming group.

## What we got wrong
The system worked, but it had some big weaknesses. I've thought a lot over the past 25 years about how the system could be improved with modern technology.

### 1. Client development was difficult and expensive
We needed a team of C++ engineers to build and test a downloadable client. Modern HTML5 would make that development much easier.

### 2. One thread per player
Java 1.3 needed a dedicated thread for every socket connection, so each server topped out at about 600 players. That was fine for cash games, but our tournament logic could only run on a single server.

Two possible technologies emerged:

- **Non-blocking IO.** Network servers spend most of their time waiting for input. If every wait ties up a heavyweight thread, the server can't scale. If waits don't block, one process can handle thousands of connections at once. Java eventually got NIO, but it was awkward to use and hard to combine with SSL. Node.js, released by Ryan Dahl in 2009, built a JavaScript runtime around an event loop and non-blocking IO, and could handle thousands of websockets in a single process.
- **Lightweight threads.** Go, announced the same year, solved the same problem in a different way using cheap goroutines.

### 3. Hand-crafted failover and recovery
Our recovery mechanism was bespoke, lightly tested and probably fragile.

The Erlang world had solved this decades earlier. Erlang was built for telephone exchanges, and its virtual machine, BEAM, restarts failed processes automatically. It can also link servers together, so that work can be moved to another machine if one fails, although that takes more setting up. That's essentially what our recovery code did, but on properly tested foundations. Elixir, a modern language on top of BEAM, appeared in 2012, and some sportsbooks adopted Erlang and Elixir when they needed real-time in-play betting. WhatsApp and Discord also use BEAM.

It isn't a free lunch, though. You swap the problem of designing a recovery mechanism for the problem of running a BEAM operation, and Erlang engineers are thin on the ground in Antigua or Stoke. BEAM is also focused on keeping programs running rather than keeping data safe. It has its own database, Mnesia, but it can be tricky to set up.

### 4. Recovery only to the start of a hand
After a failure we could only restart a table from the beginning of the current hand, not from the last action.

The root cause was in the game design: most of the table state lived inside running Java objects. A cleaner design separates code from state. Each player action would:

- load the current table state
- validate the action
- apply it and commit the new state
- broadcast the new state to the table

Then you could recover to the very last action. The catch is that every action now means a database read and write, which could swamp a remote database. Ideally the state would be cached on the table server and only copied remotely for recovery, but how to implement this was unclear.

### 5. The database was a single point of failure
Everything depended on one database server. Making a database fully robust means replicating database servers and running a complicated consensus service to ensure a unique leader is determined if one fails. That was beyond our capabilities.

## An idea whose time has come

Progress had been made, but if you wanted a real-time system that both recovered automatically and kept its data safe, you still needed to roll your own.

Then a series of developments changed the whole picture:

- **SQLite came back into fashion.** In the late 2010s developers such as David Crawshaw argued that all but the very largest services could run on a single server with an embedded SQLite database, with no separate database tier.
- **Litestream**, developed by Ben Johnson, continuously streams SQLite changes to an S3 bucket for data recovery. That's exactly the "local cache, remote backup" design from problem 4.
- **Cloudflare invented Durable Objects.** Announced in 2020, these are the main stateful primitive in Cloudflare's JavaScript runtime for serverless edge computing. Workers handle requests; Durable Objects maintain state, each now with its own SQLite database and websocket support. Workflows, Queues and other primitives are built on top of them.
- **S3 got conditional writes.** At the end of 2024 Amazon added conditional writes to S3: an atomic write that succeeds only if the target object meets a specified condition. That sounds obscure, but it means that by writing timestamped leases, S3 can act as the referee that decides which server is primary. Now you can push the hard part of consensus down to S3 and build something simple on top.
- **Ryan Dahl launched celld** in August 2026. It was designed to allow Durable Objects to run outside of the Cloudflare service. It combines:
    - the programming model of Cloudflare's Workers and Durable Objects
    - SQLite for local state
    - LTX, Litestream's format for shipping database changes
    - Amazon S3 or Google Cloud Storage for durable storage
- **Cloudflare bought Deno, Ryan Dahl's company,** in October 2026. Cloudflare already had workerd, the open-source runtime that powers Workers, but it couldn't run Durable Objects across several machines. In December the ideas from celld arrived in workerd as an experimental clustering feature.

Here's how it works:

Multiple workerd instances connect to a shared storage bucket, such as Amazon S3 or Google Cloud Storage. For each Durable Object, one instance takes responsibility for handling its operations, and requests arriving at other instances are forwarded to it. The responsible instance holds a lease, recorded in the bucket, which it has to keep renewing. If its machine fails, the lease runs out and another instance takes over, using the state saved in the bucket.

## How I'd build it today
I haven't built anything with workerd yet, but here's how I'd expect a poker room to map onto it.

- **Each table is a Durable Object.** It holds the table's state in its own SQLite database and the websockets of the players sitting at it.
- **The lobby is a Durable Object.** The Durable Object keeps the list of tables and routes players to their table.
- **Tournaments coordinate tables** through a Workflow or a tournament Durable Object that balances players and breaks tables as the field shrinks. Because it isn't tied to one server, a tournament isn't limited by a single server's capacity.
- **The client is a web page.** HTML5 and websockets replace the downloadable C++ client, so there's nothing to install and one codebase to maintain.

A player's bet then goes like this:

1. The bet arrives over the player's websocket at the table's Durable Object.
2. The Durable Object checks it against the current state in its local SQLite database.
3. It commits the new state locally, and the change is sent automatically to the bucket. The write is only confirmed once the bucket has it.
4. Once the write is confirmed, it broadcasts the new state to everyone at the table.

Waiting for the bucket may delay bets by about 100ms, but on a poker table nobody will notice. Future versions may confirm the write after a local copy.

And when the cleaner unplugs a machine? Its lease runs out, another machine claims its tables and restores each one to its last confirmed action. The players' websockets will have dropped, so the clients will reconnect and reload the table. In early tests this all takes about 20 seconds. You can see Ryan Dahl himself doing a demo: [Ryan Dahl Demo](https://cloudflare.tv/videos/self-hosting-durable-objects)

It's early days. The clustering in workerd is an experimental first release and isn't ready for production, so I wouldn't run a real-money poker room on it yet. But the design promises around a thousand active tables per machine, recovery from a dead machine in about 20 seconds, no lost player actions and no database server to fail. We spent 6 months building something less capable in 2002, and soon it could be available off the shelf.

Finally I get to scratch my 25-year itch.
