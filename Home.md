# Project-Skill-Studio

Turn any project into a repeatable **Skills Studio** and turn itself into your project **Management Studio**.

## Why 
You spend time telling Claude exactly what to do, tweak, adjust, modify untill it is just right for you... Then you open a new project and repeat yourself.  That is how myu side **Project --> Skill ==> Management** came into existance. 

I asked why not convert all that into a small suite of project-specific skills plus a tracking discipline, so every project me or my team build is repeatable, canon-compliant, and resumable across sessions and across different Claude instances.

## How
Every project builds up its own working knowledge: where the real files live, what must never change silently, what "done" means for each part. Normally that lives in one person's head or a chat transcript and is gone by the next session — so each time, Claude relearns the project from scratch.

Project Skill Studio captures that knowledge **once**, as installed skills and trackers, so Claude picks your project up the same way every time. One run interviews the project, designs the skills it actually needs, writes and packages them, and installs the tracking — a state file, per-line trackers, a decision log, and three dashboards — that keeps everything honest over time.

## The manual

- **[[Quick start|Quickstart]]** : From zero to a working studio in a few steps.
  - **[[Using the main functions|Main-functions]]** : Run a studio, resume, add a skill, refresh a dashboard, close out.
  - **[[Skills & dashboards|Skills]]** : Enderstand what each part is for.
- **[[Manage your project studio|Your-project-studio]]** : Convert itself into an simple project managment tool.


## What the first run leaves you with
Your **[[Skills & dashboards|Skills]]**
- A **skill suite** managed as installable `.skill` files
  - **Your own actions** as **repeatable skills** 
  - **Memories** and  **Visual Identiy** to keep this and your next project consistent
  - **studio-ops** to maintain, add, upddate & your `.skill` 
  - *task orchastrator* to help optimise your token usage

- **Memory that survives** as `SESSION_STATE.md`
  - **Tracker(s)** : help you remember every thing on your whishlist  
  - **Decision(s)** : remind you to resolbe blockers and questions holding up your build

- **Starter dashboards** 
  - **SKills** : What is the use of skills if you forget about them
  - **Facilitator** : Coordinate and plan across **all** your projects from a **single pane of glass**  
  - **Resources** : Your mini people & reource manager.

## What the Second run leaves you with
Converting all this into your mini **Project Management Styudio**
- **Add** more trackers i.e. sub-project you want to track seperately. 
- **Facilitator** & **Resources** becomes your visual tracker and coordination of all your projects sugestions, ideas, even other non-developement actions i.e. budgetall of this 
- **One Prompt** that consolidate your instructions to Claude to close blockers or start with next priority items, into a single prompt to execute (ideally hand to Claud Dispatcher) 

### Dependancy 
- Anthropic's **skill-creator** (authors and packages the skills) and **task-orchestrator** (a standing dependency of every generated skill).
