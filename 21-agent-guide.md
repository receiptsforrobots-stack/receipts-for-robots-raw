# 21 - How to build and run your first AI agent (guide, no rating)

Video: https://youtu.be/xGoslnBEbhU

Not a test. The agent was tested OFFLINE with a scripted fake model (test_offline.py); it was NOT run against the live API. Try it on a throwaway folder first.

## agent.py
```python
"""A tiny AI agent: reads a notes folder, writes summary.md.

Setup:  pip install anthropic
        ant auth login          (or set ANTHROPIC_API_KEY)
Run:    python agent.py
"""
from pathlib import Path

import anthropic

MODEL = "claude-opus-5-5"
MAX_STEPS = 15                       # guardrail: hard limit on loop turns
WORKDIR = (Path(__file__).parent / "notes").resolve()   # guardrail: the only folder it may touch

SYSTEM = "You are a careful assistant. Use the tools to do the task, then say what you did in one or two sentences."
TASK = ("Read every file in the notes folder. Write summary.md with one line per file "
        "and a final list called 'Action items'. Do not change any other file.")

TOOLS = [
    {"name": "list_files", "description": "List the files in the notes folder.",
     "input_schema": {"type": "object", "properties": {}, "additionalProperties": False}},
    {"name": "read_file", "description": "Read one text file from the notes folder.",
     "input_schema": {"type": "object", "properties": {"name": {"type": "string"}},
                      "required": ["name"], "additionalProperties": False}},
    {"name": "write_file", "description": "Write summary.md in the notes folder.",
     "input_schema": {"type": "object", "properties": {"name": {"type": "string"}, "content": {"type": "string"}},
                      "required": ["name", "content"], "additionalProperties": False}},
]


def safe_path(name: str) -> Path:
    p = (WORKDIR / name).resolve()
    if p.parent != WORKDIR:
        raise ValueError("that path is outside the notes folder")
    return p


def run_tool(name: str, args: dict) -> str:
    if name == "list_files":
        return "\n".join(sorted(f.name for f in WORKDIR.iterdir() if f.is_file()))
    if name == "read_file":
        return safe_path(args["name"]).read_text(encoding="utf-8")[:20000]
    if name == "write_file":
        if args["name"] != "summary.md":      # guardrail: it may only write one file
            raise ValueError("only summary.md may be written")
        safe_path(args["name"]).write_text(args["content"], encoding="utf-8")
        return "saved summary.md"
    raise ValueError(f"unknown tool {name}")


def run_agent(client, task: str = TASK) -> str:
    messages = [{"role": "user", "content": task}]
    for step in range(1, MAX_STEPS + 1):
        resp = client.messages.create(model=MODEL, max_tokens=4096, system=SYSTEM,
                                      tools=TOOLS, messages=messages)
        messages.append({"role": "assistant", "content": resp.content})
        if resp.stop_reason == "refusal":
            return "stopped: the model declined this request"
        if resp.stop_reason != "tool_use":          # no tool wanted: the agent is done
            return "".join(b.text for b in resp.content if b.type == "text")
        results = []
        for block in resp.content:
            if block.type != "tool_use":
                continue
            print(f"step {step}: {block.name}({block.input})")    # guardrail: a log you can read
            try:
                out, is_error = run_tool(block.name, block.input), False
            except Exception as e:                  # errors go back to the model, not a crash
                out, is_error = str(e), True
            results.append({"type": "tool_result", "tool_use_id": block.id, "content": out, "is_error": is_error})
        messages.append({"role": "user", "content": results})
    return "stopped: reached the step limit"


if __name__ == "__main__":
    print(run_agent(anthropic.Anthropic()))

```n
## test_offline.py
```python
"""Offline test of agent.py with a scripted fake client (no API call, no cost)."""
import types, sys
sys.path.insert(0, __import__("pathlib").Path(__file__).parent.as_posix())
import agent

def tu(i, tool, **inp): return types.SimpleNamespace(type="tool_use", id=i, name=tool, input=inp)
def tx(t): return types.SimpleNamespace(type="text", text=t)
def R(stop, *blocks): return types.SimpleNamespace(stop_reason=stop, content=list(blocks))

script = [
    R("tool_use", tu("1", "list_files")),
    R("tool_use", tu("2", "read_file", name="trip.txt"), tu("3", "read_file", name="../agent.py")),   # 2nd must error
    R("tool_use", tu("4", "write_file", name="other.txt", content="x")),                              # must error
    R("tool_use", tu("5", "write_file", name="summary.md", content="- trip.txt: Porto trip\n\nAction items\n- book train")),
    R("end_turn", tx("Wrote summary.md.")),
]
class Fake:
    def __init__(s): s.calls = 0; s.messages = s
    def create(s, **kw):
        r = script[s.calls]; s.calls += 1; s.last = kw["messages"]; return r
f = Fake()
print(agent.run_agent(f))
errs = [m["content"] for m in f.last if m["role"] == "user" and isinstance(m["content"], list)]
flat = [x for c in errs for x in c]
assert sum(1 for x in flat if x["is_error"]) == 2, flat
assert (agent.WORKDIR / "summary.md").exists()
assert not (agent.WORKDIR / "other.txt").exists()
# step limit
class Loop(Fake):
    def create(s, **kw): return R("tool_use", tu("9", "list_files"))
assert agent.run_agent(Loop()) == "stopped: reached the step limit"
# refusal
class Ref(Fake):
    def create(s, **kw): return R("refusal")
assert "declined" in agent.run_agent(Ref())
print("ALL OFFLINE TESTS PASSED")
(agent.WORKDIR / "summary.md").unlink()


```n

## notes/book-ideas.txt
```nIdeas for the reading club: a short history of maps, a cookbook from the 1950s, a novel set in Lisbon. Vote next week.

```n

## notes/monday-meeting.txt
```nMonday meeting. We agreed the launch moves to March. Sam will send the new schedule by Friday. Budget is unchanged. Ask legal about the privacy text.

```n

## notes/trip.txt
```nTrip to Porto in May. Book the train by April 10. Check passport date. Need a rain jacket.

```n
