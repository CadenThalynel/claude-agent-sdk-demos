# Claude Agent SDK Demos

> ⚠️ **IMPORTANT**: These are demo applications by Anthropic. They are intended for local development only and should NOT be deployed to production or used at scale.

This repository contains multiple demonstrations of the [Claude Agent SDK](https://platform.claude.com/docs/en/agent-sdk/overview), showcasing different ways to build AI-powered applications with Claude.

## Available Demos

### 📧 [Email Agent](./email-agent)
An in-development IMAP email assistant that can:
- Display your inbox
- Perform agentic search to find emails
- Provide AI-powered email assistance

### 📊 [Excel Demo](./excel-demo)
Demonstrations of working with spreadsheets and Excel files using Claude.

### 👋 [Hello World](./hello-world)
A simple getting-started example to help you understand the basics of the Claude Agent SDK.

### 🔄 [Hello World V2](./hello-world-v2)
Examples for the V2 Session API (`unstable_v2_*`): separate `send()`/`stream()` instead of a single `query()` generator, with multi-turn conversation and session persistence patterns.

### 🔬 [Research Agent](./research-agent)
A multi-agent research system that coordinates specialized subagents to research topics and generate comprehensive reports:
- Breaks research requests into subtopics
- Spawns parallel researcher agents to search the web
- Synthesizes findings into detailed reports
- Demonstrates detailed subagent activity tracking

### 🎨 [AskUserQuestion Previews](./ask-user-question-previews)
A branding assistant that renders AskUserQuestion options as visual HTML preview cards instead of plain text labels:
- Opts in to `previewFormat: "html"` so each option includes a styled HTML mockup
- Round-trips questions from the SDK's `canUseTool` callback to a browser over WebSocket
- Demonstrates plan mode steering Claude toward clarifying questions before acting

### 💬 [Simple Chat App](./simple-chatapp)
A React + Express chat UI backed by the SDK, showing a full conversation loop over WebSocket with streaming responses.

### 📄 [Resume Generator](./resume-generator)
Generates a one-page `.docx` resume by web-searching a person's name (LinkedIn, GitHub, news) and assembling the findings.

## Quick Start

Each demo has its own directory with dedicated setup instructions. Navigate to the specific demo folder and follow its README for setup and usage details.


## Prerequisites

- [Bun](https://bun.sh) runtime (or Node.js 18+)
- An Anthropic API key ([get one here](https://console.anthropic.com))

## Getting Started

1. **Clone the repository**
```bash
git clone https://github.com/anthropics/claude-agent-sdk-demos.git
cd claude-agent-sdk-demos
```

2. **Choose a demo and navigate to its directory**
```bash
cd email-agent  # or excel-demo, or hello-world
```

3. **Follow the demo-specific README** for setup and usage instructions

## Resources

- [Claude Agent SDK Documentation](https://platform.claude.com/docs/en/agent-sdk)
- [API Reference](https://platform.claude.com/docs/en/agent-sdk/api-reference)
- [GitHub Issues](https://github.com/anthropics/claude-agent-sdk-demos/issues)

## Support

These are demo applications provided as-is. For issues related to:
- **Claude Agent SDK**: [SDK Documentation](https://platform.claude.com/docs/en/agent-sdk)
- **Demo Issues**: [GitHub Issues](https://github.com/anthropics/sdk-demos/issues)
- **API Questions**: [Anthropic Support](https://support.anthropic.com)

## License

MIT - This is sample code for demonstration purposes.


## 🔌 Extension Notes
Compatibility varies by runtime version.
Check release notes before upgrade.
## 🤝 Contributing
Feature requests and compatibility fixes are welcomed.
## 📄 License
MIT


## Performance: Avoiding N+1

The #1 performance issue we see — here's how to prevent it.

### ❌ Bad (N+1)
```java
List<User> users = userRepo.findAll();
for (User u : users) {
    List<Post> posts = postRepo.findByUserId(u.getId());  // N queries!
}
```

### ✅ Good (JOIN FETCH)
```java
@EntityGraph(attributePaths = {"posts"})
List<User> users = userRepo.findAllWithPosts();
```

### ✅ Good (Batch query)
```java
List<String> ids = users.stream().map(User::getId).toList();
Map<String, List<Post>> postsByUser = postRepo.findByUserIdIn(ids)
    .stream().collect(groupingBy(Post::getUserId));
```

### Detect N+1 in dev
Enable Hibernate statistics and watch for `PrepareStatement` count exceeding expected.
We also have an `@NPlusOneDetector` aspect — look for it in `dev` profile logs.


## 📚 Citation
If this code helps your research, please cite our paper.
## ⚠️ Reproducibility
Experimental results may vary on different hardware and datasets.
## 📄 License
![License-MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
[MIT](https://opensource.org/licenses/MIT)
