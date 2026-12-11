---
date: 2026-11-25
slug: i-know-nothing-about-m365-cli
---

# How Can I Vibe Code When I Know Nothing About M365 CLI

Sometimes I "vibe code" things, and it's difficult to look back at my knowledge and understand what was actually needed in order to...

<!-- more -->

build the solution I generated.  Youtube influencers... and the term really... gave "vibe coding" a bad name. Also it's often used as a pejorative.  I do this frequently, anytime someone mentions something not working right, I'll usually remark "vibe coded X" where X can be anything: bicycles, drive through microphones, airplanes (when they're shaky).  In this post I'm using the term mostly to describe building software without taking a moment to wrap your head around it.  As a "end" it's nothing to be proud of... but as a "means" used to produce something impressive with many moving parts, well, it's honestly a powerful tool.  

So anyway, the failed sales pitch of "vibe coding" with alleged Anthropic origins (citation needed) eventually devolved into the ubiquitous Youtube personality's portrayal of 

> HEY EVERYONE, 
> I BUILT THIS, 
> LOOK AT THIS THING I BUILT EVEN THOUGH I CLEARLY DON'T HAVE ANY BACKGROUND IN WHATEVER THIS IS
> CLICK LIKE AND SUBSCRIBE

It's hard for me to speak to most of the solutions I build these days because I'm almost embarrassed that I'm not applying myself and resemble the cliche influencer churning out their week's worth of content.

I was stopped by a client recently who asked, "Why are you embarrassed? Everything is vibe coded these days." and I guess I didn't fully realize that most of the Enterprise world has moved past human written code for most of their software.

GTA 6 released recently, and people are saying this might be the last AAA title to be hand-crafted.  Apparently they had built out such a perfect, hand-crafted code-base that they couldn't introduce AI coding without basically ruining the human-maintainable quality of the code.  

## My Actual Problem

Anyway... I have a problem.  I need to automate a deployment of a chat app to various chat clients, one being Teams.  I already vibe-coded the entire solution, but one part was crap.  

## Agentic Development Technique

###### Stack

```yaml
LLM:     Claude Opus 5.5
Harness: GHCP Extension for VS Code, Local Harness, "Plan" mode
MCP:     Microsoft Learn MCP
Base Template: https://github.com/TheNotary/templates-builtin/tree/main/azd
```

Claude Opus 5.5 is the best planning LLM I currently have access to.  Astra supposedly works too, but it's outputs are so indecipherable that I never consider that model for serious work.  

I'm currently between harnesses, I have a custom harness that's easy to re-implement things in when I see something that's not implemented well, but it's custom tailored to GPT models now, so I'll need to make some changes in order to even test with my got-to planning model.  

VS Code's local harness is deprecated, but it seems to still work.. kind of... anyway, it's just what I wound up being comfortable with.  My routing is to write a requirements heavy plan that doesn't include implementation guidance unless I'm very sure of what I'm asking for (e.g. use azd, use bicep, use js, use Ruby, make it do x, y, z).

When it comes to coding agents, I usually view MCP as an anti-pattern --the agents should be granted terminal access, and then they can interface with anything you could.  RAG connections such as "web search" or special knowledge sources are the one big exception.  I lean on these instead of "skills" because skills fall out of date, whereas an agent with an up-to-date knowledge source can generate a "skill" on-the-fly that's as current as the knowledge source.

My approach to agentic development often revolves around starting from carefully groomed base-templates.  I've been maintaining a template generator before the agentic era.  It's served me before, and ironically serves me more even now. Formerly a humble PR submitted to Bundler, then renamed as a stand-alone gem `bundlegem`, it's now named [foobar-templates](https://github.com/TheNotary/foobar-templates).  You might wonder, "If AI is primarily impressive in it's ability to generate code *from scratch* then what's the point of templates?"  The answer is that templates are a way of providing context to the agent as to how you want the solution to be structured.  The English language is good, but for describing certain algorithms, it's just too ambiguous and verbose to do the same job that a starting template can do.  Also it's an excuse to do conventional software engineering if you're into that kind of thing :)

## One-shot Outcome

So following my one-shot prompt, I have the source for...

- The cloud resources
- The backend APIs and their integrations into said resources
- The source for the chat client apps

But the vibe code failed: the deployment involves a manual process for installing the chat client into Teams. It is an unconscionable anti-pattern to use AI to build a system whose SDLC mandates a reverse centaur to be *in-the-loop*.

So my choices for saving the failed vibe-build are
1. Just prompt "automate the chat app deployment"
2. Collect context on ways to automate the chat app deployment, and then prompt "automate the chat app deployment by <insert context>"

#### Option One
Option one sounds appealing, and hey, maybe it would work, but it was technically already attempted in my original one-shot, so it isn't unreasonable to assume that option one is as likely to fail as the original prompt.

#### Option Two
Option two sounds more promising.  In fact, it should have already been specified in my initial prompt, but due to the fact that I'm vibe coding with out a background in a core detail of the system, I wasn't able to articulate the specification in my initial prompt.  Option two also sounds like the kind of thing that should have been built into my harness' system prompt.  Maybe we'll touch on that later.

Most of my vibe-coding involves me having a deep technical background, so I wanted to blog my process around what it feels like to know absolutely nothing about M365 CLI, but still needing a solution.  

I didn't even know M365 CLI existed going in, I was lucky with an exploratory prompt.

> ...
>
> The management APIs are not clear at this time to the development team, so gathering that up-to-date information is a required first step.  We need to have citations around the following questions:
> 
> - Is there any Bicep / azd support for installing Teams apps
> - Is there any az support for installing Teams apps
> - Is there any REST / graph support for installing Teams apps?
> - Is there any kind of miscellaneous SDK for managing Teams apps?

I'll put my knowledge into the form of an incomplete prompt:

> Use M365 CLI to automate the deployment of the Teams app.  We need a script for handling managing the following lifecycle events of the App:
> - ???
> - ???
>  
> The user we'll be installing as shall be ???, who will have the permissions:
> - ???
> - ???
> - ???

Ok, we're putting the puzzle together.  The agent at the point of the exploratory prompt has the context needed around the subject to fill in those question marks, so let's have it do that.  We do that in case my surrounding knowledge is incorrect and needs refinement.   

#### Follow-up Clarifications

So it's a little wasteful, but I'm still using my annoyingly expensive plan model to answer follow-up questions that weren't emitted in the original response (or that I didn't trust because I work with GPTs too much, lol).

> If we use an App Registration for authenticating, do we need to grant Teams admin to a user or can it be entirely handled through the App Registration?

TL;DR, nope, requires logged in user.  

> You said:
> 
> > when the app is installed, the bot registers the team's **General** channel as the desk.
> 
> Where would this automated desk registration be implemented?

TL;DR, it's already implemented as a callback in src/chat-api/.


#### Validate My New Plan

Now I've got an understanding of how I want it to break down the implementation into various procedures.  And I think I know enough about how this works to articulate my plan.  But I need to confirm before issuing the plan.  Don't read it too closely, its just a proposal to see if various operations can be performed, and in the way that I'm thinking.

> Does this look feasible?  I want to make sure I'm understanding the technical details:
> 
> Our implementation should land in these representations:
> 
> - infra/
>   - App Registration with AppCatalog.ReadWrite.All, TeamsAppInstallation.ReadWriteForTeam, etc.  
> - `scripts/exe/manage_teams_app`
>   - Use the App Registration to authenticate wit Graph over HTTP
>   - Prompt the user for device-code authentication (they will choose an admin)
> - `scripts/exe/manage_teams_app register`
>   - Verify the selected user has the required permissions to add the app to the app catalog
>   - Install the app into the org's app catalog
> - `scripts/exe/manage_teams_app list-apps`
>   - List custom apps (apps like this one) in the organization's app catalog
> - `scripts/exe/manage_teams_app list-teams`
>   - List the teams that the user has permissions to install an app into
> - `scripts/exe/manage_teams_app install 'Team Name'`
>   - Verify the selected user has the required permissions to install the app to the specified team
>   - Install the app into the specified demo team
>   - Register the team's "General" channel as the desk for the app
> - `scripts/exe/manage_teams_app uninstall 'Team Name'`
>   - Removes the app from the Teams channel
> - `scripts/exe/manage_teams_app unregister`
>   - Removes the app from the Organization's App catalog
> - `scripts/spec/integration/teams_bot_spec.rb`
>   - Add a test to validate that the bot is correctly
>     - Registered in the app catalog
>     - Added to the "Demo Team" team
>     - Is able to announce when visitors are being handed off to an operator in Teams
>     - Users are able to accept the handoff and transmit messages to the visitor

TL;DR it said "woah, woah" and waved it's arms, but basically said yes with the following notes:

- requires Global Administrator PIM
- requires rework regarding the bot behavior so that it can be tested

The conclusion is that PIM is a required manual step for initiating the automation (e.g. `azd up`).  This manual step must be taken once every 4 hours.  From an agentic perspective, this isn't a hard-blocker, but it is definitely annoying --the platform I'm using should do more to be agentic-era ready.

#### The Final Rework "One-Shot" Prompt

So the final prompt includes the following requirements:
- Create an integration test that the agent can use to prove everything is working end-to-end
- Split up the operations against the Teams app, mostly for my own sake, to better understand the flow of the operations
- Add a script for showing the status of the Teams app and guidance as to what operation should be performed next
- I file/ command logical layout of what scripts need to be implemented
- Describe the specific approach to dealing with permissions requirements, in the case, there's a break-glass button to activate Global Administrator on my account, this highlights a failure of my platform to offer a more granular permissions model, or a failure of my own, that I don't understand the permissions model well enough to implement it better

> # Automate Teams Install
> 
> We need to plan out a way to automate the installation / uninstallation of the Teams app defined in this project.  
> 
> Currently it's a manual process getting the teams bot deployed to the correct channel.  
> 
> We need to track our workflow for this in docs/teams_app.md.  That file must be kept concise, and should include things like, "Once `azd up` has been performed, run `scripts/exe/manage_teams_app register`.  
> 
> Due to limitations in permission, we'll need to rely on the user activating Global Administrator using PIM for some of these operations which require elevated permissions.  
> 
> Our implementation should land in these representations:
> 
> - infra/
>   - App Registration with AppCatalog.ReadWrite.All, TeamsAppInstallation.ReadWriteForTeam, etc.  
> - `scripts/exe/manage_teams_app`
>   - Use the App Registration to authenticate wit Graph over HTTP
>   - Prompt the user for device-code authentication (they will choose an admin)
> - `scripts/exe/manage_teams_app register`
>   - Verify user permissions, prompt to activate Global Admin PIM if required
>   - Install the app into the org's app catalog
> - `scripts/exe/manage_teams_app list-apps`
>   - List custom apps (apps like this one) in the organization's app catalog
> - `scripts/exe/manage_teams_app list-teams`
>   - List the teams that the user has permissions to install an app into
> - `scripts/exe/manage_teams_app install 'Team Name'`
>   - Verify the selected user has the required permissions to install the app to the specified team
>   - Install the app into the specified demo team
>   - Register the team's "General" channel as the desk for the app
> - `scripts/exe/manage_teams_app uninstall 'Team Name'`
>   - Verify user permissions, prompt to activate Global Admin PIM if required
>   - Removes the app from the Teams channel
> - `scripts/exe/manage_teams_app unregister`
>   - Verify user permissions, prompt to activate Global Admin PIM if required
>   - Removes the app from the Organization's App catalog
> - `scripts/spec/integration/teams_bot_spec.rb`
>   - Add a test to validate that the bot is correctly
>     - Registered in the app catalog
>     - Added to the "Demo Team" team
>     - Is able to announce when visitors are being handed off to an operator in Teams
>     - Users are able to accept the handoff and transmit messages to the visitor


#### Conclusion

It cost a lot of time grasping the missing context, but now that I have it, I can go back to vibe coding... but at this point, it wasn't the same *content creator's* refrain of "LOOK AT THIS THING I DID EVEN THOUGH I DON'T KNOW HOW COMPUTERS WORK," so is it still vibe coding?  It's certainly not conventional software engineering... I'm gonna miss that but it does take a really long time, and frankly, people with money to pay for the craft never actually cared...

Also, you might be wondering, "What ever happened to the m365 CLI? He said he knew nothing about, but said almost nothing about it?" well... I finished reading the outputs of my exploratory prompt and decided I didn't need to know about that since I have Ruby and the REST API for Graph at my disposal.  I might be missing out, I guess we'll never know :)
