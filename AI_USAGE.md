# AI usage

This file describes how AI tools were used in Reqo, for the QoreChain Build Before Q-Day submission.

## 1. AI used to build Reqo

- **Claude Haiku 5.5** was the primary AI model used for development. **Claude Sonnet 5.5** and **ChatGPT (GPT-6)** were also used at different stages. Their contributions are described below.
- The developer read, ran, and deployed every change. Contract behaviour was verified on QoreChain Diana testnet with real transactions, not only by reading generated code.
- Generated code was not accepted without a check. Examples: the EIP-712 signatures were checked against the contract's digest, the constant-product quote was compared with an independent calculation, and the signed swap was tested with eight checks, including replay, expiry and wrong-signer cases.
- Where the AI's suggestions were wrong, they were corrected during testing. Examples recorded in [`docs/PROGRESS.md`](https://github.com/Collinxweb/Reqo/blob/main/docs/PROGRESS.md) include a wrong explorer URL format, a wrong assumption about a chain endpoint, and a relayer design that was removed.

### The developer's experience

My most-used model during Reqo's development was **Claude Haiku 5.5**. I also worked with **Claude Sonnet 5.5** and **ChatGPT (GPT-6)** at different stages.

Claude Haiku 5.5 also assisted with implementation, code revisions and parts of the project documentation.

The first Solidity contract was written with assistance from Claude Haiku 5.5 and deployed through Remix. I followed a similar process for V2 and V3. V4 was deployed using Termux.

ChatGPT helped create much of Reqo's visual direction. I described the launchpad I wanted to build, and ChatGPT generated design pictures based on those descriptions. I then asked Claude Haiku 5.5 to implement the styles and designs in the application.

The development process was not simply a matter of asking AI to generate code. I had a clear vision for Reqo, but the capabilities of the available models did not always match what I wanted to achieve. Free-tier usage restrictions, research limits and inconsistent results made some tasks difficult. Haiku did most of the development work, but it also had usage and research limits.

I had to think carefully about problems and write detailed prompts to get the best results from the models. This involved breaking tasks into smaller steps, reviewing suggestions, testing implementations and correcting mistakes. Sometimes getting the result I wanted took several attempts.

During V5 and the final development stages, I relied heavily on the free tier of ChatGPT. The experience had some similarities to working with Haiku, but ChatGPT's free usage allowance lasted longer, allowing me to work for longer periods.

Overall, building Reqo with AI was challenging. The tools were important development partners, but they did not independently create the project. I provided the idea, product vision, design direction and technical decisions, while guiding the models, reviewing their output and working around their limitations. Reqo is the result of that sustained collaboration and the effort to get the most out of the AI resources available to me.

## 2. AI inside the product: Reqo AI

Reqo AI is a chat assistant on the Launch and Trade flows. It runs on the Groq API (free tier), using the model `openai/gpt-oss-120b`.

What it does:
- Turns a short description into a complete token draft: name, ticker, supply and description.
- Turns a buy or sell request, with a ticker or contract address and an amount, into a trade request.

What it does not do:
- It never signs, sends or submits any transaction. Every launch and trade requires the user to confirm in their own wallet.
- It cannot see images. The model on the Groq key does not accept images, so an uploaded image is attached to the token by the app, not read by the AI.
- It does not have access to wallets, keys, balances or contracts. The browser sends it the chat text only.

Safeguards:
- The server validates every draft and trade before the app shows it. Invalid fields are rejected with a message.
- A trade request is checked against the factory's token list before the Trade screen opens. An unknown ticker or address is refused.
- The Groq key is held only on the server, and error messages mask it.
- Requests are rate limited per network.

## 3. Known limits

- The model can make mistakes in wording or suggested names. Users must check the review screen before signing.
- The AI's suggestions are not financial advice. Reqo is testnet software.
- No AI component has been audited.

## 4. Data sent to the AI provider

Only the chat text the user types, and a note that an image is attached. No wallet addresses, balances or keys are sent to Groq.
