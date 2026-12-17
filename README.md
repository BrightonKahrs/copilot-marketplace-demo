# Copilot Marketplace Demo

INT-047: A GitHub-hosted demo catalog for GitHub Copilot CLI, with source layouts that can be converted into individual Microsoft 365 app packages for Copilot Cowork.

| Plugin | Skills | Public MCP endpoints | Demo prompt |
| --- | --- | --- | --- |
| `azure-architecture` | Azure architecture sketch, Azure resilience review | Microsoft Learn | Sketch a synthetic Azure Container Apps service with a private database. Show the request and identity flow, then review a zone outage. |
| `microsoft-learn-guide` | Microsoft Learn plan | Microsoft Learn | Give me a 30-minute introduction to managed identities with a no-deployment exercise. |
| `public-repo-explorer` | Public repository tour | DeepWiki, Microsoft Learn | Tour `Azure-Samples/azure-search-openai-demo` and cross-check one Azure AI Search claim against Microsoft Learn. |

## One catalog, two installation paths

```mermaid
flowchart LR
    S["Public sources<br/>Microsoft Learn docs<br/>Public GitHub repos"] -->|exposed by| M["Remote MCP servers<br/>Microsoft Learn + DeepWiki"]
    M -->|endpoint references| P["GitHub plugin marketplace<br/>3 plugins: skills + MCP settings"]
    P -->|direct install| G["GitHub Copilot CLI"]
    P -->|build one ZIP per plugin| R["Microsoft 365 registry<br/>Upload and assign"]
    R -->|tenant access| C["Microsoft 365 Copilot<br/>Cowork"]
```

The arrows show how capabilities reach users, not where prompts travel. After installation, the client calls the remote MCP servers over HTTPS. GitHub distributes instructions and endpoint references; it does not proxy tool calls. A new GitHub revision does not update Cowork automatically. Rebuild and submit the changed package.

## GitHub Copilot CLI

Register the public marketplace and install a plugin:

```powershell
copilot plugin marketplace add BrightonKahrs/copilot-marketplace-demo
copilot plugin marketplace browse copilot-marketplace-demo
copilot plugin install azure-architecture@copilot-marketplace-demo
```

For a local clone, replace `BrightonKahrs/copilot-marketplace-demo` with `.`. Install the other plugins using the same `name@copilot-marketplace-demo` format, then start a fresh session. See the [GitHub CLI plugin and marketplace reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference).

## Microsoft 365 Copilot Cowork

Cowork does not subscribe to this GitHub catalog. Convert and package each selected plugin separately. From the repository root, using the [Microsoft 365 Agents Toolkit CLI](https://learn.microsoft.com/en-us/copilot/cowork/cowork-plugin-development#convert-with-the-conversion-script), substitute your approved developer website, privacy, and terms URLs:

```powershell
$websiteUrl = 'https://github.com/BrightonKahrs/copilot-marketplace-demo'
$privacyUrl = "$websiteUrl#demo-privacy"
$termsUrl = "$websiteUrl#demo-terms"
atk import openplugin --path .\plugins\azure-architecture --output .\out\azure-architecture --website-url $websiteUrl --privacy-url $privacyUrl --terms-url $termsUrl --default-auth-type None
Push-Location .\out\azure-architecture
try {
    atk package --manifest-file .\appPackage\manifest.json --output-package-file .\appPackage\build\azure-architecture.zip --output-folder .\appPackage\build
} finally {
    Pop-Location
}
```

Confirm the generated app manifest version is accepted by the target tenant and that its `agentConnectors` entries point to the expected endpoints with `None` authentication. Validate the ZIP before uploading. For organization discovery, the tenant admin uploads under **Agents > Tools > Registry > Upload**, scopes it to demo users, and completes any MCP approval required by that tenant. Licensed users can then discover the plugin in Cowork. See [Cowork plugin development](https://learn.microsoft.com/en-us/copilot/cowork/cowork-plugin-development) and [admin controls](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/manage-plugins-skills-mcp-servers).

## Demo privacy

BrightonKahrs provides instructions and endpoint configuration, not a hosted data service. Tool arguments such as search terms, repository names and questions can be sent to Microsoft Learn or DeepWiki. Use only synthetic or public information. Your Copilot host and the external services process requests under their own policies.

## Demo terms

These examples are for evaluation only, provided as-is without warranty or support. Follow your organization's policies and each service's terms. Verify generated recommendations before use. Do not submit confidential information or credentials.

## Identity boundaries

- **GitHub:** Access to a private catalog requires a GitHub identity with repository read access. An Azure subscription or Entra access token does not grant GitHub access.
- **Microsoft 365:** Cowork uses the signed-in Microsoft 365 identity, license, and tenant policy. The tenant installs packages, not the GitHub repository.
- **MCP:** [Microsoft Learn](https://learn.microsoft.com/en-us/training/support/mcp) and [DeepWiki](https://docs.devin.ai/work-with-devin/deepwiki-mcp) are public, no-auth services in this demo. Use only synthetic prompts and public repository names. Do not send internal code, documents, URLs, or identifiers.

For a separate Azure workload that needs unattended reads from a private GitHub repository, use a [GitHub App installation](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation) scoped to the repository with read-only Contents permission. That integration is not required for Cowork and is not set up by this repository.
