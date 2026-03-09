<h2 align="center">AI Developer Tools</h2>

<p align="center">Building tools that connect AI agents to real knowledge and instant publishing.</p>

---

### Projects

<table>
<tr>
<td width="50%" valign="top">

<h3 align="center"><a href="https://github.com/darktw/usecortex-mcp">UseCortex MCP</a></h3>
<p align="center">
  <a href="https://usecortex.net">
    <img src="https://img.shields.io/badge/usecortex.net-blue?style=for-the-badge" alt="Website" />
  </a>
</p>
<p align="center"><strong>Persistent memory for AI coding agents.</strong></p>
<p>Give your AI agent a knowledge base it can read and write to. Store coding standards, architecture decisions, client requirements — your agent recalls them instantly across every session.</p>
<ul>
  <li>Two-way knowledge flow (read + write)</li>
  <li>AES-256 encrypted at rest</li>
  <li>Works with Claude Code, Cursor, Windsurf, and any MCP client</li>
  <li>One-command install</li>
</ul>

```bash
claude mcp add usecortex --transport url https://api.usecortex.net/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

</td>
<td width="50%" valign="top">

<h3 align="center"><a href="https://github.com/darktw/chatpipe-mcp">ChatPipe MCP</a></h3>
<p align="center">
  <a href="https://chatpipe.net">
    <img src="https://img.shields.io/badge/chatpipe.net-purple?style=for-the-badge" alt="Website" />
  </a>
</p>
<p align="center"><strong>Publish live web pages from your terminal.</strong></p>
<p>Your AI agent can publish HTML as live, shareable URLs in under a second. Dashboards, landing pages, reports, forms — describe it and get a public link.</p>
<ul>
  <li>Instant HTML to live URL</li>
  <li>Password-protected pages</li>
  <li>Update pages in place without changing the URL</li>
  <li>Works with any MCP-compatible agent</li>
</ul>

```bash
claude mcp add chatpipe --transport url https://api.chatpipe.net/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

</td>
</tr>
</table>

---

<p align="center">
  <a href="https://usecortex.net">UseCortex</a> &bull;
  <a href="https://chatpipe.net">ChatPipe</a>
</p>