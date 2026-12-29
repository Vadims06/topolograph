---
description: "Activate a self-hosted Topolograph 3: copy the activation request, get an activation code on topolograph.com and paste it, renew it and keep it across upgrades."
---

# Activating a Self-Hosted Server

A self-hosted Topolograph 3 works right after installation. An activation code
turns on the functions that need one:

| Function | Without a code | With a code |
| --- | --- | --- |
| LSDB and YAML upload, graph, paths, failure simulation, reports | ✅ | ✅ |
| BGP topology from a BMP Watcher in **Topology only** mode | ✅ | ✅ |
| OSPF, IS-IS and BMP Watchers with events, event history | ❌ | ✅, up to 3 Watchers per installation, BMP in **Topology only** mode not counted |
| Adding or changing [TE tunnels](../analysis/mpls-te-tunnels.md), also in a YAML diagram | ❌, stored tunnels stay readable | ✅ |
| Sign-in through the organisation's provider (OpenID Connect) | ❌ | ✅ |

The server does not contact topolograph.com for this: you carry two strings
between the two sites by copy and paste, so a server without Internet access can be
activated too.

## Get and install a code

1. On your server, sign in as the administrator, the account from
   `TOPOLOGRAPH_WEB_API_USERNAME_EMAIL` in `.env`, and open **Settings** →
   **Activation**. Other accounts do not see this tab.
2. Copy the **Activation request**. It is accepted for one hour and only once; reload the
   page for a new one.
3. On [topolograph.com](https://topolograph.com), sign in with a confirmed email, open
   **Settings** → **Activation codes**, paste the request and press **Get activation code**.
4. Copy the code, paste it into **Activation code** on your server and press **Activate**.

The tab then shows **Active until** with the end date and the list of functions.
Now [add a Watcher](../monitoring/index.md) on the Monitoring page.

## Renew

Repeat the same steps before the end date. The new code replaces the old one, and
running Watchers take it over by themselves.

When a code ends, Watchers stop and tunnels can no longer be changed. Graphs,
events and tunnels already stored stay on the server and can be viewed. Watchers
continue after a new code is installed; changes in the network during the pause are
not in the event history.

## Keep the installation key

A code belongs to one installation. Its key is created at the first start and lies,
together with the code, in the Docker volume `activation`. The volume survives
`docker compose pull` and `docker compose up -d`. `docker compose down -v`
deletes it: the server then has a new **Installation ID**, needs a new code, and its
Watchers have to be added again. Back up the volume together with the database and
keep the copy private.

## If the code is refused

| Message | What to do |
| --- | --- |
| The activation code is damaged or made for another version | Copy the whole string again |
| This activation code was issued for another installation | Get a code with the request shown on this server |
| The server clock is behind the activation code | Set the server time, for example with NTP |
| The activation request has expired | Reload the page and copy the new request |

---

**Next:** [Real-time monitoring →](../monitoring/index.md)
