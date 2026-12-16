# Arango Reference Architectures

Reference architectures that show how to connect Arango to AI and cloud platforms. Each one is a self-contained HTML page in its own folder.

## Architectures

| Folder | Architecture | Summary |
| --- | --- | --- |
| [`aws_agentcore_arango/`](aws_agentcore_arango/) | [AgentCore + Arango.ai](https://htmlpreview.github.io/?https://github.com/arango-solutions-org/reference-architecture/blob/main/aws_agentcore_arango/refarch--aws-agentcore-arango.html) | Connect an Amazon Bedrock AgentCore agent to Arango.ai and the Arango MCP server, with Arango running on AWS, so agents give grounded, cited answers from an Arango knowledge graph. |
| [`nvidia_kumo_arango/`](nvidia_kumo_arango/) | [Kumo Relational + cuGraph + Arango](https://htmlpreview.github.io/?https://github.com/arango-solutions-org/reference-architecture/blob/main/nvidia_kumo_arango/refarch--nvidia-kumo-arango.html) | Run NVIDIA Kumo Relational and cuGraph against a named Arango graph: graph context from AQL lifts predictions, results are written back onto the documents, and the connector runs in-process on the Arango Platform (BYOC) or against a Kumo NIM on GPU nodes. |

## Viewing a page

The pages are standalone HTML files with no build step. GitHub shows HTML as source code rather than rendering it, so to read one:

```sh
git clone https://github.com/arango-solutions-org/reference-architecture.git
open reference-architecture/aws_agentcore_arango/refarch--aws-agentcore-arango.html
```

On Linux use `xdg-open`, or open the file in any browser.

## Adding an architecture

1. Create a folder named `<platform>_<topic>/`, for example `gcp_vertex_arango/`.
2. Put the page in it as `refarch--<platform>-<topic>.html`.
3. Add a row to the table above.

## Before you commit

Don't commit secrets, credentials, or links to non-public environments (for example internal demo or pilot hosts). Run a secret scanner such as [gitleaks](https://github.com/gitleaks/gitleaks) before committing:

```sh
gitleaks git --pre-commit --staged
```
