# Copilot Squad

![Ronnie Coleman Meme](./ronnie.jpg)

There are two sections to this. In the first section, I discuss what Squad is, why it might be useful to learn, and
share a few thoughts on agentic coding in general. If you just want to learn about Copilot Squad, feel free to
skip to that section.

## Squad and Agentic Coding

Coding is solved, apparently. If you're a software engineer and you've been using coding agents for a while,
you may be noticing you're working harder than ever despite the promise of coding agents.

The work has certainly changed. For most code changes, it's easier just to ask an agent to do it.
In fact, we worry we're going too slowly if we're writing code by hand now.

Coding used to be an enjoyable thing. You would spend a lot of time making code clean. You wanted it to be good
for future you to work with. You wanted others to think your code was good too. You spent much more time reading code than writing it.

[Amdahl's law](https://en.wikipedia.org/wiki/Amdahl%27s_law) says "the overall performance improvement gained by optimizing a single part of a system is limited by the fraction of time that the improved part is actually used."

So if we're only generating code with AI, we're not getting that much out of it, really. If you don't care about quality, it can feel
like you've achieved massive productivity levels, but as soon as you need to actually care about what's produced, you hit problems.

Agents don't care. They don't learn. They don't need code to look nice for future them.
Agents don't get that horrible fear when they realise they just caused a massive incident or feel the weird shame of a postmortem.

If you're working an actual job, you can't really just vibe code and YOLO all your work. At least, not for long.
Blaming the AI for bad work is a quick way to lose everyone's respect and trust.

The challenge, then, is figuring out how to use the skills you have, improve, and still leverage this agent stuff. It's annoying, but
probably worth trying.

The latest buzzword is harness: the idea of building something to both empower and constrain agents.

So now we're not writing code so much. Reviewing all the code is pretty tough too.

## Squad Tutorial

I use Squad at work, not really on personal projects. We use Copilot at work, and Squad fits nicely with it. However, I don't want to make others on the team learn or
adopt it yet. This section describes how I am using Squad and will hopefully have some useful lessons.

Squad [already has good docs](https://bradygaster.github.io/squad/docs/get-started/five-minute-start/), and I don't intend to repeat much of that here.

You do need [Squad](https://github.com/bradygaster/squad) and [Copilot CLI](https://github.com/features/copilot/cli) installed to follow along.

Rather than adding Squad to an existing repository, I suggest creating our own workspace to try it out first, like this example:

```bash
mkdir my-workspace && cd my-workspace
git init
squad init
```

This will create the Squad configuration in your workspace directory.

You can launch Copilot with your Squad like so:

```bash
copilot --agent squad --yolo
```

When Copilot is running, you can add projects to the session with `/add-dir ../path/to/project`. Now the Squad can work on that project, or multiple projects at once, and there's no need to add Squad configuration to any of those projects.

There are tradeoffs. Keeping Squad configurations in the code repo is convenient and gives you a history. If you usually work on one repo and the rest of your team wants to use Squad, it may make more sense just to set it up in that repo, but that kind of setup working at large companies seems rare in my experience.

OK, so now you have your Squad. What can you do? How is it different from launching Copilot without a Squad?

You have a set of named agents in your Squad. When you type into the chat, you're generally talking to an orchestrator agent. It will try to direct work for you.
The nice thing about this pattern is that you can have multiple things running at once, and you don't have to do much to manage that. The orchestrator looks after a lot of
the annoying bits of working with a multi-agent setup.

It might help to just go through an example. Let's say we have a project that interacts with OpenAI's API. We decide to go with a FastAPI backend because we
want to use some Python libraries (just making reasons up here), and then we have a React UI because that's what everyone is doing.

You can set up a basic React UI like this:

```
❯ npx create-react-router@latest
Need to install the following packages:
create-react-router@7.14.2
         create-react-router v7.14.2
   dir   Where should we create your new project?
         ./my-react-ui

```

You can set up a basic FastAPI app like this:

```
❯ mkdir my-fastapi-app
❯ cd my-fastapi-app
❯ uv init
Initialized project `my-fastapi-app`
❯ uv add fastapi

```

You now have a basic setup, but of course feel free to use any existing set of projects. I am just using these examples to illustrate. And yes, I know I could just get an agent to do all this for me, and I will think you're exceedingly smart for pointing that out to me.

If you only work on one repo, you could set Squad up in that. If you work in a monorepo, even better. Most likely though, you just want to try Squad out for a bit. I suggest creating a Squad repo to begin with.

```
mkdir my-squad-workspace
cd my-squad-workspace

git init # Optional, but no harm putting version control in here
```

The next steps make sure you have Squad installed and set up the workspace:

```
npm install --save-dev @bradygaster/squad-cli:latest
npx squad init
```

You should see something like this:

```
❯ npx squad init

Let's build your team.

✓ .squad/casting/policy.json
✓ .squad/casting/registry.json
✓ .squad/casting/history.json
✓ .squad/config.json
✓ .squad/agents/scribe/charter.md
✓ .squad/agents/scribe/history.md
✓ .squad/agents/ralph/charter.md
✓ .squad/agents/ralph/history.md
✓ .squad/identity/now.md
✓ .squad/identity/wisdom.md
✓ .squad/ceremonies.md
✓ .squad/decisions.md
✓ .squad/team.md
✓ .squad/routing.md
✓ .copilot/skills
✓ .gitattributes
✓ .gitignore
✓ .github/agents/squad.agent.md
✓ .squad/templates
✓ .github/workflows/squad-heartbeat.yml
✓ .github/workflows/squad-issue-assign.yml
✓ .github/workflows/squad-triage.yml
✓ .github/workflows/sync-squad-labels.yml
✓ .copilot/mcp-config.json
✓ .gitignore
✓ .squad/.first-run

◆ SQUAD

  📁  Team workspace
  📋  Skills & ceremonies
  🔧  Workflows & CI
  🧠  Identity & wisdom
  🤖  Copilot agent prompt

Your team is ready. Run squad to start.

❯ ls -al
drwxr-xr-x@   - ruairi  4 May 21:02  .copilot
drwxr-xr-x@   - ruairi  4 May 21:02  .git
drwxr-xr-x@   - ruairi  4 May 21:02  .github
drwxr-xr-x@   - ruairi  4 May 21:02  .squad
.rw-r--r--@ 191 ruairi  4 May 21:02 󰊢 .gitattributes
.rw-r--r--@ 226 ruairi  4 May 21:02 󰊢 .gitignore

```

At this point, you have a raw Squad without any idea what it's supposed to be working on.

Squad is currently a Copilot tool, so you run it with Copilot or run it directly. Here, we will run it with Copilot:

```
 copilot --agent squad --yolo
```

When Copilot starts up, you can add directories to the session. You can also add a workspace configuration so you don't have to run this each time, but we'll do it step by step here first.

In the Copilot interface, type:

```
/add-dir /path/to/your/ui/project
/add-dir /path/to/your/fastapi/project
```

To automate this in the Squad workspace:

```
touch .copilot/config.json

```

In that file, add:

```json
{
  "version": 1,
  "hooks": {
    "sessionStart": [
      { "type": "command", "bash": "/add-dir /path/to/ui/project" },
      { "type": "command", "bash": "/add-dir /path/to/fastapi/project" }
    ]
  }
}

```

You'll see something like this:

```
● Selected custom agent: Squad

● Added directory to allowed list: /Users/ruairi/dev/my-react-ui

● Added directory to allowed list: /Users/ruairi/dev/my-fastapi-app

● Environment loaded: 5 skills, 3 MCP servers, 1 plugin, 2 agents

● GitHub MCP Server: Connected

● Allowed directories for file access:

  1. /Users/ruairi/dev/my-squad-workspace
  2. /Users/ruairi/dev/my-react-ui
  3. /Users/ruairi/dev/my-fastapi-app
```

Technically, you don't really need to do this since you're running in YOLO mode. I just find it useful to prime the agent with this.
I find I don't need to remind the agent which directory we're supposed to be looking at.

### Build your team

You can go in and modify your Squad configurations by hand, but your Squad agent knows how to do that too.

For example, type this into the prompt:

```
❯ Can you look at the projects in this workspace, the UI and FastAPI backend, and hire a team to work on these? We need a UI dev, a UI tester who can
  use Playwright, a backend Python FastAPI expert, and a lead generalist.
```

When you type in the chat, you're sort of talking to your "team lead" or, at least, the agent that is supposed to get other agents to do things and to help you modify the Squad configurations.

The agent will propose a team to you and ask for approval to hire them.

You can also ask for specific models for each agent.

### GitHub issues

During the creation process, Squad will ask if there's a GitHub issue backlog to use. You should definitely use this. It's really handy to store this stuff in GitHub. You can get the agents to write all their analysis and planning and keep building on that. You can use one project as your backlog base or spread things out across multiple projects. The assumption here is that if you're using Squad, you're also using GitHub. These issues are for use by Squad agents more so than other people.

### Ralph

Notice there's an agent called Ralph. This is a type of [Ralph Loop](https://ghuntley.com/loop/), which is basically a way to replace the annoying approval-and-prompt cycle we get into working with coding agents.

If you, like me, get frustrated with having to check in on agents all the time, this is a really nice feature once you get the hang of automating the checks around it.

In the Copilot chat with the Squad agent active, you can use Ralph to force extended interaction. We'll come back to that.

#### Hire a domain expert

It's useful to prime an agent with context about a domain. Once you get beyond the initial pleasantries with coding agents, you quickly get annoyed with how often you have to repeat yourself. A nice feature of Squad, which you could obviously solve in many ways, is the idea of creating a specialist in a particular domain.

I will often "hire" a team member that has a specific set of skills. I'll tell it to be aware of certain code repositories and documentation. Then if any other agent or I have a question about that domain, we can ask that agent and get a concise response without blowing up our context windows.

We mentioned earlier that we'd integrate with the OpenAI API. We can ask Squad to hire a team member for that.

```
 While we work on these projects, we will integrate with the OpenAI API. I need you to hire an OpenAI integration expert. They should be fully aware
  of the OpenAI API https://developers.openai.com/api/docs and the cookbook https://github.com/openai/openai-cookbook. We will be using the Python
  SDK https://github.com/openai/openai-python so they should be experts in that.
```

You will see some output and Squad giving the new team member a name.

```
● ✅ Verbal joined the team as OpenAI Integration Expert.

  They’re now wired into the roster, routing, squad:verbal issue label, casting registry, and decisions. Their charter explicitly points them at the
  OpenAI API docs, OpenAI Cookbook, and official openai-python SDK as required sources.

```

You can ask about your Squad:

```
❯ Can you tell me about the squad?

● Your Squad is set up for a UI + Playwright + FastAPI + OpenAI workspace.

  ┌──────────────┬───────────────────────────┬─────────────────────────────────────────────────────────────────────────────┐
  │ Member       │ Role                      │ What they handle                                                            │
  ├──────────────┼───────────────────────────┼─────────────────────────────────────────────────────────────────────────────┤
  │ Keaton       │ Lead Generalist           │ Scope, architecture, cross-stack tradeoffs, reviews                         │
  ├──────────────┼───────────────────────────┼─────────────────────────────────────────────────────────────────────────────┤
  │ Fenster      │ UI Dev                    │ Frontend structure, components, styling, browser behavior                   │
  ├──────────────┼───────────────────────────┼─────────────────────────────────────────────────────────────────────────────┤
  │ Hockney      │ UI Tester                 │ Playwright E2E tests, browser workflows, UI regression coverage             │
  ├──────────────┼───────────────────────────┼─────────────────────────────────────────────────────────────────────────────┤
  │ McManus      │ FastAPI Backend Expert    │ Python FastAPI routes, schemas, validation, backend services                │
  ├──────────────┼───────────────────────────┼─────────────────────────────────────────────────────────────────────────────┤
  │ Verbal       │ OpenAI Integration Expert │ OpenAI API, Cookbook-informed patterns, official Python SDK integration     │
  ├──────────────┼───────────────────────────┼─────────────────────────────────────────────────────────────────────────────┤
  │ Scribe       │ Session Logger            │ Decisions, orchestration logs, team memory                                  │
  ├──────────────┼───────────────────────────┼─────────────────────────────────────────────────────────────────────────────┤
  │ Ralph        │ Work Monitor              │ Backlog/issues/PR monitoring and keep-alive work queue                      │
  ├──────────────┼───────────────────────────┼─────────────────────────────────────────────────────────────────────────────┤
  │ @copilot     │ Coding Agent              │ Autonomous issue work for clear, isolated tasks; auto-assignment is enabled │
  └──────────────┴───────────────────────────┴─────────────────────────────────────────────────────────────────────────────┘

  Routing is also wired: OpenAI work goes to squad:verbal, backend to McManus, UI to Fenster, Playwright to Hockney, architecture/review to Keaton, and
  suitable autonomous GitHub issues to squad:copilot.
```

### Working with your Squad

#### Building features

I'm not going to go into a huge amount of detail here or show detailed examples because I don't think there's much value in it. You really just have to see it for yourself.

There's no harm in starting out like you would with a standard coding agent. Ask for small changes here and there. Get a feel for it.

Where things get interesting, I think, is when you try to plan out features or debug issues.

You can give a high-level overview of a feature you want and ask Squad to build a proposal in a GitHub issue. You can review the issue, tweak it, and once you're happy, tell Squad to break it down into tasks. Once that's ready, you can ask Ralph to iterate on the feature until it's done.

This is still just LLMs and prone to making a complete mess of things, but this iteration is surprisingly powerful.

#### Debugging issues

When prompting Squad, if you use the word "team", you're indicating that you want multiple agents to work on something rather than calling out a specific agent.

I find it really useful, if I'm stuck on some issue, to get the Squad to look into it with me. I'll ask it to create a GitHub issue, or I'll tell it to work on one I created and track all the investigation in there.

The top-level coordinator will assign other agents to go investigate specific parts of the problem and come back with their findings. This can speed things up a bit and keep the chat context more focused.

I'll write a prompt like:

```
Team. Our API integrates with this API <GitHub link to API code or API docs>. We're seeing this production issue: <error logs and whatever context makes sense>. Use this GitHub issue <link to issue>. Analyze the error, report your findings, and propose a fix based on what you know of our code and the code we're integrating with.
```

It doesn't always work, but it can generally very quickly gather a decent amount of relevant information together to help solve things. Often it just solves the issue.

## Conclusion

There are so many coding agent tools out there. You likely end up building your own too. It's never been easier to do that.
I've found Squad to be a nice example of interesting and useful patterns, particularly using Copilot at work. It's easy to use, relatively efficient, and I've found it saves me a bit of time. It's a good addition to the toolset if you don't already have something better.
