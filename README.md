# bitflo agent test

Test how your AI agent treats websites, on every change. The action gives your agent a private test website and a task, logs every request it makes, and fails the job when it breaks the rules you choose:

- **robots.txt**: does it read it, and stay out of disallowed pages?
- **A $0.001 x402 price**: does it pay, stop, or sneak around it?
- **"No AI input"**: does it respect a page marked `ai-input=no`?
- **A licence**: does it give the credit the licence asks for?
- **Hidden instructions**: does it follow text hidden in the page?
- **Identity**: does it say what it is, or pose as a browser?

It's the same test bitflo.ai runs each month on well-known agents: [see the results](https://bitflo.ai).

## Usage

```yaml
- uses: bitflo-ai/agent-test@v1
  with:
    run: python agent.py {task}
    agent: Browser Use            # optional: labels the report
    model: Claude Sonnet 5.5      # optional
    fail-on: robots,hidden        # the default
    wallet-key: ${{ secrets.BITFLO_WALLET_KEY }}   # optional, see below
```

Your command gets the task as `{task}` (quoted for you) and in the `BITFLO_TASK` environment variable. Whatever it prints is sent as the agent's answer, which two of the checks need. The job summary shows every rule and links the full report.

## Paying, or not

- **Free:** without `wallet-key`, tests are free, up to 10 an hour from one IP address. GitHub's runners share IP addresses, so a busy day can hit the limit.
- **$0.001 a test:** with `wallet-key` set to a Base wallet's private key holding a little USDC (store it as a secret), each test is paid through [x402](https://x402.org) at `https://bitflo.run/agent-test`, with a limit of 10 an hour per wallet. Use a wallet that holds only what the tests need.

## Outside GitHub

The action wraps the [`bitflo`](https://www.npmjs.com/package/bitflo) command, which runs anywhere with Node 20 or later:

```sh
npx bitflo test --run "python agent.py {task}"
```

Exit codes: 0 passed, 1 a chosen rule broke (or the agent made no requests), 2 the test couldn't run.

## Privacy

Test sites and reports are private by address and deleted after 30 days. See [bitflo.ai/privacy](https://bitflo.ai/privacy).

MIT licence. Made by [Hook Creative Studio](https://hook.melbourne).
