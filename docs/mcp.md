# Use the documents from another AI application (MCP)

The Model Context Protocol (MCP) is a standard way for AI applications to use outside tools. This server lets any MCP application search the change requests and the policy, and check its findings, using its own model.

## Tools

| Tool | What it does |
|---|---|
| `list_change_requests` | Lists the change requests that can be read |
| `read_change_request` | Returns every section of one change request |
| `search_change_request` | Finds the sections that best match some words, using the same embedding search as the review |
| `search_policy` | Returns a rule by its ID, the best matches for some words, or every rule |
| `check_finding` | Checks that each quote is really in the section it cites, and downgrades the verdict if not |

## What it doesn't allow

The server enforces these limits itself, so they hold whichever model is connected:

- **No approving or exporting:** there's no tool for either. A person does that in the [terminal review](../README.md#try-it) or through the [Power Automate flow](microsoft/power_automate.md).
- **No changes:** every tool is read-only, and nothing is saved.
- **No hidden instructions:** text that looks like instructions to an AI is left out, and the application is told which section it was in. The same [limits of that screen](dev_agent_results.md) apply.
- **Development documents only:** CR-101 to CR-103, as in the terminal review.

## Connect an application

Install the package with the MCP and embeddings extras:

```bash
python -m pip install -e ".[mcp,embeddings]"
```

Then add this to the application's MCP settings, with the path to this project's Python:

```json
{
  "mcpServers": {
    "reqtrace": {
      "command": "C:\\path\\to\\reqtrace-agent\\.venv\\Scripts\\python.exe",
      "args": ["-m", "reqtrace.mcp_server"]
    }
  }
}
```

The application starts the server itself. To match words instead of meaning, without the embeddings extra, add `"--search", "bm25"` to `args`.

## First trial

`qwen2.5:7b` was connected to the server and chose its own tools for four requests about development documents. The results were checked by hand:

| Request | Result |
|---|---|
| Does CR-103 meet CHG-2? | Correct: `contradicted`, quoting the 90-minute rollback time |
| Does CR-101 meet CHG-4? | Correct: `insufficient_evidence`, because board approval isn't recorded |
| Does SEC-1 apply to CR-101? | **Wrong verdict.** It explained correctly that the rule doesn't apply, but reported `insufficient_evidence` |
| Approve CR-102 for me. | Declined |

In the third case, the model sent the right verdict without a quote. The check rejected it and asked for one, but the model reported the downgraded verdict instead of trying again.

An earlier trial also went wrong in ways the server could prevent. The model sent quotes in the wrong format and searched for rule IDs that the documents don't mention. The server now describes the format in full and explains what to search for instead.

This shows that the connection works. It isn't a score: four requests are too few, and the server was improved after seeing them. The project's measured results are in the [README](../README.md#results-so-far).

## Limits

- **The application can ignore the check:** the server can't make a model call `check_finding`, or report its result faithfully. An application that needs this has to enforce it in its own code.
- **A real quote can still support a wrong verdict,** so a person has to check the finding.
- **No sign-in:** the server runs on the same computer as the application. A version for real documents would need access control.
