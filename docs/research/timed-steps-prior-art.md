# Timed steps and work-back timelines: prior art

How do recipe formats, recipe apps and meal planners model the timing of a step? And how do they work a plan back from the time food should be ready? This page answers that from primary sources: format specs, source code, and the makers' own help pages, sites, release notes and App Store text. It was researched on 13 December 2026.

It feeds three decisions in the Meal timeline effort: what a step's timing holds, how steps are ordered on a timeline, and following the timeline on the day. Rosa's words are used for Rosa: a meal is one recipe, each dish is a group, and the timeline is worked back from the ready time. Other products' own words (dish, serve time) are kept when describing them.

## What this means for Rosa

### What a step's timing holds

- **One number per step is the norm.** Tandoor stores whole minutes, Mealie whole minutes (kept as seconds), and schema.org one ISO 8601 duration. No format or app found splits one step's time into hands-on and hands-off.
- **Ranges mostly stay in the text.** Google's own example step says "Bake 40 to 45 minutes" in plain text. Crouton and Pestle recognise ranges when they pick times out of text. Only Cooklang stores a range as a range, and its countdown starts at the lower end. Homsy plans a turkey on the long end of a range and adds a check at the short end. If Rosa allows ranges, it needs a rule for which end the timeline uses.
- **Rests are their own spans.** The cooking planners treat resting as a span of its own after cooking (Holiday Dinner Planner, Homsy, Kitchen Pass, Simmer). In Rosa a rest fits as a step with its own duration ("Rest the turkey"), so it needs no extra field.
- **Hands-on time matters to planners for one reason:** a cook has one pair of hands. Holiday Dinner Planner and Homsy move hands-on prep earlier so two jobs never overlap. Mise uses the split to tell the cook when they can walk away. Simmer sorts each dish's steps into prep, cook and rest. Formats split time by kind only for the whole recipe (schema.org `prepTime`, `cookTime`, `performTime`; Tandoor's working and waiting time).
- **A plan wants a number the cook has checked. A timer can live in the text.** Tools that build a timeline mostly take durations as numbers the cook types or drags (Tandoor, Holiday Dinner Planner, Kitchen Pass, Ready Time, Simmer). Homsy uses its own fixed minutes for each dish. Simmer, Mise and TimeFork can also pull durations out of an imported recipe's text. Apps that only offer timers pick times out of the step text (Paprika, Crouton, Pestle) or mark them inline (Cooklang). Parsing gives a tap-to-start timer, but not a number the cook has confirmed.

### How steps are ordered on a timeline

- **No recipe format says which steps run side by side.** Steps are an ordered list. Formats offer sections to group them (schema.org `HowToSection`, Cooklang sections), which match Rosa's groups. Nothing marks two steps as concurrent or one as waiting for another.
- **Work-back planners share one shape.** Each dish is a short chain (prep, cook, rest, or named steps) that ends at the serving time, and the dishes run side by side. Homsy and Kitchen Pass lay each chain end to end exactly like this. Holiday Dinner Planner and Simmer use the same prep, cook and rest shape per dish. In Rosa's terms: steps in a group run in order, groups run side by side, and every group ends at the ready time. That needs no input beyond durations.
- **Planners add resource rules on top.** One oven holds one temperature, there are only so many burners, and one cook can do one hands-on job at a time. Holiday Dinner Planner and Homsy move hands-on prep earlier so it never overlaps, which breaks the strict end-to-end chain. Rosa has ruled out the oven rules. One pair of hands is the only rule that isn't about equipment.
- **Not every dish ends at the serving time.** Homsy puts desserts 45 minutes after it. Holiday Dinner Planner lets a dish finish early by as long as it can be held warm. Kitchen Pass holds dishes warm to clear oven clashes.
- **A single chain can't say "while".** Ready Time and Tandoor 1.5 run all steps one after another. Ready Time's own Christmas example has a step called "Prep potatoes, veg & Yorkshire batter while it roasts", placed after the 3-hour roast, not beside it.
- **Steps on earlier days.** Homsy uses a dated serving time and lists make-ahead steps under "The days before". Great British Chefs' plan uses headings such as "Christmas Eve" and gives clock times only on the day. Both bear on the map's open question about steps long before a dateless ready time.

### Following the timeline on the day

- **A cook mode without a timeline has nothing to be late against.** Paprika, Mela, Crouton and Pestle focus on one step at a time. They and Cooklang's apps run timers that the cook starts, and that can be paused or changed. Tandoor's timer has +1 and −1 minute buttons and shows the clock time it will finish.
- **Planners that run the day let the cook say what happened, then move the plan.**
  - Ready Time: tap Done and the rest of the plan moves up. Ask for 5 more minutes and it shows when you'll really finish.
  - Holiday Dinner Planner (iPhone): tell it a dish needs 15 more minutes. Dishes already cooking stay put. Only the steps that depend on the late dish move. If dinner can't be on time, it offers the earliest time that works, or keeps the time and says which dishes will be behind.
  - Kitchen Pass: if the plan should already have started, it lists the steps you missed and offers the earliest serve time that still works, in one tap.
  - Tandoor 1.5: set the clock time a step actually started, and every step's time shifts with it.
- **Changing the ready time is offered, not imposed.** Holiday Dinner Planner and Kitchen Pass both propose a new time and leave the choice to the cook.
- **Alerts.** Native apps alert with the app closed or the phone locked (Paprika, Cooklang's app, Holiday Dinner Planner). Kitchen Pass is the closest match to Rosa: one offline web page that shows notifications while its tab is hidden and keeps the screen awake.

## At a glance

| Source | A step's time holds | Side by side or in order | How durations are entered | Running late |
| --- | --- | --- | --- | --- |
| Cooklang | One value or a range, per timer in a step | Steps in order, in sections | Marked inline in the step text | Cook pauses or restarts timers |
| schema.org | ISO 8601 durations on `HowToDirection`; a step has only the generic `timeRequired` | Ordered list, `HowToSection` groups | Structured property | Not covered |
| Open Recipe Format | A duration such as `25M` is described, but no key is defined | Ordered list | Field | Not covered |
| Tandoor | Whole minutes | Steps in order; 1.5 places them one after another | Number field | Timer ±1 min; 1.5 shifts all steps |
| Mealie | Whole minutes, stored as seconds | Steps in order | Number field | No timer |
| Paprika | Nothing stored on the step | Steps in order | Picked out of the text | Independent timers |
| Mela | Nothing stored on the step | Steps in order | Not documented | Timers in cook mode |
| Crouton | Nothing stored on the step | Steps in order; several recipes in one session | Picked out of the text | Independent timers |
| Pestle | Nothing stored on the step; ranges recognised | Steps in order | Picked out of the text | Independent timers |
| Holiday Dinner Planner | Per dish: hands-on prep, cook, rest, how long it holds | Dishes side by side, all end at dinner | Fields | Add minutes; dependent steps move |
| Homsy | Per dish: a chain of timed steps, then a rest for the main | Chains end at serving time; desserts 45 min later | Fixed dish list, turkey weight | Calendar alarms only |
| Kitchen Pass | Per dish: prep, cook, rest, check interval | Dishes side by side, all end at serving time | Fields | Missed steps and a new serve time |
| Ready Time | One duration per step | One chain | Field | Done moves the rest; extra minutes show the new finish |
| Simmer | Per dish: prep, cook and rest steps | Dishes side by side, all end at serving time | Drag on the timeline; parsed on import | A current-time line moves down |

## Formats

### Cooklang

- **A timer sits inside a step's text.** `~{25%minutes}` is a timer, and `~eggs{3%minutes}` a named one. "Applications can use this name in notifications" ([Cooklang spec](https://cooklang.org/docs/spec/)). The grammar makes a step a run of ingredients, cookware, timers and text ([EBNF](https://github.com/cooklang/spec/blob/main/EBNF.md)).
- **A timer can be a range.** `~{25-30%minutes}` is valid. "A countdown for a timer range starts at the lower end, so the cook checks early and keeps going if needed" ([spec, Ranges](https://cooklang.org/docs/spec/)).
- **Steps and groups.** "Each paragraph in your recipe file is a cooking step." Sections such as `== Filling ==` group steps for components "that need to be prepared separately" ([spec](https://cooklang.org/docs/spec/)). Nothing marks steps as concurrent or dependent.
- **Recipe-level times are metadata.** Canonical keys are `time` (or `duration`), `prep time` and `cook time`, written as text such as `1h30m` ([conventions](https://github.com/cooklang/spec/blob/main/conventions.md)).
- **Timers don't scale.** "Cooking times typically remain the same regardless of portion size" ([conventions](https://github.com/cooklang/spec/blob/main/conventions.md)). This matches Rosa's rule that a duration doesn't change with sizing.
- **In the apps, the cook drives.** Tapping a time starts a timer. Several run at once, each with its own name and progress, and can be paused or restarted. They alert with the phone locked. The iOS picker goes up to 999 hours, and apps start timers only for seconds, minutes and hours. The post frames concurrency as the cook's job: "Real cooking is concurrent", with a Sunday roast's beef rest, Yorkshires and gravy as three timers ([Cooklang blog, Cooking Timers That Live Inside Your Recipes](https://cooklang.org/blog/46-cooking-timers-in-recipes/)). There is no schedule, so there is no notion of running late.

### schema.org Recipe, HowToStep and HowToDirection

- **The step itself has no time properties.** `HowToStep` is "an ordered list with HowToDirection and/or HowToTip items" ([HowToStep](https://schema.org/HowToStep)). Its only time-like property is `timeRequired`, inherited from `CreativeWork`: "Approximate or typical time it usually takes to work with or through the content of this work" (same page).
- **`HowToDirection` carries three times**, each a `Duration` in ISO 8601 format ([HowToDirection](https://schema.org/HowToDirection)):
  - `prepTime`: "The length of time it takes to prepare the items to be used in instructions or a direction".
  - `performTime`: "The length of time it takes to perform instructions or a direction (not including time to prepare the supplies)".
  - `totalTime`: the same "including time to prepare the supplies".
- **The split is supplies against doing, not hands-on against hands-off.** There is no property for a wait or a rest.
- **`Recipe` adds `cookTime`**, "The time it takes to actually cook the dish", to the three times it inherits from `HowTo` ([Recipe](https://schema.org/Recipe), [HowTo](https://schema.org/HowTo)).
- **Order only.** `recipeInstructions` is "an ordered list with HowToStep and/or HowToSection items" ([Recipe](https://schema.org/Recipe)). `HowToSection` is "a sub-grouping of steps … (e.g. steps for making a pie crust within a pie recipe)" ([HowToSection](https://schema.org/HowToSection)). Lists can be marked ascending, descending or unordered ([ItemListOrderType](https://schema.org/ItemListOrderType)). Nothing says two steps happen at once or one waits for another.
- **Google uses no step times.** Its recipe guidance lists `itemListElement`, `text`, `image`, `name`, `url` and `video` for `HowToStep`, and only `text` for `HowToDirection`. Its example steps keep times in the text: "Bake 40 to 45 minutes", "Cool on cooling rack at least 2 hours before serving". Recipe-level `prepTime` and `cookTime` should be used together, or `totalTime` ([Google Search Central, Recipe structured data](https://developers.google.com/search/docs/appearance/structured-data/recipe)).

### Open Recipe Format

- Steps are "a list, in order, of steps to be performed". Each step is a dict in which `step` (the text) is the only required item. Others are `haccp` and `notes`. Timing is recipe-level only: `oven_time`, "an overall value, which refers to the recipe as a whole" ([ORF reference](https://openrecipeformat.readthedocs.io/latest/topics/reference/orf.html)).
- The alerts tutorial says a step may hold "extra, computer-readable information", "for instance, a duration … such as 25M", in units from seconds to years. It imagines a cook pressing a button as cookies go in, and an alarm 12 minutes later ([Using Alerts](https://openrecipeformat.readthedocs.io/latest/topics/tutorials/using-alerts.html)).
- Neither the reference nor the JSON schema defines a key for that duration ([schema.json](https://github.com/techhat/openrecipeformat/blob/master/schema.json)). So the per-step duration is described but not specified.

## Recipe apps

### Tandoor Recipes (open source)

- **A step has one time, in whole minutes.** The `Step` model has `time = models.IntegerField(default=0)`. The recipe has `working_time` and `waiting_time`, which is a hands-on and hands-off split for the whole recipe only ([models.py](https://github.com/TandoorRecipes/recipes/blob/develop/cookbook/models.py)). The recipe view labels them Working Time and Waiting Time, in minutes ([RecipeView.vue](https://github.com/TandoorRecipes/recipes/blob/develop/vue3/src/components/display/RecipeView.vue)).
- **Entered in a number field.** The step editor shows a Time field, with a minimum of 0 and steps of 5 ([StepEditor.vue](https://github.com/TandoorRecipes/recipes/blob/develop/vue3/src/components/inputs/StepEditor.vue)).
- **A step with a time gets a timer.** A stopwatch button starts a countdown of `step.time * 60` seconds ([StepView.vue](https://github.com/TandoorRecipes/recipes/blob/develop/vue3/src/components/display/StepView.vue)). The timer shows the time left and the clock time it finishes at. It has −1 and +1 minute buttons, pause and stop ([Timer.vue](https://github.com/TandoorRecipes/recipes/blob/develop/vue3/src/components/display/Timer.vue)).
- **Tandoor 1.5 placed steps on the clock, forwards.** Each step's offset was the sum of the times of the steps before it, so steps ran strictly one after another. The start time defaulted to now, whenever any step had a time ([RecipeViewComponent.vue at 1.5.19](https://github.com/TandoorRecipes/recipes/blob/1.5.19/vue/src/components/RecipeViewComponent.vue)). Each step showed its clock time. Setting a step's time worked back to a new start time, so every step shifted together ([StepComponent.vue at 1.5.19](https://github.com/TandoorRecipes/recipes/blob/1.5.19/vue/src/components/StepComponent.vue)). I did not find this in the current step and recipe views.

### Mealie (open source)

- **Per-step durations arrived in v3.30.0** (31 October 2026), from pull request #8705, "Instruction durations" ([PR #8705](https://github.com/mealie-recipes/mealie/pull/8705), [v3.30.0](https://github.com/mealie-recipes/mealie/releases/tag/v3.30.0)).
- The PR adds "an always-visible, optional **Duration (minutes)** field to each instruction editor". Input is whole minutes only, stored as seconds. A missing duration is null, and a legacy zero becomes null. Imported durations that aren't whole minutes keep their exact seconds. Read-only steps show the duration with units. "No automatic timer" ([PR #8705](https://github.com/mealie-recipes/mealie/pull/8705)).
- The schema field is `duration_seconds`, a positive integer up to 2147483647 ([recipe_step.py](https://github.com/mealie-recipes/mealie/blob/mealie-next/mealie/schema/recipe/recipe_step.py)).

### Paprika

- **Nothing is stored on a step.** Directions are one text field. Prep Time, Cook Time and Total Time are recipe fields: "Type any time you like, such as `overnight`, or tap the clock button … to pick the hours and minutes" ([Paprika iOS help, Editing Recipes](https://www.paprikaapp.com/help/v4/ios/editingrecipes/)).
- **Timers come from the text.** "Timers are automatically detected in your recipe's directions and highlighted. In order to start a timer, simply tap on the highlighted time." Manual timers can be named. Timers can be paused, resumed and edited. They "fire a notification and play an alarm sound even if the app is not open", and run up to 99 hours ([Viewing Recipes, Timers](https://www.paprikaapp.com/help/v4/ios/viewingrecipes/#timers)).
- **Cook mode is one step at a time.** It highlights one step, dims the rest, reads it aloud and keeps the screen on. Headings such as "For the sauce:" aren't steps. By voice, "Start the timer" "uses the time in the current step" ([Cook Mode](https://www.paprikaapp.com/help/v4/ios/cookmode/)). There is no schedule, so nothing about running late.

### Mela

- **Nothing is stored on a step.** Instructions are one string "separated by \n". `prepTime`, `cookTime` and `totalTime` are recipe-level strings, and `totalTime` "does not have to be the sum of prepTime and cookTime" ([Mela file format](https://mela.recipes/fileformat/index.html)). Titles in the instructions group steps and restart the numbering ([Mela help](https://mela.recipes/help/)).
- **Cook mode** is full screen, with "all but the current steps … dimmed". You can "start and manage timers right from the cook mode", and "add more recipes to the cook mode and easily switch between them" ([mela.recipes](https://mela.recipes/)). The pages don't say whether timers take their time from the text.

### Crouton

- **Times are detected in the text.** "Crouton detects times within recipes and lets you start timers straight from the steps. A convenient heads up display keeps the times front of mind" ([App Store listing](https://apps.apple.com/gb/app/crouton/id1461650987)). Its site says: "Create multiple timers simply by tapping on them within your recipes steps" ([crouton.app](https://crouton.app/)).
- **Release notes** mention "recognition of cooking times, temperature ranges, and measurements in recipe instructions", "self-naming timers" such as "Overnight marinade", and a "multi-recipe Step-by-Step session" in which each recipe keeps its own scale. Step-by-step cooking can start from today's meal plan ([App Store listing](https://apps.apple.com/gb/app/crouton/id1461650987)).
- No schedule across recipes is documented.

### Pestle

- Guided cooking turns "any recipe into a step-by-step process". You can "set as many timers as you want" ([App Store listing](https://apps.apple.com/us/app/id1574776971)).
- Release notes show timers are read from the text: a fix for "Timer recognition for ranges such as '10 - 15 minutes'"; "Ingredients and timers can now be tapped in the recipe viewer"; "Timers will now name themselves using Apple Intelligence"; and timers that "behave like system timers" with the device muted (same listing). The listing doesn't say which end of a range a timer uses.

### NYT Cooking

- The release notes list "New 'Cook Mode' in the recipe pages" (version 4.158.0, 28 May 2026) and "Timers in CookMode" (version 4.175.0, 10 November 2026) ([App Store listing](https://apps.apple.com/us/app/nyt-cooking/id911422904)). I found no first-party page describing how the timers or cook mode work.

### Samsung Food (formerly Whisk)

- At launch, Samsung said connected cooking "lets users set timers, preheat ovens and send recipes' cook settings straight to appliances through step-by-step guided cooking modes" ([Samsung Newsroom UK, 31 August 2023](https://news.samsung.com/uk/samsung-announces-global-launch-of-samsung-food-an-ai-powered-personalised-food-and-recipe-service)). Its product page says guided cooking helps "with settings, timers, and even sending instructions straight to your oven" ([Samsung Malaysia, Samsung Food](https://www.samsung.com/my/explore/brand/samsung-food/)).
- The Samsung Food help centre refused automated requests (HTTP 403), so how step times are stored or entered could not be confirmed.

### Kitchen Stories

- Not confirmed. The current App Store listing mentions "step-by-step cooking instructions with high-quality photos" but no timers ([App Store listing](https://apps.apple.com/gb/app/kitchen-stories-recipes/id771068291)). Its English website no longer serves recipe pages, so I found no first-party description of timers or a cook mode.

## Planners that work back from a serving time

### Holiday Dinner Planner (web and iPhone)

- **Five numbers per dish.** "For each dish you need five numbers: hands-on prep, cooking time, what it cooks in (and at what temperature), any resting time, and how long it can wait once it's ready" ([How to time a big dinner](https://holidaydinnerplanner.com/guides/how-to-time-a-big-dinner)). A dish is described by these numbers, not by a list of steps.
- **Ordering rules.** "Every dish is placed as late as it can be while still being ready on time." Dishes that can't wait get the slots nearest dinner. Then come the equipment rules (one oven temperature at a time, no more pans than burners) and "one pair of hands": "Lay prep out one job at a time and move the earlier ones back" (same page; [holidaydinnerplanner.com](https://holidaydinnerplanner.com/)).
- **The timeline** lists every event with its clock time and the time left to dinner, such as "11:45 AM −4:15 Turkey into the oven" ([holidaydinnerplanner.com](https://holidaydinnerplanner.com/)).
- **When it doesn't fit**, it tries moving each dish involved earlier, five minutes at a time, and suggests only a change that clears the clash. If nothing works, it says so ([How to time a big dinner](https://holidaydinnerplanner.com/guides/how-to-time-a-big-dinner)).
- **Running late.** "Dishes already cooking stay where they are; only the steps that share equipment with the late dish move. If dinner itself can't be on time, it offers the earliest time that works — or lets you keep the time and tells you which dishes will be behind" (same page). The app page adds "Only the steps that depend on it move — and if dinner itself needs to shift, you choose" ([iPhone app](https://holidaydinnerplanner.com/app)).
- **On the day**, the app sends a reminder for each step, even with the phone locked. Cook Mode shows the next step in large type and keeps the screen awake. It all works offline ([iPhone app](https://holidaydinnerplanner.com/app)).

### Homsy Christmas dinner timings calculator

- **Each dish is a chain of steps laid end to end.** "Each side dish's steps are laid end to end so the last one finishes at serving time, and desserts 45 minutes later." The main "leaves the oven one rest before serving time and goes in one roasting time before that" ([Homsy, Christmas Dinner Timings Calculator](https://gethomsy.com/tools/christmas-dinner-timings)).
- **Steps have names and minutes**, for example roast potatoes: "peel 15 min → parboil 10 min → roast 50 min" (same page).
- **One pair of hands.** "Prep that can wait, like peeling, is moved earlier so one person never has two hands-on jobs at once" (same page).
- **Ranges.** "The FSA gives one time rather than a range, so the plan puts a first check 15 minutes before it." On US timings it starts "the bird at the long end of each range and checking at the short end" (same page).
- **Rest as slack.** The rest starts at 50 minutes and can be set from 20 to 75, because the rest is when the oven is free for other dishes (same page).
- **Days before.** The serving time has a date. Some dishes can be set to "The day before" or "Two days before", and a frozen bird's thaw is counted back at 12 hours per kg. Those steps appear under "The days before" (same page).
- **On the day**, there is no live mode. It offers a printout and a calendar file with "one event per step, each with an alarm at its own minute" (same page).

### Kitchen Pass (open-source single web page)

- A small project, created on 26 November 2026. Its code is a direct primary source for how it works.
- **A dish holds** where it cooks, oven temperature, cook, rest and prep minutes, and an optional repeating check such as "baste every 45 min" ([README](https://github.com/hammyasf/kitchen-pass)). Durations are whole minutes, typed as `3h30`, `3:30`, `210` or `45m` ([core.js](https://github.com/hammyasf/kitchen-pass/blob/main/src/core.js)).
- **Placement.** Each dish is fixed back from the serve time: ready at serve minus any hold, pull at ready minus rest, fire at pull minus cook, prep at fire minus prep. Dishes run side by side. When asked to solve an oven clash, it can finish a dish early and hold it warm, trying up to an hour first and then up to three ([core.js](https://github.com/hammyasf/kitchen-pass/blob/main/src/core.js)).
- **Live service** runs on the real clock, with spoken call-outs, "notifications when the tab is hidden, screen kept awake". You tap SPIKE IT when a step is done ([README](https://github.com/hammyasf/kitchen-pass)).
- **Running late.** If the dinner should already have started, a banner says "Running late", names the prep and fire steps already passed, and offers "Serve at … instead". The new time is now plus the plan's full length plus 5 minutes, rounded up to 5 minutes. Calls more than 2 minutes old when service starts are skipped quietly ([app.html](https://github.com/hammyasf/kitchen-pass/blob/main/src/app.html)). I found no handling for a single step overrunning once service is under way.

### Ready Time

- A general app for working back from a deadline, with a Christmas dinner example. "Set the time you want to eat, put in your own cooking times, and the plan works backward to when each dish has to start" ([Ready Time, Christmas dinner timeline](https://getreadytime.com/routines/christmas-dinner-timeline/)).
- **One chain.** In the example every step starts when the one before ends. "Prep potatoes, veg & Yorkshire batter while it roasts" is placed at 12:00, after the 3-hour roast that started at 9:00 (same page).
- **Running late.** "Tap Done and the rest of your Plan moves up. Need 5 more minutes? Ready Time shows when you'll really finish." Each step has its own alert ([getreadytime.com](https://getreadytime.com/)).

### Smaller timeline apps

These are taken from the makers' own pages only, and are brief.

- **Simmer** puts "the prep, cook and rest steps for every dish on one timeline". You "move a step by dragging it", and stretch its edge to change how long it takes. On import, it "finds the durations in each method step (for example 'roast for 1 hr 20 mins'), works out whether each is prep, cook or rest". While you cook, "a current-time line moves down the timeline". It works offline ([Simmer](https://www.pendragondevelopment.com/simmer/)).
- **Mise** works back from the serving time. "Every step is classified" as active or hands-off, and it adds buffer time by skill level "so … you won't suddenly find yourself 15 minutes behind" ([misechef.com](https://www.misechef.com/)).
- **TimeFork** "uses AI to read the recipe, pull out every timing, and spot which steps can happen at the same time" ([App Store listing](https://apps.apple.com/us/app/recipe-timers-timefork/id6760459398)).
- **Cooking Time Planner** takes dishes with cooking times, and "optionally you can break each dish into multiple steps" ([App Store listing](https://apps.apple.com/us/app/cooking-time-planner/id6757248363)).

### Editorial time plans

- **Great British Chefs** publishes a fixed plan "for a dinner served at 2pm with a 5kg stuffed turkey". It has headings for "Throughout December", "One week before", "Christmas Eve" and "Christmas Day", and clock times only on the day. Several jobs share one line, such as "1pm – remove the turkey … leave to rest, then … make gravy. Turn up the heat …". It says the timings "might need to be adapted" ([Great British Chefs, Step-by-step Christmas planner](https://www.greatbritishchefs.com/features/christmas-menu-planner)).

### Not reached

- **BBC Good Food** blocks this research's fetching tool, so its Christmas timings could not be read.
- **Tesco Real Food** answered HTTP 403.
- **Time To Plate** did not respond.
- I found no interactive supermarket planner that works back from a chosen time.
