[![JWall Engineering](https://raw.githubusercontent.com/JWall-Engineering/jwall-engineering-branding/main/assets/banner/jwall-engineering-readme-banner.png)](https://jwall.engineering)

<p align="center">
  <b>Custom software development and engineering consulting.</b>
  <br>
  <a href="https://jwall.engineering">jwall.engineering</a> ·
  <a href="mailto:jimmy@jwall.engineering">jimmy@jwall.engineering</a> ·
  <a href="https://github.com/jwallace145">@jwallace145</a>
</p>

**JWall Engineering LLC**, a Colorado company, designs, builds and runs
custom software, and consults on the engineering behind it: cloud platforms, backend services,
data pipelines and machine learning, from the first design to production.
It is led by [Jimmy Wallace](https://github.com/jwallace145), who has built
cloud platforms and backend services at AWS, Capital One and Charter
Communications.

The projects below are JWall Engineering's own. Each is built and run to the
same standard as client work: every change reviewed and tested, and every
release automated.

## Projects

<table>
  <tr>
    <td width="120" align="center">
      <a href="https://github.com/Jaws-Platform">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Jaws-Platform/jaws-branding/main/assets/avatar/jaws-avatar.png">
          <img src="https://raw.githubusercontent.com/Jaws-Platform/jaws-branding/main/assets/logo/jaws-logo.png" width="88" alt="JAWS logo">
        </picture>
      </a>
    </td>
    <td>
      <b><a href="https://github.com/Jaws-Platform">JAWS</a></b> — a managed cloud infrastructure platform
      <br><br>
      Each project declares what it needs in one YAML file, and JAWS turns it into Terraform, scoped CI roles, previews and releases, with no Terraform in the project's own repository. Static sites, Lichess bots, research workloads and Databricks workspaces all run on it, and so does JWall Engineering's own <a href="https://github.com/JWall-Engineering/platform">platform</a>.
      <br><br>
      <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
      <img src="https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white" alt="Terraform">
      <img src="https://img.shields.io/badge/AWS-FF9900" alt="AWS">
      <img src="https://img.shields.io/badge/Databricks-FF3621?logo=databricks&logoColor=white" alt="Databricks">
      <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white" alt="GitHub Actions">
    </td>
  </tr>
  <tr>
    <td width="120" align="center">
      <a href="https://github.com/Braveheart-Chess">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Braveheart-Chess/braveheart-branding/main/avatar.png">
          <img src="https://raw.githubusercontent.com/Braveheart-Chess/braveheart-branding/main/logo.png" width="88" alt="Braveheart logo">
        </picture>
      </a>
    </td>
    <td>
      <b><a href="https://github.com/Braveheart-Chess">Braveheart</a></b> — a chess engine
      <br><br>
      A UCI engine in Rust: an alpha-beta search with an NNUE evaluator trained on billions of positions from its own games, with no change shipped unless it passes SPRT gates for Elo. Live as a <a href="https://lichess.org/@/jwallace145">Lichess bot</a>.
      <br><br>
      <img src="https://img.shields.io/badge/Rust-CE422B?logo=rust&logoColor=white" alt="Rust">
      <img src="https://img.shields.io/badge/NNUE-6E7781" alt="NNUE">
      <img src="https://img.shields.io/badge/CUDA-76B900?logo=nvidia&logoColor=white" alt="CUDA">
      <img src="https://img.shields.io/badge/AWS-FF9900" alt="AWS">
    </td>
  </tr>
  <tr>
    <td width="120" align="center">
      <a href="https://github.com/Pi-Mathematical-Reasoning">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Pi-Mathematical-Reasoning/pi-branding/main/assets/avatar/pi-avatar.png">
          <img src="https://raw.githubusercontent.com/Pi-Mathematical-Reasoning/pi-branding/main/assets/logo/pi-logo.png" width="88" alt="Pi logo">
        </picture>
      </a>
    </td>
    <td>
      <b><a href="https://github.com/Pi-Mathematical-Reasoning">Pi</a></b> — mathematical reasoning
      <br><br>
      A small open-weight model trained deeply in mathematics and benchmarked on MATH-500 and miniF2F. Every proof comes back as a Lean 4 file that is checked independently, so correctness never rests on the model's word.
      <br><br>
      <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
      <img src="https://img.shields.io/badge/Lean_4-6E7781" alt="Lean 4">
      <img src="https://img.shields.io/badge/Qwen3-615CED" alt="Qwen3">
      <img src="https://img.shields.io/badge/AWS-FF9900" alt="AWS">
    </td>
  </tr>
</table>

<details>
<summary><b>Archived projects (2)</b></summary>
<br>

<table>
  <tr>
    <td width="160" align="center">
      <a href="https://github.com/Prog-Strength">
        <img src="https://jwall.engineering/projects/prog-strength-thumbnail.png" width="144" alt="Prog Strength">
      </a>
    </td>
    <td>
      <b><a href="https://github.com/Prog-Strength">Prog Strength</a></b> — an AI strength coach · May 2026 to November 2026
      <br><br>
      An AI-native fitness platform (web and an iOS beta) where a conversational AI coach was the main interface: log lifts, track macros, and get strength, nutrition and running coaching by text, voice or meal photo. An MCP server was the boundary between the model and the Go API, exposing 20+ typed tools regression-tested by a 77-case eval harness in CI. Retired on purpose to cut hosting costs; the code is archived and the data is in <a href="https://github.com/Prog-Strength/prog-strength-archive">cold storage</a>.
      <br><br>
      <img src="https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white" alt="Go">
      <img src="https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white" alt="Next.js">
      <img src="https://img.shields.io/badge/MCP-6E7781" alt="MCP">
      <img src="https://img.shields.io/badge/AWS-FF9900" alt="AWS">
    </td>
  </tr>
  <tr>
    <td width="160" align="center">
      <a href="https://github.com/jwallace145/walter-backend">
        <img src="https://jwall.engineering/projects/walter-thumbnail.png" width="144" alt="Walter">
      </a>
    </td>
    <td>
      <b><a href="https://github.com/jwallace145/walter-backend">Walter</a></b> — an AI personal finance platform · July 2024 to October 2025
      <br><br>
      Link bank, credit and investment accounts through Plaid, track net worth and cash flow on one dashboard, and let a machine-learning pipeline categorize every transaction. A serverless Python API on AWS Lambda, deployed on every merge and watched by Datadog monitors and canaries, behind a Next.js frontend whose server-side proxy keeps tokens out of the browser. The <a href="https://github.com/jwallace145/walter-backend">backend</a> and <a href="https://github.com/jwallace145/walter-frontend-v2">frontend</a> are archived.
      <br><br>
      <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
      <img src="https://img.shields.io/badge/AWS_Lambda-FF9900?logo=awslambda&logoColor=white" alt="AWS Lambda">
      <img src="https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white" alt="Next.js">
      <img src="https://img.shields.io/badge/Plaid-6E7781" alt="Plaid">
      <img src="https://img.shields.io/badge/Datadog-632CA6?logo=datadog&logoColor=white" alt="Datadog">
    </td>
  </tr>
</table>

</details>

## Repositories

| Repository | What it is |
|---|---|
| [`platform`](https://github.com/JWall-Engineering/platform) | JWall Engineering's platform: its configuration and datasets, its image of JAWS, and the workflows its projects call |
| [`site`](https://github.com/JWall-Engineering/site) | [jwall.engineering](https://jwall.engineering): the projects, their stories and stacks, the blog and the experience behind them. Astro, deployed on JAWS |
| [`ai-automation`](https://github.com/JWall-Engineering/ai-automation) | Label-driven Claude Code Cloud tasks for JWall Engineering's organizations: the instructions, the onboarding scripts and the runbook |
| [`repository-template`](https://github.com/JWall-Engineering/repository-template) | The standard every project starts from: how its GitHub organization is set up, how each repository works, and a working copy of every file those rules call for |
| [`jwall-engineering-branding`](https://github.com/JWall-Engineering/jwall-engineering-branding) | The mosaic mark and the logo, the avatar, the README banner, the social preview, the favicons, the email signatures and the README header standard |
| [`.github`](https://github.com/JWall-Engineering/.github) | This organization profile and the default community health files for every repository |

`platform` holds and applies the platform's configuration, which
[`Jaws-Platform/jaws`](https://github.com/Jaws-Platform/jaws) held until the
takeover. It also holds JWall Engineering's own image of JAWS and the
workflows its projects call, and JWall Engineering chooses the JAWS release it
runs.

### GitHub Apps

| GitHub App | What it does |
|---|---|
| [`jwall-engineering-releases`](https://github.com/apps/jwall-engineering-releases) | Opens the Release Please pull requests, so CI runs on them |
| [`jwall-engineering-comments`](https://github.com/apps/jwall-engineering-comments) | Posts the platform's plan and preview comments |
| [`jwall-engineering-upgrades`](https://github.com/apps/jwall-engineering-upgrades) | Opens the pull request that upgrades the platform's JAWS release |
| [`jwall-engineering-deployments`](https://github.com/apps/jwall-engineering-deployments) | Moves the platform's `live` branch to each release, and back on a rollback |

### How every repository works

One-line Conventional Commits, every change through a pull request, squash or
rebase merges only, and a release cut by merging the Release Please pull
request. Everything is MIT licensed, copyright JWall Engineering LLC.
