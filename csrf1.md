Regarding the CSRF issue, Copilot flagged a potential issue during the PR review, and I've confirmed it.

I found a misconfiguration in the reverse proxy. API requests from the Dev UI are being routed to the QA backend instead of the Dev backend.

This may be contributing to the CSRF issue. I'll need some additional time to correct the proxy configuration and verify the fix.
