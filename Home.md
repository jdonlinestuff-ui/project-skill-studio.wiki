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
  - **Tracker(s)** to help you remember every thing on your whishlist  
  - **Decision(s)** to resolbe blockers and questions Claude is waiting on you to resolve

- **Three dashboards** 
  - **SKills** what is the yse if you forget aboutr them
  - **Facilitator** coordinate and plan all your projects next steps from a **single pane of glass**  
  - **Resources** your mini people /  task tracker.

## What the Second run leaves you with
Start using it as your Project Management tool
- Adding and manageing sub-project you want to track seperately 
- USe the **Facilitator** & **Resources** to plan and action sprints, record updates, ideas, even budjet and other non-developemtn actions to track
- Consolidate all of this into a single prompt to execute (ideally hand to Claud Dispatcher) 

### Dependancy 
- Anthropic's **skill-creator** (authors and packages the skills) and **task-orchestrator** (a standing dependency of every generated skill).
