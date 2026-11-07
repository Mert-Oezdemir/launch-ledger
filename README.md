# Launch Ledger

Open `index.html` in a current browser. There are no dependencies or external services.

- Search a fictional launch schedule by mission name, payload or site.
- Combine status and site filters.
- Save a planned launch window as a calendar file with UTC timestamps.

Launch Ledger is an independent implementation of a general launch-schedule browsing idea. Its code, artwork and mission data were written for this project. [Project that inspired the topic](https://github.com/YildizDikme/Missafir-nterview).

## Local server and agent connection

Install Node 22 or newer and Git. From this repository run:

```sh
npm ci
npm start
```

Open the loopback URL printed by the command. The runtime is pinned to a specific revision of [Project Agent Bridge](https://github.com/Mert-Oezdemir/project-agent-bridge).

To connect an MCP-compatible agent, run `npm run mcp:config --silent` and add its `mcpServers` entry to your host. Run `npm run doctor` to see local project and account configuration.

Chrome or Edge is needed for agent browser controls. You can set `CHROME` in `.env`, or run `npx playwright install chromium` to install a browser.

Copy `.env.example` to `.env` before adding account settings. Keep `.env` local. Restart the runtime after changing it.
