<img src="./assets/hero.svg" width="100%" alt="Yusuf Kundawala, Senior Full Stack Developer at Thrivos. I build it, ship it and run it. Animated stack: a request travels from the screen through the API, database and cloud, and the answer comes back." />

I'm a senior full stack developer at **Thrivos**, working on **fintech** products with **Next.js, NestJS and .NET**, and on the AWS setup my services need. I'm also Technical Director at **Space Age Digital**, where I designed, built and host the company's business portal.

## From ticket to production

<img src="./assets/flow.svg" width="100%" alt="Animated steps: design, build, review, provision, deploy and monitor, each doing its job in turn. What production teaches goes into the next ticket." />

## What I work on

| Area | In practice |
| :-- | :-- |
| **Web&nbsp;apps** | Customer application journeys and internal tools in Next.js, React and Angular |
| **Backend&nbsp;services** | NestJS and .NET services, with shared libraries that keep them consistent |
| **Money&nbsp;movement** | Settlements, refunds and card to bank transfers, including payments that arrive at the same moment |
| **Data** | Database design, migrations and scheduled reconciliation jobs |
| **Cloud&nbsp;setup** | Service settings, secrets and scheduled jobs on AWS, written in Terraform |
| **Self&nbsp;hosting** | Linux, Docker and Caddy, with a backup taken before every deploy |

## Products I've built from scratch

Two business management platforms that I designed, developed and host end to end. Both run on **one shared codebase**, and each company has its own isolated app, database and file storage.

| Platform | What it covers |
| :-- | :-- |
| **Space&nbsp;Age&nbsp;Digital** | Operations platform for a software company: tasks, meetings, leads, billing, support and product tracking |
| **Space&nbsp;Nest&nbsp;Interiors** | Project platform for an interior design firm: projects, drawings, quotations, site photos and client approvals |

<img src="./assets/portal.svg" width="100%" alt="A browser or phone reaches Caddy over HTTPS, which routes to two separate stacks, Space Age Digital and Space Nest Interiors. Each has its own app container, Postgres database and files. Every deploy backs up, pulls, rebuilds and checks." />

**Built with** Next.js, React, TypeScript, Tailwind CSS, Drizzle ORM, Postgres and Docker.

**Read more:** the [case study](https://github.com/YusufKundawala2304/business-platform-case-study) with screenshots and decisions, and the [deploy kit](https://github.com/YusufKundawala2304/compose-deploy-kit) I made from its deployment scripts.

## The compose file

```yaml
name: yusuf-kundawala

x-engineer:
  role: Senior Full Stack Developer
  company: Thrivos
  also: Technical Director, Space Age Digital
  domain: fintech
  location: India

services:
  web:
    image: nextjs-react-angular
    depends_on: [api]
  api:
    image: nestjs-dotnet
    depends_on: [db]
    environment:
      MONEY: "decimal, never float"
      RETRIES: "safe to repeat"
  db:
    image: postgres-sqlserver
    volumes: [lessons-learned:/var/lib/experience]
  cloud:
    image: aws-terraform-docker
    restart: unless-stopped

volumes:
  lessons-learned:
```

## Toolbox

| Layer | Tools |
| :-- | :-- |
| **Frontend** | <img src="https://skillicons.dev/icons?i=ts,react,nextjs,angular,tailwind" height="44" alt="TypeScript, React, Next.js, Angular, Tailwind CSS" /> |
| **Backend** | <img src="https://skillicons.dev/icons?i=nodejs,nestjs,dotnet,cs" height="44" alt="Node.js, NestJS, .NET, C#" /> |
| **Data** | <img src="https://skillicons.dev/icons?i=postgres" height="44" alt="PostgreSQL" /> <img src="./assets/icons-data.svg" height="44" alt="SQL Server, TypeORM, EF Core, Drizzle" /> |
| **Cloud** | <img src="https://skillicons.dev/icons?i=aws,terraform,kubernetes,docker,linux" height="44" alt="AWS, Terraform, Kubernetes, Docker, Linux" /> |
| **Delivery** | <img src="https://skillicons.dev/icons?i=git,github,bash" height="44" alt="Git, GitHub, Bash" /> |

## Get in touch

Always happy to talk about full stack work, payments, or running your own software on your own server.

<a href="https://www.linkedin.com/in/yusufkundawala/"><img src="./assets/button-linkedin.svg" height="44" alt="Connect on LinkedIn" /></a>
&nbsp;
<a href="mailto:yusufkundawala@hotmail.com"><img src="./assets/button-email.svg" height="44" alt="Email me" /></a>
