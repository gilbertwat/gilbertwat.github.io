---
title: "Coding With Agents Is a Pseudo-Delegation"
subtitle: "Coding agents are neither a new layer of abstraction nor a form of delegation — and a suggestion on how a technologist should use them"
tags:
- "building"
- "agentic-software-development"
- "developer workflow"
- "delegation"
permalink: "coding-with-agents-is-a-pseudo-delegation/"
excerpt: "LLM coding agents are not a new layer of abstraction and not a form of delegation. They are a pseudo-delegation: a better search engine, auto-complete engine, and vulnerability finder — and overusing them costs us skill, responsibility, and craft."
---

*and a suggestion on how should a technologist use it*

*Acknowledgement: This article is assisted by AI on grammatical mistakes and reference researching.*

# Preface

A right mental model on LLM assistance in building software is crucial for us to correctly understand our responsibility as a software engineer and maintain a solid ground to work in the deafening noise in the industry. And a clear understanding of our responsibility in the workplace will enable our possibility to produce quality work that contribute to both personal fulfillment and corporate long term interest, which has already been damaged by the decreasing quality of software [from](https://cybernews.com/security/lovable-ai-apps-expose-personal-information/) [startups](https://blog.railway.com/p/security-disclosure-wednesday-october-21st) [to](https://www.inc.com/moses-jeanfrancois/17-billion-dollar-nvidia-backed-startup-breached-twice-18-days/91434215) [big](https://tech.yahoo.com/computing/articles/microsofts-outlook-outage-came-down-161709264.html)[tech](https://www.msn.com/en-us/news/other/apple-services-hit-by-widespread-outage-users-flag-problems-with-icloud-app-store-and-apple-pay/ar-AA2hRQRr), down to the level of infrastructure.

I am convinced that LLM or coding agents, no matter how sophisticated it is, is no more than a pseudo-delegation from the engineers using it, contradicting to the AI enthusiasts' claim on "LLM is a new layer of abstraction, just like assembly code to machine code or C to assembly code." [Andrej Karpathy the co-founder of OpenAI said so as early as mid-2023](https://x.com/karpathy/status/1674873002314563584). Let's first validate the claim from a theoretical point of view and experiences after 3 years of practical application.

![Andrej Karpathy on X, mid-2023: "LLMs created a whole new layer of abstraction and profession."](/assets/images/2026-12-08-coding-with-agents-is-a-pseudo-delegation/karpathy-tweet-llms-are-a-new-layer-of-abstraction.png)

# What is a proper layer of abstraction?

A software engineer core job is to maintain a proper layer of abstraction in their systems. In the essence, a layer of abstraction is always deterministic in nature, regardless of the quality of the abstraction. Take a [God Class pattern](https://linearb.io/blog/what-is-a-god-class), which in most of the cases is a bad abstraction. At least it is consistent and deterministic. A leaky abstraction leak deterministically. But imagine we take the spec driven development approach as an thought experiment. We retain all the specs and test suites and remove the implementation code, and ask the LLM to generate a new "instance" of the same piece of software, the new software will not be identical to the old one even on the interface level. The new software will have subtle interfacial and behavioral differences. Those subtle differences could be critical, or not.

One might argue this definition is outdated in the era of AI. Other than an abstraction must be deterministic, A right level of abstraction should meet certain criteria:

1) It is as easy to navigate as the developer 
2) It is easy to understand by the clarity of the module boundary
3) data flow is as simple as possible
4) It should strike a balance between composable and specificity

A right level of abstraction is a critical of a clear and simple solution. A clear and simple solution is also reliable and secure as a software engineer can understand exactly how the solution works easily. This attribute give confidence to a software engineer when they modify the system, either because we need to shoot bugs or add new features, LLM assisted or not. 
## AI doesn't meet the requirement

The problem is the AI harness, specs and tests from the LLM doesn't provide all of the above characteristics. LLM generated code is random in nature. After the generation is reinforce trained by your current codebase and the common enterprise implementation patterns in the world, the output is almost always an over-engineered solution. Or the output is implemented with an optimization of the wrong aspect. The resultant lines of codes include subtle deviance of behaviors in the most unexpected place in a sea of code as my examples in below.

For example, I am creating a job to call LLM once for a summary of a file for its content. It is as clear as I have written - 1 job for 1 file, and the use case from the UI is always summarize 1 file at a time. But as I discovered it in the code review, the LLM "decided" "because" it need to run a test that test multiple job running more efficiently, it implements the job to a batch job for summarizing multiple files at once.

Also another instance is that there is a critical if-statement in the chat session that determine the type of conversation we are in. I only discover it is plainly wrong after a few iterations with the users on this critical if-statement as it is buried in the code bloat I allow to be created.

Moving up a level from the code to the module, the module boundary "choices" from the LLM always require a human to approve or improve the quality. The boundary of the modules serves as a "part" of the systems with a clear responsibility in the system running them. If it is badly designed, 2 situations will happen: either the system is too convoluted to understand or the system responsibilities spreads across too many files. 

Both code conciseness and module boundary are critical to build a robust and secure system, and the LLM generation can only meet those desirable outcome by chance, no matter how many skills, harness, specs and test you are surrounding it with. And the effort to surround it grows as the scope of generation is getter bigger. Then there is a paradox: as you spend more time increase the chance of the AI to output the correct outcome by adding harnesses after harnesses, the time may, by chance, requires more time and effort than writing your own. 

## I underestimate AI, or am I?

A more optimistic view of the capabilities of AI might look like this, "Maybe the probability of speeding up the implementation correctly may be good enough for most of the time, and this speed up will be shown if I run enough iterations of SDLC. And I can also refactor all the technical debt with AI in a fraction of time." But this view discounted 3 key factors in increasing severity of loss in 3 aspects: fluctuation in the quality of generation, token cost and the human ability as a fallback. They are betting on the J-curve of productivity shown in below:

![The J-curve describing the AI productivity paradox: stakeholders expect an immediate jump in productivity, what usually happens first is a dip](/assets/images/2026-12-08-coding-with-agents-is-a-pseudo-delegation/ai-productivity-paradox-j-curve.png)

There is multiple experience in these 3 years we can observed that the quality of model generation, given the same prompt and harness, fluctuate not only across model, but even within models. A [simple](https://x.com/chetaslua/status/2117169796290916732) [search](https://www.reddit.com/r/ClaudeCode/comments/1xqti7s/the_model_either_got_nerfed_or_i_have_another/) of degradation of quality of generation across social medias in the timeline will reveal people are complaining about "intelligence degradation" or "sudden nerf of llm model". If we use the analogy from Sam Altman on intelligence as utility in the likes of water and electricity, this doesn't cut it for no one will expect a sudden drop of services on utility. 

To make things worse, the token cost now is [heavily subsidized](https://www.upbound.io/blog/anthropic-is-subsidizing-our-ai-coding-at-13x.-how-long-will-it-last) by the previously free cash flow of the hyperscalers, as shown in [all financial news and their own financial reports](https://www.jpmorgan.com/insights/global-research/artificial-intelligence/ai-capex). What if the token cost is 4-5x from now? The cost of the token will be a limiting factor on making sure we are using the LLM sanely. Of course in the history of software, the cost of compute is always going downwards based on the Moore's law, and I can foresee the scope of AI assistance should be expanded accordingly. But this will hit another limiting walls - the human limitation.

When you don't exercise a certain skill, the deterioration of the said skill is certain. In a [research](https://journals.sagepub.com/doi/10.1177/10648046241236519), critical cognitive and occupational skills focus on accuracy decayed the fastest in a mere 6 months. This is exactly countering what the AI maximalists, and even myself 3 years ago, propose in the era of AI, only judgement and taste matters - how can a technologist develop all the taste and judgement without making mistake and going through the "hardship" of building the wrong things wrongly? In the other professionals such as [surgeons](https://substack.com/@michaelmeneghini/note/c-370740213?utm_source=notes-share-action&r=iqxi6), tools are tools to be used and it won't make the professional unable to perform their tasks. Also don't take my words, take [Donald Knuth's take on how he use Claude](https://news.ycombinator.com/item?id=50755200).

![Figure 1. Skill decay prediction graph: the share of workers performing a task correctly falls steadily with weeks without practice](/assets/images/2026-12-08-coding-with-agents-is-a-pseudo-delegation/skill-decay-without-practice.png)

Of course this can be "solved" by human augmentation, which touches the topic of transhumanism and the Pope - a person who is leading one of the oldest organizations in the world, addresses [how bad this idea would be for us in his 44,000 word letter](https://www.vatican.va/content/leo-xiv/en/encyclicals/documents/20260515-magnifica-humanitas.html).

# What is pseudo-delegation?

So far I hope we established that LLM is not a new layer of abstraction. Then what roles does it plays in a software development life cycle? Some of our respectable peers in the industry also promote [it is a form of delegation](https://daily.dev/posts/llms-are-not-an-abstraction-they-are-delegation-ewquianyj). On the surface, the analogy is appropriate: AI agent output codes like a human did pre-AI agent era, it can generate a piece of code with 80% of accuracy and filled up the 20% of the requirement with a reasonable assumption, which is good enough for business use cases. And you are still responsible for the code it generated. Sounds very much like an junior working under your supervision.

Instead it isn't.

![The AI code maintainability triangle: senior dev oversight, AI guardrails, and junior dev growth all pushing down maintainability](/assets/images/2026-12-08-coding-with-agents-is-a-pseudo-delegation/ai-code-maintainability-triangle.png)

From a growth perspective, the juniors you delegate to will grow to meet your standard and potentially overtake you. They can be held responsible given enough time and investment from both you and the juniors. And by this you can also learn more from the journey about an important skill - the skill of leading with technical excellence. Juniors also will develop a new ways of looking at the system and potentially improve your system in a novel way, but in a directionally correct way compare with AI - coding agent with the best models with the best harnesses is always asking trivial or unimportant questions randomly. 

Taking a step backward assume we don't care about the younger generation, the cognitive loads of the senior is proven to hit the human limit, as I described in my previous article. Of course if I am a salaried software developer under the pressure of ship faster and tokenmaxing from the management, I foresee the speed may go further up as I - AKA [the meat proxy](https://meatproxy.me) behind is clicking "Yes" and go for default for all coding agent prompts for decision. 

To further take a step backward and care less about the well-being of senior engineers, we loss the fitness of our solution to a particular context. An example is creating a task system for the chat session in my product. From the first glance, todo list sound like a textbook system for beginners, but as I design, I discover the task system in my product has no concept of ending a task, and I implement accordingly with a simpler task system.

In a small conclusion for this session, 3 benefits of the humanity will emerge from the good ol' delegation: fulfillment, responsibility and creativity. which none will be arise from the AI delegation we are currently experimenting as an industry, with a plausible and early signal it is detrimental to all 3 of them. I might further argue that good ol' delegation is better for business but it depends on your time horizon of your business - the shorter it is, the less true this is.

# AI sounds useless, Or is it?

I hope you are convinced that your coding agent is not a new layer of abstraction, and it is not a form of full delegation. It nevertheless a new and powerful tool: It is a auto-complete engine with a larger scope; a search engine with a capabilities to present the result in a easy to digest formats; a mix and match engine to mix and match the information it has access to and apply them in your context. With such classification, I think it is easy for software engineers who care his craft to harness the coding agent on the right things. Here are some of my suggestions:
![Where a coding agent genuinely helps: preparing documentation, hardening security, writing test cases, auto-completing well-defined tasks, prototyping, and combining information from sources, all around a human implementing the core](/assets/images/2026-12-08-coding-with-agents-is-a-pseudo-delegation/where-coding-agents-help.png)

## Writing documentation 
I don't think any developers like to type them out. From my experience the LLM excels in helping us to generate readable functional documentation with enough guardrails on section separation and scoping. For other more tailored and educational content, you might want to use the generated documentation as a source and tailor for the target audience instead of directly publish it to them. [People are tired of reading AI slop](https://x.com/zhizdev/status/2119874095269707977).

## Document searching and application in context
Nowadays, RAG and other grounding tactics provide accurate and relevant results, as our experience in building a series of chatbots with a strict requirement on the accuracy of knowledge retrieval. This realization gives me confidence in a new way to interact with high quality software and libraries to quickly generate possibilities, prototype integration and application in your system. Combine with another strength of LLM on prototyping, we can speed up the integration of new libraries and functions without sacrificing the software quality.

## Protoyping
Other than the common UI prototyping, I have success in testing different approaches and prototyping the real impact of system design. Take the job example earlier, I am able to have a few versions to run on a large enough dataset and compare them side by side to find out the right abstraction that is simple to maintain and token saving.

## Test cases and test code generation
Test case generation is a perfect ground for LLM to contribute in. First of all it is non-production, meaning the lack of precision in these codes won't be shipped to the customers. Also most of the test cases are simple, small in scope and in vast amount of them. LLM can contribute to this front with their vast information and apply directly in your codebase. And linux kernel is [taking this approach](https://www.reddit.com/r/linux/comments/1y4prjg/linus_torvalds_tell_your_ai_companion_to_get_its/).

## Auto-complete Engine for well-defined scope
For features that you have already done multiple times and you already taken enough time to think through the alternatives, it is also good at auto-complete from your brain and save potentially hours of typing them out and stumble in low-level debugging. When I was building RESTful API for the apps to interact with the database and building standard features like user profiles and view page for documents, I use coding agent to generate the code without losing controls.

## Security Red Teaming and patching?
This is only my speculation. Given so many of our software and SaaS service is under attack, AI agents must play a role on these attack, with ability to spin off so many instances and the relentlessness of AI agents to achieve their goals, this makes a great tools to play offense on your tech infrastructure and software. If you are a security experts, I am keen to learn from you on this matter.

# Conclusion
Finally, I hope we come to an actionable understanding of the role of coding agents, no matter how smart they become - not as a layer of abstraction or a form of delegation, but a better search engine, auto-completion engine and a security vulnerability finder. Overusing it will result in a degradation of skills and standard of service, and almost a sacrilege of our professional. By adopting this mindset, we can directly address the noise from distracting us from building useful AI harnesses, or just software.
