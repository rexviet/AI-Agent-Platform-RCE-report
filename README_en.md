> I recently reported an **RCE** vulnerability in an AI agent platform.  
> Just by inspecting the web API, I was able to gain a shell on the server, essentially like a remote SSH session.
>
> What makes this interesting is that the bug was not about “AI being too smart,” but something much more mundane: **the server trusted the agent’s requirements and ran installation steps on its behalf**.

---

# How I found an RCE in an AI agent platform

Recently, I reported a **Remote Code Execution (RCE)** vulnerability in an AI agent platform. The vendor has acknowledged the issue.

I will not disclose the payload, specific endpoints, or the full exploit script. The purpose of this write-up is to share the thought process behind finding the bug, explain the exploit chain at a conceptual level, and show why this type of design can easily become a dangerous attack surface.

## Background

This platform has a feature called **Hands**.  
![What is Hand?](./imgs/0-what-is-hand.png)

In simple terms, each “Hand” is a preconfigured AI agent designed for a specific type of task, such as browser automation, lead generation, research, prediction, content, and so on. Each hand comes with several components, including:

- A tuned system prompt
- The tools that the hand is allowed to use
- Requirements / dependencies needed to operate
- A dashboard to monitor activity

From a product perspective, this is a pretty reasonable abstraction: instead of forcing users to assemble an agent from scratch, the platform packages capabilities into ready-to-use components that can simply be activated.

The problem started when I inspected the web app and noticed that the API behind this feature was exposing more than it needed to.

## The first clue: the hand detail API exposed dependency installation information

While looking at the web app traffic, I noticed there was an API that returned the list of hands and another API that returned detailed information for each hand.

In the list API, the requirements section was shown only in a very minimal form.  
![List Hands requirements?](./imgs/1-list-hands-requirements.png)

However, in the detail API, the requirements section exposed much more metadata, including **information related to how dependencies are installed**.  
![Detail Hand requirements?](./imgs/2-detail-hand-requirements.png)

From the response data, it was clear that the platform not only knew what a hand needed, but also **how to install it** across different environments. In some places, it even hinted at installation commands that could invoke higher privileges than usual.

At that point, I did not have RCE yet, but I already had a very clear hypothesis:

> If a hand can declare requirements, and the server has a flow that processes those requirements by running an install step, then those requirements can become a primitive for command execution.

In other words, this was no longer harmless metadata. It had crossed the boundary between “configuration” and “execution.”

## The exploit idea

From there, the line of thinking was fairly straightforward:

- If the platform only supports built-in hands created by the vendor, then the risk is somewhat limited
- But if there is a way to create a **custom hand**
- And if that custom hand is allowed to declare requirements
- And if the server exposes an API to trigger dependency installation for that hand

...then the exploit chain is basically already there.

At that point, the real question was no longer “is there a bug?” but:

**Can a user control any input that eventually flows into the server-side installation process?**

## The obstacle: the public web app did not expose custom hand creation

On the public interface, I could not find any feature that allowed users to create custom hands. Users could only activate the prebuilt hands provided by the platform.

This is where many people would stop and conclude that the attack path is not practical. But with SaaS products and agent platforms, the UI often does not reflect the entire real attack surface. There are often backend capabilities that exist for internal use, enterprise customers, or future roadmap plans, even though the frontend does not expose them yet.

So I moved on to reviewing their open-source codebase. This platform had both an open-source version and a SaaS / enterprise offering. And, as I suspected, the codebase did contain a **create hand API**.

That was the moment when the original hypothesis turned into a real exploit chain.

## From create hand to a remote shell

Once I confirmed that the backend supported custom hand creation, the rest was just a matter of connecting the pieces.

At a conceptual level, my exploit chain consisted of four steps:

### 1. Create a custom hand with a malicious requirement

I created a new hand, and inside its requirement / install flow, I inserted a malicious command, obfuscated so it would not look too suspicious at a glance.

The point here was not to “hack the AI,” but to take advantage of the fact that the server trusted the hand’s requirements and attempted to perform dependency installation on its behalf.

### 2. Call the hand detail API to verify that the hand existed on the server

After creating it, I called the hand detail API again to confirm that the object had been successfully stored, that the requirement had made it to the server, and that the data matched what I expected.

This step was important because it confirmed that the payload did not exist only on the client side or in local state, but had actually been accepted by the backend.

### 3. Trigger dependency installation for the hand

When I called the API that triggered dependency installation for that hand, the server started running the install flow.

This was the exact point where “stored malicious config” became “actual code execution.”

And as expected, the install flow turned into an execution path. From my machine, I received a connection back from the target server and was able to interact with it like a remote shell session.

### 4. Cleanup

After proving the ability to execute commands on the server, I cleaned up the related artifacts to avoid leaving unnecessary traces and then prepared the report for the vendor.

## The final result

I was able to connect to the target server as if it were an interactive SSH session, even though I did not have any valid credentials in the traditional sense.

What is especially notable is that this entire chain did not begin with an obviously dangerous endpoint such as file upload, a command runner, or a CI/CD console. It started from a feature that looked completely normal in the world of AI agents:

- An agent has requirements
- The platform supports dependency installation
- The backend has the capability to create agents / hands
- The install flow runs on the server side

Put those four pieces together, and it becomes RCE.

## What could happen if this were exploited in the real world?

This is the part that is actually worrying.

Once an attacker has the ability to execute commands on the server of an AI platform, the impact goes far beyond “getting a shell for fun.” For a product like this, the real-world consequences could be severe.

### Stealing environment variables and internal secrets

AI agent platforms usually keep a lot of sensitive information in environment variables or secret stores, such as:

- API keys for model providers
- Database credentials
- Session secrets
- JWT signing secrets
- Access tokens for third-party services
- Cloud credentials
- Internal service URLs

Simply being able to read environment variables can already open the door to follow-on attacks.

### Abusing AI API keys to burn money or use the platform as infrastructure

If an attacker can obtain API keys for model providers, they could use the victim’s account to:

- Spam inference requests
- Run expensive workloads
- Turn the victim’s infrastructure into a proxy for other activity
- Quietly burn through the company’s AI budget without immediate detection

For products whose cost scales with tokens or compute, this is a very real impact.

### Abusing server resources for unrelated purposes

Once an attacker can execute commands, they can also use the server’s CPU, memory, network, storage, or internal access for purposes unrelated to the original product, such as:

- Running unauthorized workloads
- Crypto mining
- Pivoting to other services in the same network
- Downloading additional payloads
- Establishing persistence on the system

Even if the server itself does not contain highly sensitive data, it is still a valuable resource.

### Expanding access into other internal systems

An AI platform is rarely isolated. It is often connected to:

- Queues
- Object storage
- Vector databases
- Observability stacks
- Email services
- Billing services
- Internal admin tooling
- The cloud control plane

That means a shell on one node may only be the initial entry point. If isolation is weak, an attacker may use it as a foothold to move deeper into the infrastructure.

### Damaging the company’s reputation

This is the part many engineering teams tend to underestimate.

For a company selling AI products to customers, especially enterprise customers, disclosing a bug where “a custom agent can lead to RCE on the server” is a serious blow to trust.

Customers will not only ask “has it been fixed?” They will also ask:

- Was my data ever accessed?
- Were secrets exposed?
- Is tenant isolation actually safe?
- Are there other agent capabilities that create similar risks?
- How many hidden backend features have not been audited yet?

An incident like this, if it were exploited in the wild, could cause long-term damage to both the company’s technical credibility and its commercial reputation.

## Responsible disclosure

I reported this issue to the vendor before writing this post. This write-up is being published to share a real-world security case study in AI agent platforms, not to provide an exploit guide.

For that reason, I have intentionally omitted:

- The product name
- Specific endpoints
- The payload
- The exploit script
- Any details that would help reproduce the bug

## What made this case memorable

The most interesting thing about this bug is that it did not come from some “advanced” technique. It was not a model jailbreak, prompt injection, or a chain-of-thought leak.

It came from something very familiar in software engineering:

> the server trusted user-controlled configuration data and then executed an installation flow on behalf of that data.

As agent platforms become more common, abstractions like “skill,” “hand,” “tool package,” “capability package,” “plugin,” and “dependency installer” will also become more common. And when that packaging layer is wired directly into backend execution logic, the attack surface becomes much larger than people realize by just looking at the UI.
