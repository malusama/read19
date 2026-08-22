# Read19

**A calmer way to review Go with KataGo.**

[Open Read19](https://read19.com/en) · [Download Read19 CLI](https://read19.com/en/cli) · [Try an analyzed game](https://read19.com/en/review/sample) · [Service status](https://read19.com/en/status)

Read19 is a cross-platform Go review product built around focused questions: where did the game turn, what problem did a candidate move solve, and what can you remember next game? Import an SGF to inspect win rate, score lead, candidate moves, and playable KataGo variations without setting up a local engine.

## What you can do

- Review SGF game records in the browser, with desktop and mobile apps also available.
- Explore KataGo candidate moves and variations directly on the board.
- Compare win-rate and score-lead trends instead of relying on one number.
- Connect KaTrain directly, or bridge Sabaki, q5Go, and Lizzie to cloud KataGo with Read19 CLI.
- Open a public analysis sample before creating an account.

## Use your own Go GUI

[Read19 CLI](https://read19.com/en/cli) is a small native bridge for macOS, Linux, and Windows. Your GUI launches it as a local stdin/stdout engine; the CLI connects to Read19 over WSS and streams KataGo results back without installing an engine, model, CUDA, or Python locally.

```console
read19 login
read19 engine setup --name "My Go GUI"
```

Then set the GUI engine executable to the absolute path of `read19` (`read19.exe` on Windows) and the arguments to `engine gtp`.

| CLI mode | Local protocol | Intended clients |
| --- | --- | --- |
| `read19 engine gtp` | GTP v2 over stdin/stdout | Sabaki, q5Go, Lizzie / LizzieYzy |
| `read19 engine analysis` | KataGo Analysis JSONL over stdin/stdout | Analysis Engine clients and scripts |

Download the current build and verify its SHA-256 from the [release manifest](https://read19.com/downloads/Read19-CLI-latest.json).

## Start with one task

| Task | English | 中文 | 日本語 | 한국어 |
| --- | --- | --- | --- | --- |
| Build a useful review routine | [Guide](https://read19.com/en/guides/review-go-games) | [教程](https://read19.com/zh/guides/review-go-games) | [ガイド](https://read19.com/ja/guides/review-go-games) | [가이드](https://read19.com/ko/guides/review-go-games) |
| Analyze an SGF online | [Guide](https://read19.com/en/guides/online-sgf-katago) | [教程](https://read19.com/zh/guides/online-sgf-katago) | [ガイド](https://read19.com/ja/guides/online-sgf-katago) | [가이드](https://read19.com/ko/guides/online-sgf-katago) |
| Connect KaTrain to cloud KataGo | [Guide](https://read19.com/en/guides/katrain-cloud-engine) | [教程](https://read19.com/zh/guides/katrain-cloud-engine) | [ガイド](https://read19.com/ja/guides/katrain-cloud-engine) | [가이드](https://read19.com/ko/guides/katrain-cloud-engine) |
| Connect a desktop Go GUI with Read19 CLI | [Setup](https://read19.com/en/cli) | [配置](https://read19.com/zh/cli) | [設定](https://read19.com/ja/cli) | [설정](https://read19.com/ko/cli) |

## Feedback and support

- Found a reproducible product bug? [Open a bug report](https://github.com/malusama/read19/issues/new?template=bug_report.yml).
- Have an idea for the review workflow? [Request a feature](https://github.com/malusama/read19/issues/new?template=feature_request.yml).
- Need help with an account, payment, or private game record? Use [Read19 Support](https://read19.com/en/support) rather than a public issue.
- Found a security issue? Follow [SECURITY.md](SECURITY.md) and do not disclose it publicly.

## About this repository

This is the public home for Read19 documentation, release-facing links, and product feedback. The production service and application source code are maintained separately and are not published in this repository.

Read19 is an independent product that uses [KataGo](https://github.com/lightvector/KataGo). It is not affiliated with or endorsed by the KataGo project.

中文介绍见 [README.zh-CN.md](README.zh-CN.md)。
