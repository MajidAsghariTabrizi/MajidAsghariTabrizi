# The agent found two checkout rules. Only one runs.

I’m **Majid Asghari Tabrizi**, founder of Quantiviq. I build AI systems around decisions you can inspect, from the code an agent reads to what it does when a request fails.

[Try the checkout puzzle](#which-rule-runs) · [Run the model router](https://github.com/MajidAsghariTabrizi/free-best-router#quick-start-60-seconds) · [Explore Quantiviq](https://quantiviq.xyz/profile)

## Which rule runs?

You’re about to change checkout. Search finds two files that define `canOrder`. The call site uses a different name, `permitted`. Which definition should the agent read before it edits anything?

<details>
<summary><strong>Follow the call and reveal the answer</strong></summary>

The call reaches **`shop/policy.js`** through a re-export. The other definition shares its name but sits outside the import path.

[Call site](https://github.com/MajidAsghariTabrizi/dsh-workbench-context/blob/main/examples/checkout/app/checkout.js#L4) → [Re-export](https://github.com/MajidAsghariTabrizi/dsh-workbench-context/blob/main/examples/checkout/shop/index.js#L1) → [Live rule](https://github.com/MajidAsghariTabrizi/dsh-workbench-context/blob/main/examples/checkout/shop/policy.js#L1). The [checkout test](https://github.com/MajidAsghariTabrizi/dsh-workbench-context/blob/main/examples/checkout/test/checkout.test.js#L9-L11) checks what happens to an unpaid cart.

</details>

**DSH Workbench Context** picks the definition, caller, re-export, and test that fit the budget. **Bandpass** makes a different context decision: which memories and sources still hold up when they disagree? [Try the checkout demo](https://quantiviq.xyz/work/dsh-workbench-context) · [Get the Workbench code](https://github.com/MajidAsghariTabrizi/dsh-workbench-context) · [Compile a context capsule in Bandpass](https://majidasgharitabrizi.github.io/bandpass/)

## What if the model hits a rate limit?

**Free Best Router** gives your app one OpenAI-compatible endpoint. It discovers free-tier models, tracks route health, and tries another eligible model when an upstream rate-limits the request. You can see which model actually answered in the response headers. [Run it locally](https://github.com/MajidAsghariTabrizi/free-best-router#quick-start-60-seconds) · [Read the v0.2.0 release](https://github.com/MajidAsghariTabrizi/free-best-router/releases/tag/v0.2.0)

## What if the agent process dies?

In **Credence’s** demo, you can kill a running mission and watch a fresh process pick up from the saved state. The same runtime keeps a record of what the agent believed and the evidence that changed its mind. [Run the kill-and-resume demo](https://github.com/MajidAsghariTabrizi/credence#kill-the-agent-the-mission-continues)

<details>
<summary><strong>More work on verification and recovery</strong></summary>

- **Universal Engineering Agent** is a runnable reference kit for planning, checking, and recovering engineering work. [Explore the reference kit](https://github.com/MajidAsghariTabrizi/universal-engineering-agent)
- **The Gambler** reports what happened when the lab put execution costs back into its simulated trades: none of the evaluated signals cleared the cost hurdle. [Read the findings](https://github.com/MajidAsghariTabrizi/the-gambler-trading-lab/blob/master/docs/research/ATLAS.md)
- **Phoenix** explores how financial infrastructure can verify state and gate transactions. [See the architecture](https://github.com/MajidAsghariTabrizi/anti-gravity-phoenix-v4#system-overview)

</details>

I share the work and the decisions behind it at Quantiviq. [Portfolio](https://quantiviq.xyz/profile) · [LinkedIn](https://www.linkedin.com/in/majid-asghari/) · [Email](mailto:majid@quantiviq.xyz)
