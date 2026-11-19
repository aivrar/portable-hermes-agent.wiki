## Accounts: ChatGPT and Grok sign-in

*Portable Hermes v1.6.6 and newer.*

If you pay for **ChatGPT** (the plans that include Codex) or **Grok** (SuperGrok or X Premium+), you can chat in Portable Hermes through that subscription. No API key is needed.

![The Accounts window](images/accounts.png)

### Connect an account

1. Open **View > Accounts**.
2. Press **Connect** on the ChatGPT or the Grok row.
3. Your browser opens. The window shows the same address and a short code, each with a **Copy** button, and counts down while it waits.
4. Sign in on the web page, enter the code if it asks, and approve.
5. The window says you are signed in and offers a model. Press **Use for chat**.

A new chat starts. The model box in the sidebar now lists that account's models, for example `[ChatGPT] gpt-6-sol` or `[Grok] grok-4.6`, and the status bar at the bottom shows the account.

**Cancel**, or closing the window, cancels a sign-in that is still waiting.

### Switch and disconnect

- **Another model of the same account:** pick it in the model box.
- **The other account:** View > Accounts > **Use** on its row.
- **Back to OpenRouter or a local model:** pick that model in the model box, as before.
- **Disconnect** removes the sign-in from this PC. The account that is in use cannot be disconnected; pick another model first.

### Good to know

- The sign-in is done by Hermes Agent's own code. Portable Hermes only adds the window; it never sees your password.
- Hermes makes its own sign-in. Your ChatGPT app, Codex CLI or Grok app stay signed in as they were.
- Your subscription's own usage limits apply.
- While a reply is being written or a model is loading, Use and Disconnect are refused. Press **Stop** or wait.
- If Connect says the sign-in is not available in this Hermes version, run the command it names (for example `hermes.bat auth add openai-codex`) in a terminal, then press **Use**.

### Other services

Only ChatGPT and Grok are in the window. Everything else Hermes Agent supports (Claude, Nous Portal, DeepSeek, Gemini and many more) is set up with Hermes's own tools: open a terminal in the Portable Hermes folder and run `hermes.bat model` (a menu) or `hermes.bat auth`. A Claude subscription can only be connected that way: Hermes Agent allows that sign-in from a terminal only.
