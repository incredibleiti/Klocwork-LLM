# Building a Klocwork triage and fix agent: a hands-on POC

Dec 14, 2026 · @Iti

Static analysis tools like Klocwork are very good at finding issues in embedded C code. The hard part comes after the scan: someone has to read every finding, decide which ones are real, fix them and document the rest for the auditors.

This post walks through a small proof of concept (POC) that hands that routine work to an AI agent while engineers keep every safety decision. It covers the target architecture for an ECU team, the difference between an LLM and an agent, and a working agent loop in about 150 lines of Python.

## The problem: the work around the scan

In a safety-critical ECU project, such as a battery management controller rated ASIL C, every code change is scanned. The cost is not the scan itself but the three jobs that follow it:

- **Volume:** a full scan can return hundreds of findings, and someone must read each one before any fix starts.
- **Noise:** many findings are false positives or repeats of issues a human already reviewed.
- **Evidence:** MISRA C:2012 deviations and the traceability that ASPICE and ISO 26262 audits ask for are often written by hand.

None of these jobs needs a new analysis tool. They need someone, or something, to do the reading, sorting and drafting, so that engineers can spend their time on decisions.

## LLM or agent: what is the difference?

An LLM such as Claude is the reasoning part: text goes in, text comes out. It cannot open a file, run Klocwork or compile code by itself.

An agent is an LLM plus tools plus a loop, and you build it yourself:

1. Your script sends the LLM a task and a list of tools it may use, such as "read file", "run scan" and "build".
2. The LLM answers either "I am done" or "please run this tool with this input".
3. Your script runs the tool, with any safety checks you choose, and sends the result back.
4. Repeat until the task is done.

The LLM decides the next step; your code does the work and sets the limits. That split is what makes agents usable in a safety-critical toolchain.

## The target architecture

&#91;embedded content: target architecture · orchestrator, five agents, human gates\]

Every agent works only through the shared tools, and only the human approvals can let a code fix or a MISRA deviation through. The POC below starts small: one agent that does the triage, fix and verify jobs.

## Building the POC: the KW Fix Agent

The POC is one agent that combines three of the five roles: triage, fix and verify. To keep it shareable, it runs on a toy battery management file with two planted bugs, an out-of-bounds loop and an uninitialized variable, and uses the free cppcheck analyzer in place of Klocwork. Moving to Klocwork changes one command.

### The tools

The agent gets four tools. Claude sees only a name, a description and the input format:

```python
TOOLS = [
    {"name": "read_file",  "description": "Read a source file from the project.", ...},
    {"name": "write_file", "description": "Replace a source file. A human must approve every write.", ...},
    {"name": "run_scan",   "description": "Run the static analysis scan and return the findings.", ...},
    {"name": "build",      "description": "Compile the project and return the compiler output.", ...},
]
```

### The rules

The system prompt tells the agent how to behave:

```text
You fix static-analysis findings in safety-critical embedded C code.
- Read the code before changing it. Make the smallest change that fixes the finding.
- After every change, run build and run_scan to verify.
- If a finding is a false positive or needs a design decision, do not change code; explain why.
```

### The loop

This loop is what turns the LLM into an agent:

```python
for step in range(1, MAX_STEPS + 1):
    response = client.messages.create(
        model="claude-opus-5-5", max_tokens=16000,
        system=SYSTEM, tools=TOOLS, messages=messages,
    )
    messages.append({"role": "assistant", "content": response.content})

    if response.stop_reason == "end_turn":
        break  # Claude is done

    results = []
    for block in response.content:
        if block.type == "tool_use":
            output, is_error = execute_tool(block.name, block.input)
            results.append({"type": "tool_result", "tool_use_id": block.id,
                            "content": output, "is_error": is_error})
    messages.append({"role": "user", "content": results})
```

### What a run looks like

The script never tells the agent in which order to work. Given the rules above, a run follows this pattern:

1. The agent runs the scan and reads the findings.
2. It reads the source file around each finding.
3. It proposes a fix. The script shows the diff and waits for an engineer to type `y` or `n`.
4. It rebuilds and rescans to confirm the finding is gone and nothing new appeared.
5. It ends with a summary of each finding, the change and the verification result.

If the engineer rejects a change, the agent is told so and must explain or propose something else.

## Guardrails for safety-critical code

In an ASIL-rated project, the question is not whether the agent is clever but whether it is controlled. The POC builds five controls into the code, not into the prompt:

| Guardrail | How the POC does it |
| --- | --- |
| Human approval | `write_file` shows a diff and writes nothing until an engineer approves it |
| Least privilege | The agent can only touch files inside the project folder, and has no tool to merge or change checker settings |
| Deterministic checks | The compiler and the analyzer judge every fix, not the model's own opinion |
| Step limit | The loop stops after 20 rounds, whatever happens |
| Errors reported, not hidden | A failed tool returns an error to the agent instead of crashing the run |

The analyzer also stays what it was. Klocwork remains the qualified tool under ISO 26262-8; the agent operates it and is not part of it.

## From POC to a real Klocwork pipeline

The step from toy project to real pipeline is mostly plumbing:

1. Point the scan tool at the Klocwork incremental scan and the build tool at the real build.
2. Add a tool that reads issue details from the Klocwork REST API.
3. Split the single agent into the five roles, each with its own rules and its own small set of tools.
4. Run it only on code you are allowed to send, through the company-approved access to the model.

### Measure before you trust it

The best test data already exists: findings that engineers have triaged by hand in Klocwork. Run the agent on the same findings and compare its verdicts with theirs.

One kind of disagreement matters more than the rest: a real defect that the agent calls a false positive. In safety-critical code that is the dangerous error, so track it separately from the overall agreement rate.

## Closing thoughts

Klocwork still finds the issues. The agent takes over the work around them: scanning, sorting, fixing, re-verifying and drafting the paperwork. Engineers keep every decision that needs human judgment and safety accountability.

The technology part turned out to be the small part: a loop, a few tools and clear rules. The real work is in the guardrails and in measuring the agent against decisions your engineers have already made. If you work on embedded software, start with a toy project like this one, then try it on findings your team has already triaged.
