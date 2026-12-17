# bigbang demo: Online Boutique

**A knowledge base and an AI assistant that [bigbang](https://github.com/bigbang-kb/bigbang) generated from one public repository. The knowledge base pages are exactly as bigbang wrote them.**

The project is [Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo): a demo web shop built from 12 microservices in Go, C#, Node.js, Python and Java that talk over gRPC and run on Kubernetes. bigbang read it at commit [`d2e4dbd`](https://github.com/GoogleCloudPlatform/microservices-demo/tree/d2e4dbdd50def1eb3afd8a73e0900628fd95fa53) and wrote the knowledge base and the assistant from a 14-line `T0.yaml`. Two small things were changed by hand afterwards: the assistant's description was shortened, and the schema link in the T0 now points to GitHub.

> This repo is not affiliated with or endorsed by Google. See [Attribution](#attribution).

## Start here

| What | Where |
|---|---|
| **The input:** what bigbang was told | [`projects/online-boutique/T0.yaml`](projects/online-boutique/T0.yaml) |
| **The knowledge base:** start page and map | [`projects/online-boutique/knowledgebase/index.md`](projects/online-boutique/knowledgebase/index.md) |
| Plain-language overview, for anyone | [`overview.md`](projects/online-boutique/knowledgebase/overview.md) |
| Architecture, with diagrams | [`architecture.md`](projects/online-boutique/knowledgebase/architecture.md) |
| One component, e.g. the cart | [`components/cartservice.md`](projects/online-boutique/knowledgebase/components/cartservice.md) |
| Gaps and contradictions bigbang found | [`open-questions.md`](projects/online-boutique/knowledgebase/open-questions.md) |
| **The assistant:** the generated skill | [`.claude/skills/online-boutique/SKILL.md`](.claude/skills/online-boutique/SKILL.md) |

In numbers: 29 pages, about 620 citations, 78 of the repo's 364 files read, at `standard` depth.

## Every fact is cited

Each page opens in plain language and then goes into technical detail. Every fact ends with a citation to the file and lines it came from:

> Any non-empty cart costs **$8.99**, an empty one $0 [microservices-demo:src/shippingservice/quote.go#L34-L39].

`microservices-demo` is the source's name in the T0, then the file in that repo, then the lines. Anyone can open them at commit `d2e4dbd` and check.

## Try the assistant

The repo is laid out as a bigbang **hub**, so the assistant works as soon as you clone it. With [Claude Code](https://claude.com/claude-code):

```bash
git clone https://github.com/bigbang-kb/demo-online-boutique.git
cd demo-online-boutique
claude
```

Then ask, for example:

```text
/online-boutique What happens when a customer checks out, and what can make an order fail?
/online-boutique Which card types does the shop accept, and is any real money charged?
/online-boutique Where are shopping carts stored, and how do I switch cartservice to Spanner?
/online-boutique How does a pull request get its own preview environment?
```

The assistant answers from the knowledge base and cites the pages and source lines it used.

### Other AI tools

The assistant is a standard `SKILL.md` skill, and nothing in it is specific to one tool. `.claude/skills/` is where Claude Code and Cursor find it. For another tool, copy the folder into that tool's skills folder; the paths inside work unchanged:

| Tool | Command |
|---|---|
| GitHub Copilot | `mkdir -p .github/skills && cp -r .claude/skills/online-boutique .github/skills/` |
| OpenAI Codex | `mkdir -p .agents/skills && cp -r .claude/skills/online-boutique .agents/skills/` |
| Gemini CLI | `mkdir -p .gemini/skills && cp -r .claude/skills/online-boutique .gemini/skills/` |

So far it has only been tested in Claude Code. If you try it in another tool, please [tell us how it went](https://github.com/bigbang-kb/bigbang/discussions).

## What's in the repo

```text
.claude/skills/online-boutique/   the assistant, installed where Claude Code finds it
projects/online-boutique/
├── T0.yaml                       the input
├── knowledgebase/                the pages (markdown), manifest.json and an HTML version (html/)
├── skills/online-boutique/       the master copy of the assistant
└── .bigbang/                     bigbang's state: what was read, at which commit
```

The HTML version is optional output (`html: true` in the T0). To browse it, serve the folder over HTTP, e.g. `python -m http.server -d projects/online-boutique/knowledgebase/html`, then open http://localhost:8000.

## Make your own

Install bigbang into a folder of your own with `npx bigbang-kb`, write a `T0.yaml` for your project and run `/bigbang`. `/gravity` then keeps the knowledge base up to date as the code changes. See the [bigbang README](https://github.com/bigbang-kb/bigbang#quick-start).

## Attribution

The knowledge base describes [GoogleCloudPlatform/microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo), © Google LLC, licensed under the [Apache License 2.0](https://github.com/GoogleCloudPlatform/microservices-demo/blob/main/LICENSE). Its pages quote short excerpts of that project's code and docs, with citations. "Online Boutique" is that project's name. This repo is an independent demo of bigbang and is not affiliated with or endorsed by Google.

This repo is licensed under the [Apache License 2.0](LICENSE).
