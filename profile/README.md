[![JWall Engineering](https://raw.githubusercontent.com/JWall-Engineering/jwall-engineering-branding/main/assets/banner/jwall-engineering-readme-banner.png)](https://github.com/JWall-Engineering)

**JWall Engineering LLC, a Colorado company, is the parent organization for
its projects.** Each
project lives in its own GitHub organization, and all of them run on AWS on
[Jaws](https://github.com/Jaws-Platform): static sites, Lichess bots,
research workloads and Databricks workspaces, each with the same governance,
tagging, cost allocation and least-privilege CI roles. The monitoring and
cost reporting at [grafana.jwall.engineering](https://grafana.jwall.engineering)
watch all of them. JWall Engineering is Jaws's first customer, and
[`platform`](https://github.com/JWall-Engineering/platform) is its hub.

**Start at [jwall.engineering](https://jwall.engineering)**: every project
with its story and its stack, the blog, and the experience of the engineer
who builds them.

### Projects

| Project | What it is |
|---|---|
| [**Jaws**](https://github.com/Jaws-Platform) | One platform for every project on AWS: a CLI, reusable workflows and Terraform modules. Everything below runs on it |
| [**Braveheart**](https://github.com/Braveheart-Chess) | A UCI chess engine in Rust, with an NNUE trained on its own self-play and a Lichess bot |
| [**Pi**](https://github.com/Pi-Mathematical-Reasoning) | Mathematical reasoning: a small open-weight model trained deeply in mathematics, with every proof checked by Lean 4 |
| [**CS Survival Guide**](https://survival-guide.jwall.engineering/) | A field guide to computer science fundamentals, and the [CS Survival Kit](https://github.com/jwallace145/cs-survival-kit), its hand-written data structures and algorithms in Python |

<details>
<summary><b>Archived projects (1)</b></summary>
<br>

| Project | What it was |
|---|---|
| [**Prog Strength**](https://github.com/Prog-Strength) | An AI strength coach that knew your training history. Retired in November 2026; the code is archived and the data is in [cold storage](https://github.com/Prog-Strength/prog-strength-archive) |

</details>

### Repositories

| Repository | What it is |
|---|---|
| [`platform`](https://github.com/JWall-Engineering/platform) | JWall Engineering's platform: its configuration and datasets, its image of Jaws, the workflows its projects call, and the owner's folders |
| [`jwall-engineering-branding`](https://github.com/JWall-Engineering/jwall-engineering-branding) | The mosaic mark and the logo, the avatar, the README banner, the social preview, the favicons, the email signatures and the README header standard |

`platform` holds and applies the platform's configuration, which
[`Jaws-Platform/jaws`](https://github.com/Jaws-Platform/jaws) held until the
takeover. It also holds JWall Engineering's own image of Jaws and the
workflows its projects call, and JWall Engineering chooses the Jaws release it
runs.

### GitHub Apps

| GitHub App | What it does |
|---|---|
| [`jwall-engineering-releases`](https://github.com/apps/jwall-engineering-releases) | Opens the Release Please pull requests, so CI runs on them |
| [`jwall-engineering-comments`](https://github.com/apps/jwall-engineering-comments) | Posts the platform's plan and preview comments |
| [`jwall-engineering-upgrades`](https://github.com/apps/jwall-engineering-upgrades) | Opens the pull request that upgrades the platform's Jaws release |
| [`jwall-engineering-deployments`](https://github.com/apps/jwall-engineering-deployments) | Moves the platform's `live` branch to each release, and back on a rollback |

### How every repository works

One-line Conventional Commits, every change through a pull request, squash or
rebase merges only, and a release cut by merging the Release Please pull
request. Everything is MIT licensed, copyright JWall Engineering LLC.
