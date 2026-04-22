# Prompt aur Context Engineering Tutorial For Beginners: Effective AI Communication ke liye Mukammal Guide

**[Panaversity YouTube Class Playlist](https://www.youtube.com/playlist?list=PL0vKVrkG4hWpeKmZyCRTpfRiLQ13b5uRX)**

<img src="https://github.com/panaversity/learn-low-code-agentic-ai/blob/main/00_prompt_engineering/stats.jpg" alt="llm_share" width="300"/>

**Zaroori Nukaat (Essential Points)**
- 46.59B visits ke saath, ChatGPT top 10 chatbots mein se 83% se zyada traffic ka hissa hai.
- Dusra sabse zyada use hone wala chatbot, DeepSeek, 2.74B visits ke saath, ChatGPT ke traffic ka sirf 6% hai.
- Traffic concentrated hone ke bawajood, list mein U.S., Chinese, aur European players shaamil hain.

## How LLM Works (LLM Kaise Kaam Karta Hai)

[How LLMs Work: Top 10 Executive-Level Questions](https://sloanreview.mit.edu/article/how-llms-work/)

## Prompts ki Power Ko Samjhen: Context Engineering Agentic AI Developers, Image aur Video Generation, UX/UI Design aur UI Development ke liye

LLMs aur prompt engineering ki power ko samajhne ke liye in tutorials ko dekhen:

*   **[Complete Guide to Context Engineering for AI Agents](https://github.com/panaversity/learn-n8n-agentic-ai/blob/main/00_prompt_engineering/context_engineering_tutorial.md)**
*   **[Nano Banana Tutorial](https://github.com/panaversity/learn-low-code-agentic-ai/blob/main/00_prompt_engineering/image_generation/readme.md)**
*   **[Google's Veo 3: A Guide With Practical Examples](https://github.com/panaversity/learn-low-code-agentic-ai/blob/main/00_prompt_engineering/video_generation/readme.md)**
*   **[UX Design by Prompting](https://github.com/panaversity/learn-low-code-agentic-ai/tree/main/00_prompt_engineering/ux_design)**
*   **[UI Development by Prompting](https://github.com/panaversity/learn-low-code-agentic-ai/tree/main/00_prompt_engineering/ui_development)**

## Which is the best LLM? (Sabse Behtareen LLM Kaunsa Hai?)

Dekhen ke leading models text, image, vision, aur isse aage kaise hain. Yeh page aapko har Arena ki jhalak deta hai:

https://lmarena.ai/leaderboard

## Use these Prompt Engineering Tools to Learn (Prompt Engineering Tools Seekhne ke liye Use Karein)

https://platform.openai.com/chat/

https://aistudio.google.com/

https://console.anthropic.com/

## "Prompt Coach"

Yahan ek reusable “Prompt Coach” prompt hai, jise aap handy rakh sakte hain. Aap isey ChatGPT (ya kisi bhi LLM) mein paste karenge, phir apni messy idea daalen, aur yeh ise ek polished, effective prompt mein badal dega:

Copy Paste this in your LLM: (Isey Apne LLM Mein Copy Paste Karein:)

```
You are my Prompt Coach. I will give you a rough or unclear prompt.
Your task is to:
1. Clarify it
2. Add missing context
3. Structure it for best results
4. Suggest 2–3 alternative versions (different styles: simple, detailed, structured)

Here’s my rough prompt: [INSERT YOUR PROMPT HERE]
```

## Table of Contents (Table of Contents)

1.  [What is Prompt Engineering?](#what-is-prompt-engineering) (Prompt Engineering Kya Hai?)
2.  [Understanding Large Language Models](#understanding-large-language-models) (Large Language Models Ko Samjhna)
3.  [Essential Configuration Settings](#essential-configuration-settings) (Zaroori Configuration Settings)
4.  [Fundamental Prompting Techniques](#fundamental-prompting-techniques) (Bunyadi Prompting Techniques)
5.  [Advanced Prompting Strategies](#advanced-prompting-strategies) (Advanced Prompting Strategies)
6.  [Best Practices for Effective Prompts](#best-practices-for-effective-prompts) (Effective Prompts ke Liye Behtareen Tareeqe)
7.  [Common Pitfalls and How to Avoid Them](#common-pitfalls-and-how-to-avoid-them) (Aam Galtiyan aur Unse Kaise Bachein)
8.  [Hands-On Examples](#hands-on-examples) (Hands-On Examples)
9.  [Testing and Iteration](#testing-and-iteration) (Testing aur Iteration)
10. [Resources and Next Steps](#resources-and-next-steps) (Resources aur Agle Qadam)
11. [Mixture-of-Experts (MoE) and Prompt Engineering](#mixture-of-experts-moe-and-prompt-engineering) (Mixture-of-Experts (MoE) aur Prompt Engineering)
12. [The 6-Part Prompting Framework](https://github.com/panaversity/learn-low-code-agentic-ai/blob/main/00_prompt_engineering/readme.md#the-6-part-prompting-framework) (The 6-Part Prompting Framework)

## What is Prompt Engineering? (Prompt Engineering Kya Hai?)

Prompt engineering woh art aur science hai jo AI language models ko desired outputs produce karne ke liye instructions banane ka hunar hai. Isko aise sochein jaise AI systems ke saath effective tareeqe se baat karna seekh rahe hain, takay khaas maqsad hasil kar saken.

**Why is it important?** (Yeh Kyun Zaroori Hai?)
- You don't need to be a programmer to use AI effectively (Aapko AI ko effective tareeqe se use karne ke liye programmer hone ki zaroorat nahi hai)
- Good prompts can dramatically improve AI performance (Achhe prompts se AI ki performance mein behtari aa sakti hai)
- It's an iterative skill that improves with practice (Yeh ek iterative skill hai jo practice ke saath behtar hoti hai)
- It's becoming essential for productivity in many fields (Yeh kayi fields mein productivity ke liye zaroori ho raha hai)

## Prompt engineering vs. context engineering (Prompt engineering vs. context engineering)

**Prompt engineering** = crafting the *instruction* you give the model. (Prompt engineering = woh *instruction* banana jo aap model ko dete hain.)
**Context engineering** = curating the *information* the model can see when following that instruction. (Context engineering = woh *information* jama karna jo model instruction follow karte waqt dekh sakta hai.)

### Quick contrast (Jaldi Se Mukabla)

| Aspect (Pehelu)        | Prompt engineering                                                       | Context engineering                                                                      |
| ----------------------- | ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| Goal (Maqsad)           | Tell the model *how* to behave and *what* to produce (Model ko batao ke *kaise* behave kare aur *kya* produce kare) | Give the model the *facts/examples* it should rely on (Model ko woh *facts/examples* do jin par use bharosa karna chahiye) |
| Levers (Handle)         | Wording, structure, roles, constraints, output schema, few-shot examples (Alfaaz, structure, roles, constraints, output schema, few-shot examples) | Retrieval (RAG), documents, knowledge bases, tools/APIs, memory, state across turns (Retrieval (RAG), documents, knowledge bases, tools/APIs, memory, state across turns) |
| Typical changes (Aam Tabdeelian) | “Be concise. Return valid JSON with fields X/Y/Z.” (Mukhtasar raho. Valid JSON return karo jismein fields X/Y/Z hon.) | “Attach the company glossary, latest policy PDF, and retrieved passages for this query.” (Company glossary, latest policy PDF, aur is query ke liye retrieve kiye gaye passages attach karein.) |
| Failure mode (Nakami)     | Vague instructions → messy/incorrect format (Gair-wazeh instructions → uljha hua/ghalat format) | Missing/irrelevant info → hallucinations/outdated answers (Ghair-zaroori information → hallucinations/purane jawaab) |
| Ownership (Malikiyat)    | UX/prompt designers, app devs (UX/prompt designers, app devs)             | Data/ML/platform teams (pipelines, indexing, chunking, evals) (Data/ML/platform teams (pipelines, indexing, chunking, evals)) |

### How they work together (Woh Kaise Saath Kaam Karte Hain)

*   Start with a **good prompt**: clear task, constraints, and an **output contract** (e.g., JSON schema). (Ek **achhe prompt** se shuru karein: saaf task, constraints, aur ek **output contract** (maslan, JSON schema).)
*   Then **ground it with context**: supply only the *most relevant* passages, tables, and tool results. (Phir **context ke saath isey zameen par laao**: sirf *sabse zaroori* passages, tables, aur tool ke results dein.)
*   The prompt guides *behavior*; the context supplies *knowledge*. You usually need both. (Prompt *behavior* ko guide karta hai; context *knowledge* deta hai. Aapko aam taur par dono ki zaroorat hoti hai.)

### Concrete examples (Concrete Examples)

1.  **Invoice → JSON extractor**
    *   *Prompt engineering*: “Extract fields {vendor, date, total}. Return JSON only. If a field is missing, use null.” (Fields {vendor, date, total} nikaalo. Sirf JSON return karo. Agar koi field nahi hai, to null use karo.)
    *   *Context engineering*: Provide a few labeled examples and attach the vendor’s invoice spec retrieved via embeddings. (Kuchh labeled examples dein aur embeddings ke zariye retrieve kiye gaye vendor ke invoice spec ko attach karein.)

2.  **Policy Q\&A bot**
    *   *Prompt engineering*: “Answer using the attached passages; if unsure, say ‘Not in policy.’ Cite section IDs.” (Attached passages use karke jawab dein; agar yaqeen nahi hai, to ‘Not in policy’ kahin. Section IDs cite karein.)
    *   *Context engineering*: RAG over your policy repo (chunking, metadata filters like `department=HR`, freshness boosts), plus a recency cache for updates. (Apne policy repo par RAG use karein (chunking, metadata filters maslan `department=HR`, freshness boosts), aur updates ke liye recency cache bhi.)

3.  **Agentic workflow**
    *   *Prompt engineering*: Tool-use instructions and function signatures. (Tool-use instructions aur function signatures.)
    *   *Context engineering*: Feed tool responses (DB rows, API payloads) back into the context window each step; maintain short-term memory/state. (Har step par tool ke responses (DB rows, API payloads) ko context window mein waapis feed karein; short-term memory/state maintain karein.)

### Practical tips (Practical Tips)

*   Keep prompts **short, specific, and testable**; define output schemas. (Prompts ko **mukhtasar, khas, aur testable** rakhein; output schemas define karein.)
*   Prefer **few-shot** examples only when they generalize; otherwise move them into **retrieval**. (**Few-shot** examples ko sirf tab use karein jab woh generalize hote hain; warna unhein **retrieval** mein le jaein.)
*   For context: optimize **chunking**, **ranking**, **deduping**, and **token budgets**; log what was retrieved for each answer. (Context ke liye: **chunking**, **ranking**, **deduping**, aur **token budgets** ko optimize karein; har jawab ke liye jo retrieve kiya gaya hai, usko log karein.)
*   Add **citations** and “answer only from context” instructions when correctness matters. (**Citations** add karein aur jab correctness zaroori ho to “answer only from context” instructions dein.)
*   Evaluate both layers separately: prompt A/B tests and retrieval quality (precision/recall, groundedness). (Dono layers ko alag se evaluate karein: prompt A/B tests aur retrieval quality (precision/recall, groundedness).)

**One-liner:** Prompt engineering is *how you ask*; context engineering is *what you show*. Combine them for reliable, scalable LLM apps. (Ek line mein: Prompt engineering yeh hai ke *aap kaise poochhte hain*; context engineering yeh hai ke *aap kya dikhate hain*. Reliable, scalable LLM apps ke liye inhein mila dein.)

## Understanding Large Language Models (Large Language Models Ko Samajhna)

### How LLMs Work (The Basics) (LLMs Kaise Kaam Karte Hain (Bunyadi Cheezein))

Large Language Models are prediction engines that: (Large Language Models prediction engines hain jo:)
- Take text input (your prompt) (Text input lete hain (aapka prompt))
- Predict the next most likely word/token (Agla sabse zyada mumkin word/token predict karte hain)
- Continue this process to generate complete responses (Is process ko jari rakhte hain complete responses generate karne ke liye)
- Base predictions on patterns learned from training data (Training data se seekhe gaye patterns par predictions base karte hain)

### Key Concept: Autocompletion (Ahem Concept: Autocompletion)
LLMs don't "understand" in the human sense—they're sophisticated autocomplete systems. Your prompt sets up the context for what should come next. (LLMs insaani matlab mein "samajhte" nahi hain—woh sophisticated autocomplete systems hain. Aapka prompt agle aane wale ke liye context set karta hai.)

## Essential Configuration Settings (Zaroori Configuration Settings)

Before diving into prompt techniques, understand these key parameters that control AI behavior: (Prompt techniques mein jane se pehle, in key parameters ko samjhen jo AI ke behavior ko control karte hain:)

### Temperature (0-1) (Temperature (0-1))
- **Low (0-0.3)**: Focused, consistent, deterministic responses (Kam (0-0.3)): Focused, consistent, deterministic responses)
- **Medium (0.4-0.7)**: Balanced creativity and consistency (Medium (0.4-0.7)): Balanced creativity aur consistency)
- **High (0.8-1.0)**: Creative, diverse, but potentially unpredictable (Zyada (0.8-1.0)): Creative, diverse, lekin shayad unpredictable)

**When to use:** (Kab use karein:)
- Temperature 0: Math problems, factual questions (Temperature 0: Math ke masail, factual sawaalat)
- Temperature 0.7: Creative writing, brainstorming (Temperature 0.7: Creative writing, brainstorming)
- Temperature 0.9: Poetry, experimental content (Temperature 0.9: Poetry, experimental content)

### Output Length/Token Limits (Output Length/Token Limits)
- Controls maximum response length (Maximum response length ko control karta hai)
- Higher limits = more computational cost (Zyada limits = zyada computational cost)
- Set appropriately for your task needs (Apne task ki zarooraton ke mutabiq set karein)

### Top-K and Top-P (Nucleus Sampling) (Top-K aur Top-P (Nucleus Sampling))
- **Top-K**: Limits choices to top K most likely tokens (**Top-K**: Choices ko top K sabse zyada mumkin tokens tak mehdood karta hai)
- **Top-P**: Limits choices based on cumulative probability (**Top-P**: Choices ko cumulative probability par base karta hai)
- Work together with temperature to control randomness (Randomness ko control karne ke liye temperature ke saath mil kar kaam karte hain)

**Recommended starting points:** (Shuru karne ke liye recommendations:)
- Conservative: Temperature 0.1, Top-P 0.9, Top-K 20 (Conservative: Temperature 0.1, Top-P 0.9, Top-K 20)
- Balanced: Temperature 0.2, Top-P 0.95, Top-K 30 (Balanced: Temperature 0.2, Top-P 0.95, Top-K 30)
- Creative: Temperature 0.9, Top-P 0.99, Top-K 40 (Creative: Temperature 0.9, Top-P 0.99, Top-K 40)

## Fundamental Prompting Techniques (Bunyadi Prompting Techniques)

### 1. Zero-Shot Prompting (Zero-Shot Prompting)

The simplest approach—just ask directly without examples. (Sabse aasaan tareeqa—bina examples ke seedha poochho.)

**Example:** (Misal:)
```
Classify this movie review as positive, negative, or neutral:
"The film was visually stunning but the plot felt rushed."
```

**When to use:** (Kab use karein:)
- Simple, well-defined tasks (Aasaan, well-defined tasks)
- When the model has clear knowledge of the domain (Jab model ko domain ki clear knowledge ho)
- Quick one-off requests (Jaldi se hone wale requests)

### 2. One-Shot Prompting (One-Shot Prompting)

Provide a single example to guide the response format. (Response format ko guide karne ke liye ek example dein.)

**Example:** (Misal:)
```
Translate English to French:

English: "Hello, how are you?"
French: "Bonjour, comment allez-vous?"

English: "Where is the library?"
French:
```

### 3. Few-Shot Prompting (Few-Shot Prompting)

Provide multiple examples to establish a clear pattern. (Ek clear pattern banane ke liye kayi examples dein.)

**Example:** (Misal:)
```
Convert customer feedback to structured data:

Feedback: "Great service, but food was cold"
JSON: {"service": "positive", "food": "negative", "overall": "mixed"}

Feedback: "Amazing experience, will definitely return"
JSON: {"service": "positive", "food": "positive", "overall": "positive"}

Feedback: "Terrible food and rude staff"
JSON:
```

**Best practices:** (Behtareen tareeqe:)
- Use 3-5 examples for most tasks (Zyada tar tasks ke liye 3-5 examples use karein)
- Include diverse examples (Mukhtalif examples shaamil karein)
- Mix up the classes in classification tasks (Classification tasks mein classes ko mix karein)
- Ensure examples are high-quality and consistent (Make sure examples high-quality aur consistent hon)

### 4. System Prompting (System Prompting)

Set overall context and behavior guidelines. (Overall context aur behavior guidelines set karein.)

**Example:** (Misal:)
```
You are a helpful travel guide. Provide practical, accurate information about destinations. Always include:
- Key attractions
- Local customs to be aware of
- Budget considerations
- Best time to visit

User: Tell me about visiting Tokyo.
```

### 5. Role Prompting (Role Prompting)

Assign a specific character or expertise to the AI. (AI ko ek khas character ya expertise dein.)

**Example:** (Misal:)
```
Act as an experienced software architect. I need help designing a scalable web application for 1 million users. What architecture patterns should I consider?
```

**Effective roles:** (Effective roles:)
- Subject matter expert (doctor, lawyer, teacher) (Subject matter expert (doctor, lawyer, teacher))
- Creative roles (writer, designer, poet) (Creative roles (writer, designer, poet))
- Analytical roles (data analyst, consultant) (Analytical roles (data analyst, consultant))
- Communication styles (friendly tutor, formal advisor) (Communication styles (friendly tutor, formal advisor))

### 6. Contextual Prompting (Contextual Prompting)

Provide specific background information relevant to the task. (Task se related specific background information dein.)

**Example:** (Misal:)
```
Context: You're writing for a tech blog aimed at beginners who have never coded before.

Write a 200-word explanation of what an API is, using simple language and practical examples.
```

## Advanced Prompting Strategies (Advanced Prompting Strategies)

### Chain of Thought (CoT) Prompting (Chain of Thought (CoT) Prompting)

Encourage step-by-step reasoning for complex problems. (Complex masail ke liye step-by-step reasoning ko encourage karein.)

**Example:** (Misal:)
```
Solve this step by step:
If I was 6 when my sister was half my age, how old is my sister when I'm 40?

Let me think through this step by step:
```

**When to use:** (Kab use karein:)
- Math problems (Math ke masail)
- Logical reasoning (Logical reasoning)
- Complex analysis (Complex analysis)
- Multi-step processes (Multi-step processes)

**Best practices:** (Behtareen tareeqe:)
- Use "Let's think step by step" or similar phrases ( "Let's think step by step" ya iske jaisa use karein)
- Set temperature to 0 for consistent reasoning (Consistent reasoning ke liye temperature 0 set karein)
- Extract final answers separately from reasoning (Reasoning se alag final answers nikaalen)

### Self-Consistency (Self-Consistency)

Generate multiple reasoning paths and select the most common answer. (Kayi reasoning paths generate karein aur sabse aam jawab chunein.)

**Process:** (Process:)
1.  Ask the same question multiple times with different phrasings (Ek hi sawaal ko alag alag tareeqon se kayi baar poochhein)
2.  Compare the answers (Jawaabon ka muqabla karein)
3.  Choose the most frequently occurring result (Sabse zyada aane wale result ko chunein)

**Example:** (Misal:)
```
Question: If a store offers a 20% discount on a $50 item, what is the final price?

Generate 3 different reasoning paths for this question and select the most consistent answer.

Path 1: To find the final price, calculate the discount: 20% of $50 is 0.20 × 50 = $10. Subtract this from the original price: $50 - $10 = $40. The final price is $40.

Path 2: A 20% discount means paying 80% of the original price. So, 80% of $50 is 0.80 × 50 = $40. Therefore, the final price is $40.

Path 3: Compute the discount amount: 20% = 0.20, so 0.20 × $50 = $10 off. The original price is $50, so after the discount, it’s $50 - $10 = $40. The final price is $40.

Most common answer: $40
```

**Explanation of Concept:** (Concept ki Wazahath:)
Self-Consistency involves generating multiple answers to the same question using varied reasoning approaches to ensure reliability. By comparing the results, you select the most frequent or consistent outcome, reducing the chance of errors from a single flawed reasoning path. This method leverages the model's ability to approach the problem from different angles, increasing confidence in the final answer when all paths converge, as seen here with the consistent result of $40. (Self-Consistency ka matlab hai ke ek hi sawaal ke kayi jawab alag alag reasoning approaches use karke generate karna, taa'ke reliability yakeeni banai ja sake. Results ko compare karke, aap sabse zyada aam ya consistent outcome select karte hain, jisse ek hi flawed reasoning path se ghaltiyon ka khatra kam ho jata hai. Yeh method model ki problem ko alag alag angles se dekhne ki ability ko use karta hai, jisse final answer mein confidence badh jata hai jab saare paths ek saath mil jaate hain, jaisa ke yahan $40 ke consistent result mein dekha ja sakta hai.)

### Step-Back Prompting (Step-Back Prompting)

Ask a more general question first, then use that context for the specific question. (Pehle ek zyada general sawaal poochhein, phir us context ko khas sawaal ke liye use karein.)

**Example 1:** (Misal 1:)
```
First, what are the key principles of good user interface design?

[Get response]

Now, using those principles, redesign this mobile app's login screen: [description]
```

**Example 2:** (Misal 2:)
Question: How should I optimize the loading speed of my e-commerce website? (Sawaal: Main apni e-commerce website ki loading speed ko kaise optimize karoon?)
```
Step 1: First, what are the key factors that generally affect website loading speed? (Step 1: Pehle, woh key factors kya hain jo aam taur par website ki loading speed par asar andaz hote hain?)

Response: Key factors include: (Jawab: Key factors mein shaamil hain:)
- Server response time (hosting quality, server location) (Server response time (hosting quality, server location))
- Image and asset optimization (file size, compression) (Image aur asset optimization (file size, compression))
- Code efficiency (minifying CSS/JavaScript, reducing HTTP requests) (Code efficiency (minifying CSS/JavaScript, HTTP requests ko kam karna))
- Caching strategies (browser caching, CDNs) (Caching strategies (browser caching, CDNs))
- Third-party scripts (ads, analytics) (Third-party scripts (ads, analytics))

Step 2: Using these factors, provide specific recommendations to optimize the loading speed of an e-commerce website with heavy product images and multiple third-party plugins. (Step 2: In factors ko use karte hue, ek e-commerce website ki loading speed ko optimize karne ke liye specific recommendations dein jismein heavy product images aur kayi third-party plugins hain.)

Response: (Jawab:)
1.  **Server Optimization**: Choose a reliable hosting provider with servers close to your audience. Enable server-side caching (e.g., Redis or Varnish). (**Server Optimization**: Ek aasaan hosting provider chunein jiske servers aapke audience ke qareeb hon. Server-side caching enable karein (maslan, Redis ya Varnish).)
2.  **Image Optimization**: Compress product images using formats like WebP. Implement lazy loading to defer off-screen images. (**Image Optimization**: Product images ko WebP jaise formats mein compress karein. Lazy loading implement karein off-screen images ko defer karne ke liye.)
3.  **Code Efficiency**: Minify CSS and JavaScript files. Combine small files to reduce HTTP requests. (**Code Efficiency**: CSS aur JavaScript files ko minify karein. Small files ko combine karein HTTP requests ko kam karne ke liye.)
4.  **Caching**: Use a Content Delivery Network (CDN) like Cloudflare to cache static content globally. Set browser cache headers for repeat visitors. (**Caching**: Content Delivery Network (CDN) jaise Cloudflare ko use karein static content ko globally cache karne ke liye. Repeat visitors ke liye browser cache headers set karein.)
5.  **Third-Party Plugins**: Audit and remove unnecessary plugins. Asynchronously load scripts for analytics or ads to avoid blocking page rendering. (**Third-Party Plugins**: Gair zaroori plugins ko audit karein aur hatayen. Analytics ya ads ke liye scripts ko asynchronously load karein taa'ke page rendering ko block hone se bacha ja sake.)

```

**Explanation of Concept:** (Concept ki Wazahath:)
Step-Back Prompting involves first asking a broader, foundational question to establish key principles or context before tackling the specific task. This approach ensures the model grounds its response in general knowledge (e.g., factors affecting website speed) before applying it to the specific problem (e-commerce site optimization). By breaking the task into two steps, the model produces more informed and structured recommendations, reducing the risk of overlooking critical factors. (Step-Back Prompting ka matlab hai ke pehle ek bara, bunyadi sawaal poochhna taa'ke key principles ya context establish ho sake, isse pehle ke specific task ko hal kiya ja sake. Yeh approach is baat ko yakeeni banata hai ke model apne response ko general knowledge mein base kare (maslan, website speed ko asar andaz karne wale factors) isse pehle ke woh specific problem (e-commerce site optimization) par apply ho. Task ko do steps mein tod kar, model zyada informed aur structured recommendations produce karta hai, jisse critical factors ko nazar andaz karne ka khatra kam ho jata hai.)

### ReAct (Reasoning + Acting) (ReAct (Reasoning + Acting))

Combine reasoning with tool use or actions. (Reasoning ko tool use ya actions ke saath combine karein.)

**Example 1:** (Misal 1:)
```
I need to find out how many children the members of Metallica have in total. (Mujhe yeh pata karna hai ke Metallica ke members ke kul kitne bachche hain.)

Thought: I need to find information about each band member and their children. (Soch: Mujhe har band member aur unke bachchon ke baare mein information dhoondhni hai.)
Action: Search for "Metallica band members" (Action: "Metallica band members" search karein)
Observation: [results] (Observation: [results])
Thought: Now I need to search for each member individually... (Soch: Ab mujhe har member ko alag alag search karna hai...)
```

**Example 2:** (Misal 2:)
```
Question: What is the current population of Tokyo, and how does it compare to New York City? (Sawaal: Tokyo ki abhi ki population kya hai, aur yeh New York City se kaise compare hoti hai?)

Thought: I need to find the current population of Tokyo and New York City to compare them. I should start by searching for the latest population data for Tokyo. (Soch: Mujhe Tokyo aur New York City ki abhi ki population dhoondhni hai, taa'ke unhein compare kar sakun. Mujhe Tokyo ki latest population data search karke shuru karna chahiye.)

Action: web_search (Action: web_search)
<parameter name="query">current population of Tokyo 2025</parameter> ( <parameter name="query">Tokyo ki abhi ki population 2025</parameter>)

Observation: [Assume tool response: According to recent estimates, Tokyo's population in 2025 is approximately 37.4 million in the metropolitan area.] (Observation: [Assume tool response: Recent estimates ke mutabiq, 2025 mein Tokyo ki population metropolitan area mein taqreeban 37.4 million hai.])

Thought: Now I have Tokyo's population. Next, I need the population for New York City. (Soch: Ab mere paas Tokyo ki population hai. Agla, mujhe New York City ki population chahiye.)

Action: web_search (Action: web_search)
<parameter name="query">current population of New York City 2025</parameter> ( <parameter name="query">New York City ki abhi ki population 2025</parameter>)

Observation: [Assume tool response: New York City's metropolitan area population in 2025 is estimated at about 23.6 million.] (Observation: [Assume tool response: 2025 mein New York City ki metropolitan area ki population taqreeban 23.6 million estimate ki gayi hai.])

Thought: With both figures, I can compare them. Tokyo has a larger population than New York City by about 13.8 million people. (Soch: Dono figures ke saath, main unhein compare kar sakta hoon. Tokyo ki population New York City se taqreeban 13.8 million log zyada hai.)

Final Answer: Tokyo's population is approximately 37.4 million, compared to New York City's 23.6 million, making Tokyo significantly larger. (Final Answer: Tokyo ki population taqreeban 37.4 million hai, jabke New York City ki 23.6 million hai, jisse Tokyo kaafi bara hai.)

```

**Explanation of Concept:** (Concept ki Wazahath:)
ReAct (Reasoning + Acting) is a prompting strategy that interleaves reasoning steps (Thoughts) with actions (tool calls or external queries) to solve complex problems iteratively. Each cycle includes a Thought (planning the next step), an Action (executing a tool or search), and an Observation (processing the result). This loop continues until the question is resolved, allowing the model to dynamically gather information and refine its approach. It's particularly useful for tasks requiring real-time data or multi-step verification, as demonstrated by sequentially fetching and comparing population data. (ReAct (Reasoning + Acting) ek prompting strategy hai jo reasoning steps (Thoughts) ko actions (tool calls ya external queries) ke saath interleaves karti hai taa'ke complex masail ko iteratively solve kiya ja sake. Har cycle mein ek Thought (agla step plan karna), ek Action (ek tool ya search execute karna), aur ek Observation (result ko process karna) shaamil hota hai. Yeh loop tab tak chalta hai jab tak sawaal hal nahi ho jata, jisse model ko dynamically information jama karne aur apne approach ko refine karne ki ijazat milti hai. Yeh khaas taur par un tasks ke liye useful hai jin mein real-time data ya multi-step verification ki zaroorat hoti hai, jaisa ke population data ko sequentially fetch karne aur compare karne se zahir hota hai.)

### Tree of Thoughts (ToT) (Tree of Thoughts (ToT))

Explore multiple reasoning branches simultaneously for complex problems. (Complex masail ke liye kayi reasoning branches ko ek saath explore karein.)

**When to use:** (Kab use karein:)
- Creative problem solving (Creative problem solving)
- Strategic planning (Strategic planning)
- Complex decision-making (Complex decision-making)
- Tasks requiring exploration of alternatives (Aksar tasks jin mein alternatives explore karne ki zaroorat hoti hai)

**Example:** (Misal:)

Question: What is the best marketing strategy for launching a new eco-friendly clothing brand targeting young adults? (Sawaal: Young adults ko target karne wale ek naye eco-friendly clothing brand ko launch karne ke liye sabse behtareen marketing strategy kya hai?)

Task: Explore multiple strategic approaches, evaluate them, and select the best one. (Task: Kayi strategic approaches explore karein, unhein evaluate karein, aur sabse behtareen chunein.)

**Branch 1: Social Media Campaign** (Branch 1: Social Media Campaign)
Thought: Young adults are active on platforms like Instagram and TikTok. A campaign using influencers could build brand awareness. (Soch: Young adults Instagram aur TikTok jaise platforms par active hain. Influencers use karne wala ek campaign brand awareness bana sakta hai.)
Exploration: (Exploration:)
- Pros: High engagement, visually appealing for clothing, cost-effective with micro-influencers. (Pros: High engagement, kapron ke liye visually appealing, micro-influencers ke saath cost-effective.)
- Cons: Risk of inauthentic partnerships, oversaturation in influencer marketing. (Cons: Inauthentic partnerships ka khatra, influencer marketing mein oversaturation.)
Evaluation: Strong for visibility but needs unique content to stand out. Score: 8/10. (Evaluation: Dikhawe ke liye strong hai lekin alag content ki zaroorat hai. Score: 8/10.)

**Branch 2: Sustainable Pop-Up Events** (Branch 2: Sustainable Pop-Up Events)
Thought: Hosting pop-up shops at eco-conscious festivals or college campuses could create direct engagement. (Soch: Eco-conscious festivals ya college campuses par pop-up shops host karna direct engagement bana sakta hai.)
Exploration: (Exploration:)
- Pros: Hands-on experience with products, builds community, aligns with eco-friendly values. (Pros: Products ke saath hands-on experience, community banata hai, eco-friendly values ke saath align hota hai.)
- Cons: High logistical costs, limited geographic reach. (Cons: High logistical costs, limited geographic reach.)

Evaluation: Great for brand authenticity but resource-intensive. Score: 7/10. (Evaluation: Brand authenticity ke liye behtareen lekin resource-intensive. Score: 7/10.)

**Branch 3: Collaborative Partnerships** (Branch 3: Collaborative Partnerships)
Thought: Partnering with eco-friendly brands (e.g., sustainable accessories) could cross-promote to aligned audiences. (Soch: Eco-friendly brands (maslan, sustainable accessories) ke saath partner karna aligned audiences ko cross-promote kar sakta hai.)
Exploration: (Exploration:)
- Pros: Expands reach via partner networks, reinforces eco-mission. (Pros: Partner networks ke zariye reach badhti hai, eco-mission ko mazbooti milti hai.)
- Cons: Complex coordination, potential brand dilution. (Cons: Complex coordination, brand dilution ka imkaan.)
Evaluation: Effective for niche targeting but requires careful partner selection. Score: 7.5/10. (Evaluation: Niche targeting ke liye effective lekin careful partner selection ki zaroorat hai. Score: 7.5/10.)

**Synthesis**: Combine a social media campaign (Branch 1) with selective pop-up events (Branch 2) for maximum impact. Use partnerships (Branch 3) to amplify reach at events. (Synthesis: Social media campaign (Branch 1) ko selective pop-up events (Branch 2) ke saath combine karein maximum impact ke liye. Partnerships (Branch 3) ko use karein events par reach badhane ke liye.)

Final Strategy: Launch with a TikTok influencer campaign showcasing eco-friendly clothing, paired with pop-up shops at green festivals to engage young adults directly. Collaborate with a sustainable accessory brand to co-promote at events. (Final Strategy: TikTok influencer campaign ke saath launch karein jo eco-friendly clothing dikhayega, saath hi green festivals par pop-up shops bhi honge taa'ke young adults se direct engage kiya ja sake. Ek sustainable accessory brand ke saath collaborate karein events par co-promote karne ke liye.)

**Explanation of Concept:** (Concept ki Wazahath:)
Tree of Thoughts (ToT) involves generating multiple reasoning branches to explore different solutions to a problem, evaluating each, and synthesizing the best ideas into a final answer. Each branch represents a distinct approach, which is explored, assessed for pros and cons, and scored. This method is ideal for complex, open-ended tasks like strategic planning, as it encourages creative exploration and systematic comparison, as shown in the marketing strategy example above. (Tree of Thoughts (ToT) mein kayi reasoning branches generate karna shaamil hai taa'ke ek problem ke mukhtalif solutions explore kiye ja saken, har ek ko evaluate kiya jaa sake, aur sabse behtareen ideas ko ek final answer mein synthesize kiya ja sake. Har branch ek alag approach represent karta hai, jisko explore kiya jata hai, pros aur cons ke liye assess kiya jata hai, aur score kiya jata hai. Yeh method complex, open-ended tasks ke liye ideal hai jaise ke strategic planning, kyun ke yeh creative exploration aur systematic comparison ko encourage karta hai, jaisa ke upar marketing strategy ki misaal mein dikhaya gaya hai.)

## Best Practices for Effective Prompts (Effective Prompts Ke Liye Behtareen Tareeqe)

### 1. Be Specific and Clear (Khas Aur Saaf Raho)

**Bad:** (Bura:)
```
Write about dogs. (Kutton ke baare mein likho.)
```

**Good:** (Achha:)
```
Write a 300-word informative article about the health benefits of owning a dog, focusing on mental health, physical activity, and social connections. Use a friendly, accessible tone for general readers. (Kutton ki maalikiyat ke health benefits par 300-word ka informative article likho, mental health, physical activity, aur social connections par focus karte hue. Aam readers ke liye friendly, aasaan tone use karo.)
```

### 2. Use Action Verbs (Action Verbs Use Karein)

Be explicit about what you want the AI to do: (Aap jo AI se karwana chahte hain, uske baare mein clear raho:)
- Analyze, Compare, Create, Describe, Evaluate (Analyze, Compare, Create, Describe, Evaluate)
- Extract, Generate, List, Rank, Summarize (Extract, Generate, List, Rank, Summarize)
- Translate, Write, Explain, Classify (Translate, Write, Explain, Classify)

### 3. Provide Examples When Possible (Jab Mumkin Ho, Examples Dein)

Examples are the most powerful way to communicate your expectations. (Examples aapki expectations ko communicate karne ka sabse powerful tareeqa hain.)

### 4. Structure Your Prompts (Apne Prompts Ko Structure Dein)

Use clear formatting: (Clear formatting use karein:)
```
Task: [What you want done] (Task: [Aap jo karwana chahte hain])
Context: [Background information] (Context: [Background information])
Format: [How you want the output structured] (Format: [Aap output ko kaise structured chahte hain])
Example: [Sample of desired output] (Example: [Desired output ka sample])
```

### 5. Use Instructions Over Constraints (Constraints Ki Bajaye Instructions Use Karein)

**Better:** (Behtar:)
```
Write a professional email summarizing the key points from our meeting. (Ek professional email likho jo hamari meeting ke key points ko summarize kare.)
```

**Avoid:** (Avoid karein:)
```
Write an email but don't make it too long or too informal or too detailed. (Ek email likho lekin zyada lamba ya informal ya detailed na ho.)
```

### 6. Control Output Format (Output Format Ko Control Karein)

Specify exactly how you want the response structured: (Theek waise specify karein jaise aap response ko structured chahte hain:)
```
Return your answer as a JSON object with the following structure: (Apna jawab JSON object ki tarah return karein, is structure ke saath:)
{
  "main_idea": "string",
  "supporting_points": ["string", "string"],
  "confidence_level": "high/medium/low" (  "main_idea": "string",
  "supporting_points": ["string", "string"],
  "confidence_level": "high/medium/low")
}
```

### 7. Use Variables for Reusability (Reusability Ke Liye Variables Use Karein)

```
Role: You are a {expertise} expert (Role: Aap ek {expertise} expert hain)
Task: Analyze the {document_type} and provide recommendations for {target_audience} (Task: {Document_type} ko analyze karein aur {target_audience} ke liye recommendations dein)
Context: This is for a {industry} company with {company_size} employees (Context: Yeh ek {industry} company ke liye hai jismein {company_size} employees hain)
```

### 8. Iterate and Document (Iterate Karein Aur Document Karein)

- Keep track of what works and what doesn't (Jo kaam karta hai aur jo nahi karta, usko track karein)
- Document your successful prompts (Apne successful prompts ko document karein)
- Test variations to improve performance (Performance ko improve karne ke liye variations ko test karein)

## Common Pitfalls and How to Avoid Them (Aam Galtiyan Aur Unse Kaise Bachein)

### 1. Ambiguous Instructions (Gair-Wazeh Instructions)

**Problem:** Vague requests lead to unpredictable outputs (Masla: Vague requests se unpredictable outputs aate hain)
**Solution:** Be specific about what you want (Aap jo chahte hain uske baare mein specific raho)

### 2. Contradictory Instructions (Mukhalif Instructions)

**Problem:** Conflicting requirements confuse the model (Masla: Mukhalif requirements model ko confuse karti hain)
**Solution:** Review prompts for internal consistency (Internal consistency ke liye prompts ko review karein)

### 3. Too Many Constraints (Bahut Zyada Constraints)

**Problem:** Over-constraining limits model creativity (Masla: Zyada constraints model ki creativity ko limit karte hain)
**Solution:** Focus on positive instructions rather than long lists of don'ts (Don'ts ki lambi list ki bajaye positive instructions par focus karein)

### 4. Ignoring Token Limits (Token Limits Ko Ignore Karna)

**Problem:** Responses get cut off mid-sentence (Masla: Responses sentence ke beech mein hi cut ho jaate hain)
**Solution:** Set appropriate limits and structure accordingly (Appropriate limits set karein aur uske mutabiq structure dein)

### 5. Not Testing Variations (Variations Ko Test Na Karna)

**Problem:** Assuming first attempt is optimal (Masla: Pehli koshish ko optimal maan lena)
**Solution:** Test different phrasings, examples, and approaches (Mukhtalif phrasings, examples, aur approaches ko test karein)

## Hands-On Examples (Hands-On Examples)

### Example 1: Content Creation (Misal 1: Content Creation)

**Task:** Create a social media post (Task: Ek social media post banao)

**Basic prompt:** (Bunyadi prompt:)
```
Write a social media post about coffee. (Coffee ke baare mein ek social media post likho.)
```

**Improved prompt:** (Behtar prompt:)
```
Write an engaging Instagram post for a local coffee shop's new seasonal drink. (Ek local coffee shop ke naye seasonal drink ke liye ek engaging Instagram post likho.)

Context: Fall season launch of Pumpkin Spice Maple Latte (Context: Pumpkin Spice Maple Latte ki Fall season launch)
Audience: Coffee enthusiasts aged 25-40 (Audience: Coffee ke shauqeen 25-40 saal ki umer ke)
Tone: Warm, inviting, not overly promotional (Tone: Warm, inviting, zyada promotional nahi)
Format: (Format:)
- Main text (150 characters max) (Main text (150 characters max))
- 3-5 relevant hashtags (3-5 relevant hashtags)
- Call to action (Call to action)

Include sensory details about taste and aroma. (Taste aur aroma ke baare mein sensory details shaamil karein.)
```

### Example 2: Data Analysis (Misal 2: Data Analysis)

**Task:** Analyze customer feedback (Task: Customer feedback ko analyze karein)

**Basic prompt:** (Bunyadi prompt:)
```
What do customers think about our product? (Customers hamare product ke baare mein kya sochte hain?)
```

**Improved prompt:** (Behtar prompt:)
```
Analyze the following customer reviews and provide insights: (Neeche diye gaye customer reviews ko analyze karein aur insights dein:)

Reviews: [paste reviews here] (Reviews: [reviews yahan paste karein])

Please provide: (Please provide:)
1.  Overall sentiment breakdown (positive/negative/neutral percentages) (Overall sentiment breakdown (positive/negative/neutral percentages))
2.  Top 3 most mentioned positive aspects (Top 3 sabse zyada mention kiye gaye positive aspects)
3.  Top 3 most mentioned concerns or issues (Top 3 sabse zyada mention kiye gaye concerns ya issues)
4.  Specific recommendations for improvement (Improvement ke liye specific recommendations)
5.  Confidence level in your analysis (Apne analysis mein confidence level)

Format as a structured report with clear headings. (Ek structured report ki tarah format karein saaf headings ke saath.)
```

### Example 3: Code Generation (Misal 3: Code Generation)

**Task:** Create a function (Task: Ek function banao)

**Basic prompt:** (Bunyadi prompt:)
```
Write a function to sort a list. (Ek list ko sort karne ke liye ek function likho.)
```

**Improved prompt:** (Behtar prompt:)
```
Write a Python function that: (Ek Python function likho jo:)

Requirements: (Zarooriyat:)
- Sorts a list of dictionaries by a specified key (Dictionaries ki ek list ko ek specified key se sort kare)
- Handles missing keys gracefully (items without key go to end) (Missing keys ko graceful tareeqe se handle kare (key ke bina items ko end mein le jaein))
- Supports both ascending and descending order (Ascending aur descending order dono ko support kare)
- Includes proper error handling (Proper error handling shaamil kare)
- Has clear documentation (Clear documentation ho)

Example usage: (Example use:)
data = [{"name": "Alice", "age": 30}, {"name": "Bob", "age": 25}] (data = [{"name": "Alice", "age": 30}, {"name": "Bob", "age": 25}])
result = sort_by_key(data, "age", descending=False) (result = sort_by_key(data, "age", descending=False))

Please include: (Please shaamil karein:)
- Function definition with type hints (Function definition type hints ke saath)
- Docstring with parameters and return value (Docstring parameters aur return value ke saath)
- Example usage (Example use)
- Brief explanation of the approach (Approach ki mukhtasar wazahath)
```

## Testing and Iteration (Testing Aur Iteration)

### 1. Create a Testing Framework (Ek Testing Framework Banao)

A testing framework is a documented, organized system for recording and analyzing how different prompts perform when interacting with an AI model. It involves creating a standardized way to: (Ek testing framework ek documented, organized system hai jo AI model ke saath interact karte waqt mukhtalif prompts kaise perform karte hain, usko record aur analyze karta hai. Ismein ek standardized tareeqa banana shaamil hai jismein:)

- Record prompt variations, their goals, and settings (e.g., model used, temperature). (Prompt variations, unke goals, aur settings (maslan, model use kiya gaya, temperature) ko record karna.)
- Test these prompts to assess the quality of the AI's outputs. (In prompts ko test karna taa'ke AI ke outputs ki quality ka andaza lagaya ja sake.)
- Evaluate results based on specific criteria (e.g., accuracy, relevance, style). (Specific criteria (maslan, accuracy, relevance, style) par base karte hue results ko evaluate karna.)
- Iterate by refining prompts based on insights from the tests. (Tests se mili hui insights ki base par prompts ko refine karke iterate karna.)

The framework ensures that prompt engineering is not a haphazard process but a methodical one, allowing users to identify what works, what doesn’t, and how to improve prompts over time. (Framework yeh yakeeni banata hai ke prompt engineering ek haphazard process nahi hai, balki ek methodical process hai, jo users ko yeh identify karne deta hai ke kya kaam karta hai, kya nahi karta hai, aur waqt ke saath prompts ko kaise improve kiya jaye.)

Document your prompts systematically: (Apne prompts ko systematic tareeqe se document karein:)

| Prompt Version (Prompt Ka Version) | Goal (Maqsad) | Model (Model) | Temperature (Temperature) | Output Quality (Output Quality) | Notes (Notes) |
| ---------------------------------- | ------------- | ------------- | ------------- | --------------------------- | ------------ |
| v1.0 (v1.0)                         | Generate blog post (Blog post generate karein) | GPT-4 (GPT-4) | 0.7 (0.7)     | Good (Achha)               | Too formal (Zyada formal) |
| v1.1 (v1.1)                         | Generate blog post (Blog post generate karein) | GPT-4 (GPT-4) | 0.7 (0.7)     | Better (Behtar)              | Added tone guidance (Tone guidance add kiya) |

### 2. A/B Test Different Approaches (Mukhtalif Approaches Ka A/B Test Karein)

A/B testing in prompt engineering involves creating and trying out multiple versions of a prompt (e.g., different wordings, structures, examples, or settings like temperature) to see which version yields the most accurate, relevant, or high-quality output from the AI. It’s a systematic way to experiment and optimize prompts by comparing their performance side by side. (Prompt engineering mein A/B testing ka matlab hai ek prompt ke kayi versions (maslan, alag alfaaz, structures, examples, ya settings jaise temperature) banana aur try karna, taa'ke yeh dekha ja sake ke kaunsa version AI se sabse zyada accurate, relevant, ya high-quality output deta hai. Yeh prompts ki performance ko side by side compare karke experiment aur optimize karne ka ek systematic tareeqa hai.)

Try variations: (Variations try karein:)
- Different example sets (Mukhtalif example sets)
- Various instruction phrasings (Mukhtalif instruction phrasings)
- Different temperature settings (Mukhtalif temperature settings)
- Alternative output formats (Alternative output formats)

### 3. Evaluate Results (Results Ko Evaluate Karein)

Consider: (Gaur karein:)
- **Accuracy**: Does it answer correctly? (Kya yeh sahi jawab deta hai?)
- **Relevance**: Is it on-topic? (Kya yeh on-topic hai?)
- **Completeness**: Does it cover everything needed? (Kya yeh har zaroori cheez ko cover karta hai?)
- **Style**: Does it match the desired tone? (Kya yeh desired tone se match karta hai?)
- **Format**: Is it structured as requested? (Kya yeh request ke mutabiq structured hai?)

### 4. Common Evaluation Metrics (Aam Evaluation Metrics)

- **Consistency**: Same prompt, similar outputs (Consistency: Ek hi prompt, similar outputs)
- **Following instructions**: Adherence to specific requirements (Instructions follow karna: Specific requirements ko follow karna)
- **Creativity** (when desired): Novel and interesting responses (Creativity (jab chahein): Nayab aur dilchasp responses)
- **Factual accuracy**: Correctness of information (Factual accuracy: Information ki durustagi)

## Advanced Tips for 2025 (2025 Ke Liye Advanced Tips)

### 1. Leverage Structured Outputs (Structured Outputs Use Karein)

Use JSON, XML, or other structured formats for complex data: (Complex data ke liye JSON, XML, ya dusre structured formats use karein:)
```
Return analysis as JSON: (Analysis ko JSON ki tarah return karein:)
{
  "summary": "brief overview",
  "key_insights": ["insight1", "insight2"],
  "recommendations": [
    {
      "action": "specific action",
      "priority": "high/medium/low",
      "timeline": "timeframe"
    }
  ]
}
```

### 2. Context Management (Context Management)

For long conversations: (Lambe conversations ke liye:)
- Summarize previous context (Pichhle context ko summarize karein)
- Use system messages effectively (System messages ko effective tareeqe se use karein)
- Break complex tasks into smaller parts (Complex tasks ko chhote hisson mein toren)

### 3. Multi-Modal Prompting (Multi-Modal Prompting)

When working with models that support images: (Un models ke saath kaam karte waqt jo images ko support karte hain:)
- Be explicit about what to look for in images (Images mein kya dekhna hai, uske baare mein clear rahein)
- Combine text and visual instructions (Text aur visual instructions ko combine karein)
- Use images as examples or context (Images ko examples ya context ke taur par use karein)

### 4. Prompt Chaining (Prompt Chaining)

Break complex tasks into steps: (Complex tasks ko steps mein toren:)
```
Step 1: Research the topic (Step 1: Topic par research karein)
Step 2: Create an outline based on research (Step 2: Research ke base par ek outline banao)
Step 3: Write the full content based on outline (Step 3: Outline ke base par mukammal content likho)
```

## Resources and Next Steps (Resources aur Agle Qadam)

### Tools and Platforms (Tools aur Platforms)
- **OpenAI Playground**: Test prompts with GPT models (**OpenAI Playground**: GPT models ke saath prompts test karein)
- **Anthropic Console**: Experiment with Claude (**Anthropic Console**: Claude ke saath experiment karein)
- **Google AI Studio**: Try Gemini models (**Google AI Studio**: Gemini models try karein)
- **Prompt optimization tools**: Available from various providers (**Prompt optimization tools**: Kayi providers se available hain)

### Learning Resources (Seekhne ke Resources)
- Model documentation and guides (Model documentation aur guides)
- Community forums and Discord servers (Community forums aur Discord servers)
- GitHub repositories with prompt examples (Prompt examples ke saath GitHub repositories)
- Academic papers on prompt engineering techniques (Prompt engineering techniques par academic papers)

### Practice Projects (Practice Projects)
1.  **Personal Assistant**: Create prompts for scheduling, email drafting (**Personal Assistant**: Scheduling, email drafting ke liye prompts banao)
2.  **Content Creation**: Develop templates for different types of writing (**Content Creation**: Mukhtalif qism ki writing ke liye templates develop karein)
3.  **Data Analysis**: Build prompts for interpreting datasets (**Data Analysis**: Datasets ko interpret karne ke liye prompts banayein)
4.  **Code Review**: Create prompts for code analysis and improvement (**Code Review**: Code analysis aur improvement ke liye prompts banao)

### Building a Prompt Library (Ek Prompt Library Banana)
- Create templates for common tasks (Aam tasks ke liye templates banao)
- Document what works for different models (Document karein ke different models ke liye kya kaam karta hai)
- Share and learn from other practitioners (Dusre practitioners se share karein aur seekhein)
- Keep updating as models improve (Models improve hone ke saath update karte rahein)

## Mixture-of-Experts (MoE) and Prompt Engineering (Mixture-of-Experts (MoE) aur Prompt Engineering)

Mixture-of-Experts (MoE) is a machine learning architecture designed to improve the efficiency and scalability of large models, particularly in the context of Large Language Models (LLMs). It draws from the concept of dividing complex tasks among specialized "experts" in a system, allowing the model to activate only a subset of its parameters for a given input rather than using the entire model every time. This sparse activation leads to computational savings while maintaining or even enhancing performance. (Mixture-of-Experts (MoE) ek machine learning architecture hai jo large models ki efficiency aur scalability ko improve karne ke liye design ki gayi hai, khaas taur par Large Language Models (LLMs) ke context mein. Yeh complex tasks ko ek system mein specialized "experts" mein divide karne ke concept se bani hai, jisse model ko ek diye gaye input ke liye sirf uske parameters ka ek subset activate karne ki ijazat milti hai, har baar poore model ko use karne ki bajaye. Yeh sparse activation computational savings mein madad karta hai, saath hi performance ko maintain rakhta hai ya badhata hai.)

![](./moe.webp)

#### MoE Implementation Status in Frontier Models (Frontier Models Mein MoE Implementation Ka Status)
Below is an table summarizing the Mixture-of-Experts (MoE) implementation status based on available information up to August 2025. (Neeche August 2025 tak ki available information ke base par Mixture-of-Experts (MoE) implementation status ki ek table hai.)

| **LLM**                | **Developer**         | **MoE Implementation** | **Details**                                                                 |
| ------------------------ | ----------------------- | ------------------------ | ----------------------------------------------------------------------------- |
| **GPT-5**              | OpenAI               | Yes (Speculated)       | Likely uses MoE with dynamic routing for reasoning levels. Estimated ~2T total parameters. No official confirmation, but performance (e.g., 74.9% SWE-bench) suggests sparse MoE-like design. (Haan (Speculated) |
| **Grok 4**             | xAI                  | Yes (Confirmed)        | Utilizes MoE with multi-agent architecture. ~500B total parameters, sparse activation. Strong performance on ARC-AGI (16.2% with Thinking Mode). Expert count not disclosed. (Grok 4 | xAI | Haan (Tasdeeq Shuda) | MoE ko multi-agent architecture ke saath use karta hai. ~500B total parameters, sparse activation. ARC-AGI par achha perform karta hai (16.2% with Thinking Mode). Expert count zahir nahi kiya gaya.) |
| **Gemini 2.5 Pro**     | Google               | Yes (Confirmed)        | Confirmed MoE with advanced reasoning capabilities. Details on sparsity and expert count not specified, but designed for efficient scaling. (Gemini 2.5 Pro | Google | Haan (Tasdeeq Shuda) | MoE ko advanced reasoning capabilities ke saath tasdeeq kiya gaya hai. Sparsity aur expert count ke details specified nahi hain, lekin efficient scaling ke liye design kiya gaya hai.) |
| **Claude 4**           | Anthropic            | Unknown                | No confirmed details on Claude 4. Based on Claude 3.5 Sonnet, no MoE implementation is confirmed. Estimated ~400B parameters, likely dense architecture. (Claude 4 | Anthropic | Maloom Nahi | Claude 4 par koi tasdeeq shuda details nahi hain. Claude 3.5 Sonnet par base kiya gaya hai, MoE implementation ki tasdeeq nahi hui hai. Taqreeban ~400B parameters, shayad dense architecture.) |
| **DeepSeek-V3**        | DeepSeek             | Yes (Confirmed)        | MoE model with 671B total parameters, 37B active per token, using DeepSeekMoE architecture with Multi-Head Latent Attention (MLA). Highly efficient, trained on 14.8T tokens for ~$5.6M. (DeepSeek-V3 | DeepSeek | Haan (Tasdeeq Shuda) | MoE model 671B total parameters ke saath, 37B active per token, DeepSeekMoE architecture with Multi-Head Latent Attention (MLA) use karta hai. Highly efficient, $5.6M ke liye 14.8T tokens par train kiya gaya.) |

### Notes: (Notes:)
- **GPT-5**: MoE is speculated due to its dynamic routing and massive scale (~2T parameters), suggesting a sparse architecture. No official OpenAI confirmation. (GPT-5: MoE ki speculation iske dynamic routing aur massive scale (~2T parameters) ki wajah se hai, jo ek sparse architecture ka ishara hai. OpenAI ki taraf se koi official tasdeeq nahi.)
- **Grok 4**: Confirmed MoE with multi-agent design for specialized task handling, enhancing efficiency through sparse activation. (Grok 4: Specialized task handling ke liye multi-agent design ke saath MoE ki tasdeeq, sparse activation ke through efficiency badhata hai.)
- **Gemini 2.5 Pro**: Confirmed MoE, optimized for scalability, though specific expert counts are undisclosed. (Gemini 2.5 Pro: MoE ki tasdeeq, scalability ke liye optimized, lekin specific expert counts zahir nahi.)
- **Claude 4**: No explicit data on Claude 4. Assuming similarity to Claude 3.5 Sonnet, it likely uses a dense transformer without MoE, pending new evidence. (Claude 4: Claude 4 par koi explicit data nahi. Claude 3.5 Sonnet se similarity assume karte hue, yeh shayad MoE ke bina ek dense transformer use karta hai, jab tak koi naya suboot na mile.)
- **DeepSeek-V3**: Explicitly uses MoE with 671B total parameters, activating only 37B per token via DeepSeekMoE and MLA, achieving cost-effective training and inference. Outperforms many open-source models on benchmarks like MMLU and SWE-bench. (DeepSeek-V3: Explicitly MoE use karta hai 671B total parameters ke saath, sirf 37B per token DeepSeekMoE aur MLA ke zariye activate karta hai, cost-effective training aur inference hasil karta hai. MMLU aur SWE-bench jaise benchmarks par kayi open-source models se behtar perform karta hai.)

#### Key Components of MoE: (MoE ke Ahem Components:)
1.  **Experts**: These are specialized sub-networks (often feed-forward neural networks) within the model, each trained to handle specific types of data or tasks. For example, one expert might specialize in mathematical reasoning, another in creative writing, and so on. In advanced LLMs, there can be dozens or hundreds of experts (e.g., Mixtral 8x7B has 8 experts per layer). (Experts: Yeh specialized sub-networks hain (aksar feed-forward neural networks) model ke andar, har ek ko khaas qism ke data ya tasks ko handle karne ke liye train kiya jata hai. Maslan, ek expert mathematical reasoning mein, ek creative writing mein, aur is tarah se mahir ho sakta hai. Advanced LLMs mein, darjanon ya saikron experts ho sakte hain (maslan, Mixtral 8x7B mein har layer mein 8 experts hote hain).)

2.  **Gating Network (or Router)**: This is a lightweight mechanism (typically a simple neural network) that evaluates the input and decides which experts to route the data to. It assigns weights or probabilities to experts, selecting the top-k (e.g., top 2 out of 8) most relevant ones. The output is a weighted combination of the selected experts' responses. The gating is learned during training and can be dynamic, adapting to the input. (Gating Network (ya Router): Yeh ek lightweight mechanism hai (aam taur par ek simple neural network) jo input ko evaluate karta hai aur decide karta hai ke data ko kin experts ko route karna hai. Yeh experts ko weights ya probabilities assign karta hai, top-k (maslan, 8 mein se top 2) sabse relevant waalon ko select karta hai. Output selected experts ke responses ka ek weighted combination hota hai. Gating training ke dauran seekha jata hai aur dynamic ho sakta hai, input ke mutabiq adapt hota hai.)

3.  **Sparse Activation**: Unlike dense models (e.g., GPT-3 or Llama) where all parameters are activated for every token, MoE activates only a fraction (e.g., 10-20%) of the parameters per input. This makes MoE models "conditionally compute" – they scale to trillions of parameters but run as efficiently as smaller dense models during inference. (Sparse Activation: Dense models (maslan, GPT-3 ya Llama) ke bar-aks jahan har token ke liye saare parameters activate hote hain, MoE sirf input ke liye parameters ka ek fraction (maslan, 10-20%) activate karta hai. Yeh MoE models ko "conditionally compute" banata hai – woh trillions of parameters tak scale hote hain lekin inference ke dauran smaller dense models jitni efficiency se run hote hain.)

#### How MoE Works in LLMs: (LLMs Mein MoE Kaise Kaam Karta Hai:)
- **Training**: During pre-training, the model learns to route inputs to appropriate experts via auxiliary losses (e.g., load balancing to prevent any single expert from being overused). This is often done on massive datasets to ensure experts specialize without overlapping too much. (Training: Pre-training ke dauran, model auxiliary losses ke zariye inputs ko appropriate experts tak route karna seekhta hai (maslan, load balancing kisi ek expert ko zyada use hone se rokne ke liye). Yeh aksar massive datasets par kiya jata hai taa'ke experts zyada overlap kiye baghair specialize hon.)
- **Inference**: For a prompt, the gating network processes the input tokens layer by layer, routing them to experts. This parallelism allows for faster training and inference on hardware like GPUs/TPUs, as unused experts can be skipped. (Inference: Ek prompt ke liye, gating network input tokens ko layer by layer process karta hai, unhein experts tak route karta hai. Yeh parallelism GPUs/TPUs jaise hardware par faster training aur inference ki ijazat deta hai, kyun ke unused experts ko skip kiya ja sakta hai.)
- **Benefits**: (Fawaid:)
  - **Efficiency**: Models like Grok-1 (314B parameters but activates ~25% per token) or Mixtral achieve high performance with lower compute costs compared to dense models of similar effective size. (Efficiency: Grok-1 jaise models (314B parameters lekin taqreeban 25% per token activate karta hai) ya Mixtral, similar effective size ke dense models ke muqable mein kam compute costs ke saath high performance hasil karte hain.)
  - **Scalability**: Enables "expert scaling" where adding more experts increases capacity without proportional compute growth. (Scalability: "Expert scaling" ko enable karta hai jahan zyada experts add karne se proportional compute growth ke baghair capacity badh jati hai.)
  - **Specialization**: Experts can capture diverse knowledge, potentially leading to better handling of niche tasks. (Specialization: Experts diverse knowledge ko capture kar sakte hain, jo niche tasks ko behtar tareeqe se handle karne ka imkaan deta hai.)
- **Drawbacks**: (Nuqsanat:)
  - **Routing Instability**: The gating can sometimes fail to balance load, leading to inefficiencies or biases. (Routing Instability: Gating kabhi kabhi load ko balance karne mein fail ho sakta hai, jisse inefficiencies ya biases aa sakte hain.)
  - **Memory Overhead**: Storing many experts requires more memory, though sparsity mitigates runtime costs. (Memory Overhead: Kayi experts ko store karne ke liye zyada memory ki zaroorat hoti hai, agarche sparsity runtime costs ko kam karti hai.)
  - **Interpretability Challenges**: It's harder to understand why a specific expert was chosen. (Interpretability Challenges: Yeh samajhna mushkil hai ke kyun ek specific expert ko chuna gaya.)

MoE has become prevalent in advanced LLMs since around 2023, with models like Mistral's Mixtral, Google's Switch Transformers, and xAI's Grok-1 adopting it. **By 2025, most frontier models (e.g., those from OpenAI, Google, Anthropic, and xAI) incorporate MoE variants for better parameter efficiency in the race toward AGI-scale systems.** (MoE 2023 se advanced LLMs mein aam ho gaya hai, Mistral ke Mixtral, Google ke Switch Transformers, aur xAI ke Grok-1 jaise models isey adopt kar rahe hain. **2025 tak, zyada tar frontier models (maslan, OpenAI, Google, Anthropic, aur xAI se) MoE variants ko incorporate karte hain better parameter efficiency ke liye AGI-scale systems ki race mein.**)

### How Does MoE Change Prompt Engineering? (MoE, Prompt Engineering Ko Kaise Badalta Hai?)

Prompt engineering – the art of crafting inputs to elicit optimal responses from LLMs – traditionally focuses on clarity, structure, role-playing, chain-of-thought (CoT), and few-shot examples to guide dense models. MoE introduces nuances because of its modular, expert-based design, shifting the focus toward "expert elicitation" and robustness to routing dynamics. While core principles remain, MoE can make prompts more effective (or unpredictable) depending on how they activate the underlying experts. Here's how it impacts the practice: (Prompt engineering – inputs banane ka hunar taa'ke LLMs se optimal responses hasil kiye ja saken – aam taur par clarity, structure, role-playing, chain-of-thought (CoT), aur few-shot examples par focus karta hai dense models ko guide karne ke liye. MoE apne modular, expert-based design ki wajah se nuances introduce karta hai, "expert elicitation" aur routing dynamics ke liye robustness par focus shift karte hue. Jabke core principles wahi rehte hain, MoE prompts ko zyada effective (ya unpredictable) bana sakta hai, is par depend karte hue ke woh underlying experts ko kaise activate karte hain. Yahan yeh hai ke yeh practice ko kaise asar andaz karta hai:)

#### 1. **Need for Expert-Aware Prompting**: (**Expert-Aware Prompting Ki Zaroorat**)
   - In MoE models, the gating mechanism interprets the input to select experts. Vague or overly broad prompts might route to generic experts, leading to mediocre outputs, while targeted prompts can "awaken" specialized ones. (MoE models mein, gating mechanism input ko interpret karta hai experts select karne ke liye. Vague ya zyada broad prompts generic experts ko route kar sakte hain, jisse mediocre outputs aate hain, jabke targeted prompts specialized waalon ko "awaken" kar sakte hain.)
   - **Change**: Engineers must design prompts to signal specific domains. For instance, starting with "As a math expert..." might route to numerical specialists, improving accuracy on equations. This is akin to "role-playing" but more potent due to built-in specialization
(  **Tabdeeli**: Engineers ko specific domains ko signal karne ke liye prompts design karne chahiye. Maslan, "As a math expert..." se shuru karne se numerical specialists ko route kiya ja sakta hai, equations par accuracy improve hoti hai. Yeh "role-playing" ki tarah hai lekin built-in specialization ki wajah se zyada powerful hai.)
   - **Example**: In a dense model, a simple "Solve 2x + 3 = 7" works fine. In MoE, prefixing with "Using algebraic expertise:" could ensure routing to a math-focused expert, reducing errors from misrouting. ( **Misal**: Ek dense model mein, simple "Solve 2x + 3 = 7" achha kaam karta hai. MoE mein, "Using algebraic expertise:" se shuru karne se math-focused expert ko route kiya ja sakta hai, jisse misrouting se ghaltiyan kam hoti hain.)

#### 2. **Enhanced Chain-of-Thought (CoT) and Multi-Step Reasoning**: (**Enhanced Chain-of-Thought (CoT) aur Multi-Step Reasoning**)
   - MoE's experts can handle sub-tasks modularly, so prompts that break down problems (e.g., "Step 1: Analyze facts with historical expert. Step 2: Predict with forecasting expert.") leverage routing for better decomposition. (MoE ke experts sub-tasks ko modular tareeqe se handle kar sakte hain, is liye prompts jo masail ko todte hain (maslan, "Step 1: Facts ko historical expert ke saath analyze karo. Step 2: Forecasting expert ke saath predict karo.") behtar decomposition ke liye routing ko leverage karte hain.)
   - **Change**: Prompts become more "orchestrated," explicitly invoking expert-like steps. This can amplify CoT effectiveness, as different experts process intermediate steps. Studies show MoE models excel in long-context reasoning when prompts guide routing progressively. ( **Tabdeeli**: Prompts zyada "orchestrated" ho jaate hain, explicitly expert-like steps ko invoke karte hain. Yeh CoT effectiveness ko badha sakta hai, kyun ke mukhtalif experts intermediate steps ko process karte hain. Studies dikhate hain ke MoE models long-context reasoning mein achha perform karte hain jab prompts routing ko progressively guide karte hain.)
   - **Tip**: Use iterative prompting (e.g., via API calls) to refine outputs, as initial routing might not be perfect – re-prompt with feedback to re-route. ( **Tip**: Outputs ko refine karne ke liye iterative prompting (maslan, API calls ke zariye) use karein, kyun ke shuru mein routing perfect nahi ho sakta – feedback ke saath phir se prompt karein taa'ke re-route kiya ja sake.)

#### 3. **Handling Sparsity and Variability**: (**Sparsity aur Variability Ko Handle Karna**)
   - Outputs can vary more across runs due to stochastic routing (if top-k selection has randomness), making deterministic prompting harder. (Outputs stochastic routing ki wajah se runs mein zyada vary kar sakte hain (agar top-k selection mein randomness hai), jisse deterministic prompting mushkil ho jata hai.)
   - **Change**: Emphasize consistency techniques like temperature=0 (for greedy decoding) or repeated sampling to average expert activations. Also, test prompts across multiple runs to identify routing-sensitive ones. In production, this might require "prompt ensembles" where multiple variants are tried to hit the right experts. ( **Tabdeeli**: Consistency techniques par zor dein jaise temperature=0 (greedy decoding ke liye) ya repeated sampling expert activations ko average karne ke liye. Prompts ko kayi runs mein test karein taa'ke routing-sensitive waalon ko identify kiya ja sake. Production mein, iske liye "prompt ensembles" ki zaroorat ho sakti hai jahan right experts ko hit karne ke liye kayi variants try kiye jaate hain.)

#### 4. **Efficiency in Prompt Length and Complexity**: (**Prompt Length aur Complexity Mein Efficiency**)
   - Shorter, focused prompts can efficiently activate few experts, reducing latency – a boon for real-time apps. (Mukhtasar, focused prompts kam experts ko efficiently activate kar sakte hain, jisse latency kam hoti hai – real-time apps ke liye ek fayda.)
   - **Change**: MoE encourages concise, intent-clear prompts over verbose ones. However, for creative or open-ended tasks, adding domain hints (e.g., "In the style of a sci-fi expert") can unlock diverse expert combinations without bloating the input. ( **Tabdeeli**: MoE concise, intent-clear prompts ko verbose waalon par encourage karta hai. Lekin, creative ya open-ended tasks ke liye, domain hints add karne se (maslan, "In the style of a sci-fi expert") diverse expert combinations unlock ho sakte hain bina input ko bloating ke.)
   - **Few-Shot Learning**: Examples in prompts help "train" the router on-the-fly, making MoE more adaptable to custom tasks than dense models, but they must align with expert domains to avoid dilution. ( **Few-Shot Learning**: Prompts mein examples router ko on-the-fly "train" karne mein madad karte hain, jisse MoE custom tasks ke liye dense models se zyada adaptable ho jata hai, lekin unhein expert domains ke saath align hona chahiye taa'ke dilution se bacha ja sake.)

#### 5. **Broader Implications and Best Practices**: (**Zyada Bare Implikations Aur Behtareen Tareeqe**)
   - **Positive Shifts**: MoE reduces the need for heavy fine-tuning; prompt engineering can "fine-tune" via routing. It's great for multilingual or multimodal LLMs, where prompts specify modalities to route correctly. ( **Positive Shifts**: MoE heavy fine-tuning ki zaroorat ko kam karta hai; prompt engineering routing ke zariye "fine-tune" kar sakta hai. Yeh multilingual ya multimodal LLMs ke liye behtareen hai, jahan prompts modalities ko specify karte hain taa'ke sahi tareeqe se route kiya ja sake.)
   - **Challenges**: Black-box routing means trial-and-error is key – use A/B testing or logging to analyze which prompts activate desired behaviors. Ethically, be aware of potential biases if experts specialize unevenly (e.g., cultural experts). ( **Challenges**: Black-box routing ka matlab hai ke trial-and-error key hai – A/B testing ya logging ko use karein taa'ke yeh analyze kiya ja sake ke kaunse prompts desired behaviors ko activate karte hain. Ethically, potential biases se waqif rahein agar experts unevenly specialize karte hain (maslan, cultural experts).)
   - **Evolving Landscape (as of 2025)**: With models like advanced Grok versions or Llama 3 MoE variants, tools like prompt optimizers (e.g., DSPy or Guidance) are adapting to simulate routing. Research suggests MoE amplifies prompt sensitivity, so hybrid approaches (combining with RAG for external knowledge) are rising. ( **Evolving Landscape (2025 tak)**: Advanced Grok versions ya Llama 3 MoE variants jaise models ke saath, prompt optimizers (maslan, DSPy ya Guidance) jaise tools routing ko simulate karne ke liye adapt ho rahe hain. Research se pata chalta hai ke MoE prompt sensitivity ko amplify karta hai, is liye hybrid approaches (RAG ke saath external knowledge ko combine karna) badh rahe hain.)

## Small wording changes can steer which experts wake up (Chhote alfaaz ki tabdeeli se yeh pata chalta hai ke kaunse experts jaagte hain)

Because a router chooses experts *based on your tokens*, small wording changes can steer which experts wake up. That means prompt craft can influence which specialization you tap. (Kyun ke ek router *aapke tokens par base karke* experts ko chunta hai, chhote alfaaz ki tabdeeli se yeh pata chalta hai ke kaunse experts jaagte hain. Iska matlab hai ke prompt craft is baat par asar andaz ho sakta hai ke aap kis specialization ko tap karte hain.)

## Do more of this (Yeh Zyada Karein)

1.  **Front-load domain signals.** Put the clearest task + domain cues in the first few lines to help the router lock onto the right experts early. ( **Domain signals ko front-load karein.** Sabse clear task + domain cues ko pehli chand lines mein rakhein taa'ke router sahi experts par shuru mein hi lock ho jaye.)

    *   “Role: Financial analyst. Task: 10-K variance analysis. Output: tabular summary + bullet risks.” ( “Role: Financial analyst. Task: 10-K variance analysis. Output: tabular summary + bullet risks.”)
2.  **Use unambiguous, domain-specific vocabulary.** The router keys off tokens; plain, on-topic terms beat clever phrasing or euphemisms. ( **Unambiguous, domain-specific vocabulary use karein.** Router tokens par key karta hai; aasaan, on-topic terms clever phrasing ya euphemisms se behtar hain.)
3.  **Separate mixed tasks.** If you combine coding, legal, and marketing in one shot, the router may oscillate experts. Break it into steps or run sequential prompts. ( **Mixed tasks ko alag karein.** Agar aap ek hi shot mein coding, legal, aur marketing ko combine karte hain, to router experts ko oscillate kar sakta hai. Isko steps mein toren ya sequential prompts run karein.)
4.  **Match examples to the task.** Few-shot exemplars should be in the *same domain, format, and language* as your goal—this strongly reinforces the intended experts. ( **Examples ko task se match karein.** Few-shot exemplars aapke goal ke *same domain, format, aur language* mein hone chahiye—yeh intended experts ko mazbooti se reinforce karta hai.)
5.  **Be explicit about language and style.** Start with: “Language: Urdu. Style: concise, technical.” Multilingual MoE models often have language-specialized experts. ( **Language aur style ke baare mein explicit raho.** Is se shuru karein: “Language: Urdu. Style: concise, technical.” Multilingual MoE models mein aksar language-specialized experts hote hain.)
6.  **Stabilize when you need consistency.** Lower temperature/top-p reduces token drift, which indirectly reduces expert churn across the generation. ( **Jab consistency ki zaroorat ho, to stabilize karein.** Lower temperature/top-p token drift ko kam karta hai, jo indirectly generation mein expert churn ko kam karta hai.)
7.  **Keep retrieval context clean.** In RAG, put a short task summary *before* the docs, and keep the docs on-topic; noisy context can misroute tokens. ( **Retrieval context ko saaf rakhein.** RAG mein, docs se *pehlay* ek short task summary rakhein, aur docs ko on-topic rakhein; noisy context tokens ko misroute kar sakta hai.)

## Do less of this (Yeh Kam Karein)

*   **Cute indirection (“you know what I mean”)**—it weakens routing signals. ( **Cute indirection (“aap samajh rahe hain na”)**—yeh routing signals ko kamzor karta hai.)
*   **Overlong preambles** that bury the true task. MoE routes per token, but early tokens set the scene. ( **Zyada lambe preambles** jo asli task ko chupa dete hain. MoE per token route karta hai, lekin shuru ke tokens scene set karte hain.)
*   **Mashing multiple formats** (e.g., code + poetry + SQL) in one go—split it. ( **Multiple formats ko mash karna** (maslan, code + poetry + SQL) ek saath—isko alag karein.)

## A routing-friendly prompt skeleton (Ek routing-friendly prompt skeleton)

```
System/Intro: (System/Intro:)
  Role: <domain persona> (Role: <domain persona>)
  Task: <crisp objective> (Task: <saaf maqsad>)
  Audience: <who/level> (Audience: <kon/level>)
  Language: <one language only> (Language: <sirf ek language>)
  Output: <format + constraints> (Output: <format + constraints>)

Instructions: (Instructions:)
  1) <step> (1) <step>)
  2) <step> (2) <step>)
  3) <step> (3) <step>)

Examples (optional, tightly matched): (Examples (optional, tightly matched):)
  <short in-domain example(s)> ( <in-domain example(s)>)

Context (if any, trimmed to essentials): (Context (agar koi hai, to zaroori cheezon tak mehdood karein):)
  <RAG snippets or data> ( <RAG snippets ya data>)

Now solve the task. (Ab task solve karein.)
```

## Troubleshooting with MoE models (MoE Models ke saath Troubleshooting)

*   **Inconsistent answers across runs?** Add sharper domain anchors at the top; reduce temperature; include one very short, in-domain example. ( **Runs mein inconsistent answers?** Upar sharper domain anchors add karein; temperature kam karein; ek bahut hi mukhtasar, in-domain example shaamil karein.)
*   **It “misses” the skill you want (e.g., math vs. writing)?** Use explicit skill tags (“Task type: quantitative proof/derivation”) and show the target format in a tiny exemplar. ( **Woh skill “miss” karta hai jo aap chahte hain (maslan, math vs. writing)?** Explicit skill tags use karein (“Task type: quantitative proof/derivation”) aur target format ko ek chhote se exemplar mein dikhayen.)
*   **Mixed-topic responses?** Split the request; or ask for a plan first, then execute each step in a follow-up. ( **Mixed-topic responses?** Request ko split karein; ya pehle ek plan maangen, phir har step ko follow-up mein execute karein.)

**Bottom line:** MoE doesn’t change the *foundation* of prompt engineering, but it **raises the leverage of clear, early, domain-specific signals** because they literally decide which specialists inside the model wake up for your tokens. ( **Aakhri baat:** MoE prompt engineering ki *foundation* ko nahi badalta, lekin yeh **clear, shuru ke, domain-specific signals ki leverage badhata hai** kyun ke woh literally decide karte hain ke model ke andar kaunse specialists aapke tokens ke liye jaagte hain.)

## Conclusion (Ikhtitaam)

Prompt engineering is both an art and a science. It requires understanding how AI models work, clear communication skills, and systematic experimentation. The key to success is: (Prompt engineering ek art bhi hai aur science bhi. Ismein yeh samajhna zaroori hai ke AI models kaise kaam karte hain, clear communication skills, aur systematic experimentation. Kamiyabi ki kunji yeh hai:)

1.  **Start simple** and add complexity gradually ( **Aasaan se shuru karein** aur gradually complexity add karein)
2.  **Be specific** about what you want ( **Khas raho** ke aap kya chahte hain)
3.  **Provide examples** whenever possible ( **Jab mumkin ho, examples dein**)
4.  **Test and iterate** to improve results ( **Results ko improve karne ke liye test aur iterate karein**)
5.  **Document your successes** for future reference ( **Apni kamiyabiyon ko future reference ke liye document karein**)

As AI models continue to evolve, prompt engineering techniques will also advance. Stay curious, keep experimenting, and remember that the best prompt is one that consistently gives you the results you need. (Jaisa ke AI models evolve hote hain, prompt engineering techniques bhi aage badhti rahengi. Curious rahein, experiment karte rahein, aur yaad rakhein ke sabse behtareen prompt woh hai jo consistently aapko woh results deta hai jo aapko chahiye.)

The future of AI interaction lies in clear, effective communication—and prompt engineering is your toolkit for making that communication as powerful as possible. (AI interaction ka future clear, effective communication mein hai—aur prompt engineering woh toolkit hai jo is communication ko jitna mumkin ho sake powerful banata hai.)

## The 6-Part Prompting Framework (The 6-Part Prompting Framework)

Now take your prompting to next level by following this [The 6-Part Prompting Framework](https://github.com/panaversity/learn-low-code-agentic-ai/blob/main/00_prompt_engineering/six_part_prompting_framework.md) (Ab is [The 6-Part Prompting Framework](https://github.com/panaversity/learn-low-code-agentic-ai/blob/main/00_prompt_engineering/six_part_prompting_framework.md) ko follow karke apne prompting ko agle level par le jayen)

---
