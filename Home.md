# secure-code-agent wiki

A deterministic security gate whose findings become a bounded remediation work
order for an AI coding agent: fix exactly these findings, change nothing else.
Findings map to NIST SSDF, OWASP ASVS, OWASP Top 10 and MITRE CWE Top 25, and
export as SARIF for GitHub code scanning. No language model, and your code goes
to no service.

- **Site:** [secure-code-agent.techportfolio.monster](https://secure-code-agent.techportfolio.monster/),
  with a live [example report](https://secure-code-agent.techportfolio.monster/example-report.html)
  of the tool auditing its own repository.
- **[Roadmap](Roadmap):** what is still open, as the repository records it.
- **Documentation:** the [README](https://github.com/marshallguillory86/secure-code-agent#readme)
  and the [rendered docs](https://secure-code-agent.techportfolio.monster/html/)
  are the complete, versioned copy; this wiki summarises and links to them.
- **Install:** `pip install secure-code-agent`
- **Report a problem:** [issues](https://github.com/marshallguillory86/secure-code-agent/issues).
  Security reports go through [SECURITY.md](https://github.com/marshallguillory86/secure-code-agent/blob/main/SECURITY.md).
