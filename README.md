<!--overview-start-->

# GoToCapital

### Seize the means of socialization.

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](LICENSE)
[![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)](https://go.dev/)
[![ActivityPub](https://img.shields.io/badge/ActivityPub-Enabled-purple)](https://activitypub.rocks/)
[![Status](https://img.shields.io/badge/Status-Early_Development-orange)](https://github.com/dmitriiweb/gotocapital)
[![GitHub Stars](https://img.shields.io/github/stars/dmitriiweb/gotocapital)](https://github.com/dmitriiweb/gotocapital/stargazers)

**GoToCapital** is a lightweight, self-hosted social networking server
written in Go, built on top of the ActivityPub protocol.

An independent fork of [GoToSocial](https://codeberg.org/superseriousbusiness/gotosocial),
designed for individuals and small communities who want to own their
social infrastructure.

Run your own server. Choose your own rules. Participate in the Fediverse.

No shareholders to please. No engagement quotas to meet.
No central authority to ask for permission.

Just you, your server, and the people you choose to connect with.

> [!IMPORTANT]
> GoToCapital is in early development. The current codebase is largely
> inherited from GoToSocial. Our own features and improvements are being
> developed incrementally.

<!--overview-end-->

<!--body-1-start-->

## Why GoToCapital?

We believe that your social network is your social capital.

Your relationships, reputation, conversations, and communities are
valuable. You should have the freedom to decide how they are managed,
where they are hosted, and who gets to participate.

The Fediverse makes this possible.

We want to make it easy.

GoToCapital aims to bring together the resource efficiency of GoToSocial,
a modern web experience, powerful administration tools, and optional
AI capabilities in a single, self-hosted platform.

Something you can run on a modest VPS and actually enjoy using every day.

## Our Principles

### Individual sovereignty

You control your instance, your data, and your experience.

### Freedom of association

Everyone is free to decide who they interact with, follow, block,
or federate with. That freedom works in both directions.

### Decentralization

Independent servers, open protocols, and voluntary cooperation.
No central platform gets the final say.

### Simplicity

Running a social network shouldn't require a Kubernetes cluster,
a distributed message broker, and a full-time DevOps engineer.

### Privacy

No built-in advertising. No behavioral tracking.
No mandatory external services.

### Choice

Use the built-in interface or bring your own client.
Enable AI or leave it disabled. Customize your instance as you see fit.

### Open source

Read it. Run it. Modify it. Fork it.

Yes, even if we disagree with you.

## Features

GoToCapital inherits a solid foundation from GoToSocial.

| Feature | Status |
|---------|--------|
| ActivityPub federation | Available |
| Mastodon-compatible client API | Available, partial compatibility |
| SQLite and PostgreSQL | Available |
| Lightweight Go backend | Available |
| Posts, replies, boosts, and favourites | Available |
| Media attachments | Available |
| Custom emoji | Available |
| Content warnings and filters | Available |
| Account and domain moderation | Available |
| User and instance settings | Available |
| Docker deployment support | Inherited from upstream |
| Integrated social web client | Planned |
| Extended administration dashboard | Planned |
| AI-powered translations | Planned |
| Thread summarization | Planned |
| Personalized feeds | Planned |
| Advanced interface customization | Planned |

## Roadmap

### Phase 1 — Foundation

Establish a reliable foundation for independent development.

- [ ] Complete project rebranding
- [ ] Audit the inherited codebase
- [ ] Identify and fix existing bugs
- [ ] Review performance and resource consumption
- [ ] Improve developer experience
- [ ] Establish independent CI/CD and release pipelines
- [ ] Publish official Docker images
- [ ] Document migration from GoToSocial

### Phase 2 — The Web Experience

Open your domain, log in, and start using your social network.

- [ ] Integrated web client based on Phanpy
- [ ] Responsive desktop and mobile interface
- [ ] Home, local, and federated timelines
- [ ] Rich conversation and thread views
- [ ] Media browsing
- [ ] Notifications
- [ ] Bookmarks and lists
- [ ] Multiple account support
- [ ] Custom themes
- [ ] Progressive Web App support

Third-party clients will remain supported.

### Phase 3 — Administration

Manage your instance without having to SSH into your server
every time something goes wrong.

- [ ] Instance overview and health dashboard
- [ ] User and registration management
- [ ] Moderation workflow improvements
- [ ] Federation management and diagnostics
- [ ] Media storage management
- [ ] Background job monitoring
- [ ] Instance configuration
- [ ] Backup and maintenance tools
- [ ] Administrative audit log

### Phase 4 — Optional Intelligence

Make AI useful without making it mandatory.

- [ ] On-demand post translation
- [ ] Automatic translation preferences
- [ ] Conversation and thread summaries
- [ ] Intelligent content filtering
- [ ] Personalized feed ranking
- [ ] Semantic search
- [ ] Configurable AI providers
- [ ] Support for locally hosted models
- [ ] Per-user AI preferences

AI features will be opt-in.

The chronological timeline will remain available.
The server will remain fully functional without an AI provider.

Your GPU is your property, too.

### Phase 5 — Make It Yours

Give instance owners and users greater control over their experience.

- [ ] Custom branding
- [ ] Advanced theming
- [ ] Customizable navigation
- [ ] Configurable feature availability
- [ ] Custom feed rules
- [ ] Improved data portability

Roadmap priorities may change as the project evolves.

## Design Goals

We want GoToCapital to be suitable for:

- A single person running a personal Fediverse instance.
- A family or group of friends.
- A small independent community.
- An organization hosting its own social network.

The primary goal is to make small instances excellent.

### What we want to preserve

- Low memory and CPU consumption.
- Simple deployment.
- SQLite support.
- Minimal infrastructure requirements.
- Compatibility with the wider Fediverse.
- Compatibility with existing Mastodon clients.
- The ability to run on inexpensive hardware.

### What we want to avoid

- Mandatory cloud services.
- Unnecessary infrastructure dependencies.
- Vendor lock-in.
- Forced algorithmic timelines.
- Artificial restrictions on customization.
- Complexity for the sake of complexity.

## Architecture

GoToCapital is built around a lightweight Go server with support
for embedded and external databases.

| Component | Technology |
|-----------|------------|
| Backend | Go |
| Federation | ActivityPub |
| Client API | Mastodon-compatible REST API |
| Database | SQLite / PostgreSQL |
| Media storage | Local filesystem / S3-compatible storage |
| Deployment | Native binary / Docker |
| Integrated web client | Phanpy-based (planned) |
| AI integration | Provider-independent (planned) |

<!--body-1-end-->

<!--body-2-start-->

## Getting Started

> [!WARNING]
> Independent GoToCapital releases and installation instructions
> are still being prepared.
>
> Do not migrate a production GoToSocial instance without a verified
> backup and a documented migration path.

For now, the upstream documentation remains a useful reference
for the inherited functionality.

- [GoToSocial documentation](https://docs.gotosocial.org/)
- [API documentation](https://docs.gotosocial.org/en/latest/api/swagger/)
- [Development and build instructions](CONTRIBUTING.md)

### Clone the repository

```bash
git clone https://github.com/dmitriiweb/gotocapital.git
cd gotocapital
```

<!--body-2-end-->
