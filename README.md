# Customer Support AI Agent (n8n)
A customer support chatbot built with **n8n**. It answers common questions from a company FAQ and, when a real person is needed, emails the case to the team and logs it in Google Sheets.

## Features

1. **FAQ helper:** answers common questions using the company FAQ stored in a vector store.
2. **Human handoff:** sends tricky cases to the support team by email.
3. **Case log:** saves each handed-off case (date, name, email, question) in a Google Sheet.

## Tools Used

| Tool | Purpose |
|---|---|
| n8n | Workflow automation platform |
| AI Agent node | The "brain" that decides what to do |
| Google Gemini Chat Model | Language model (Gemini 3.1 Flash-Lite or a Flash model) |
| Embeddings Google Gemini | Converts FAQ text into searchable vectors |
| Simple Vector Store | Stores and searches the FAQ by meaning |
| Simple Memory | Remembers the current chat |
| Google Sheets | FAQ source and case log |
| Gmail | Sends emails to the support team |

## How It Works
```
Load:  Google Sheet (FAQ) → Vector Store
Chat:  Customer question → AI Agent ─┬─ Vector Store (FAQ answers)
                                     ├─ Gmail (email the team)
                                     └─ Google Sheets (log the case)
```

1. A customer sends a message in the chat.
2. The agent searches the FAQ first.
3. If the answer is in the FAQ, it replies.
4. If not, or if the customer is angry or asks for a person, the agent asks for the customer's name and email, emails the team and logs the case.

## Prerequisites
- An n8n account (cloud trial or self-hosted)
- A Google account (for Sheets and Gmail)
- A Gemini API key from [Google AI Studio](https://aistudio.google.com)

## Setup Guide

### Step 1: Create the FAQ sheet
1. Create a Google Sheet named `Company FAQ`.
2. In `Sheet1`, type `Question` in A1 and `Answer` in B1.
3. Add your FAQs from row 2 (no empty rows between them):

| Question | Answer |
|---|---|
| What are your working hours? | Monday to Saturday, 9 AM to 6 PM. |
| What is the refund time? | Refunds take 5–7 working days. |
| How can I track my order? | Use the tracking link sent to your email. |
| Can I cancel my order? | Yes, you can cancel before it is shipped. |
| How do I reset my password? | Click "Forgot Password" on the login page. |

These are sample answers. Replace them with your company's real ones.

### Step 2: Create the workflow and connect the sheet

1. In n8n, click **Create Workflow** and name it `Customer Support Agent`.
2. Add **Manual Trigger**.
3. Add **Google Sheets → Get row(s) in sheet**.
4. Create a credential with **Sign in with Google**. Use your own credential, not one owned by someone else.
5. Set **Document** to `Company FAQ` and **Sheet** to `Sheet1`.
6. Click **Execute step**. Your FAQ rows should appear.

### Step 3: Load the FAQs into the vector store

1. Get a Gemini API key from Google AI Studio.
2. After the Google Sheets node, add **Simple Vector Store**.
3. Set **Operation Mode** to `Insert Documents` and **Memory Key** to `company_faq`.
4. Attach **Embeddings Google Gemini** (paste your API key into a new credential and note the model name).
5. Attach **Default Data Loader** with **Type of Data = JSON** and **Mode = Load All Input Data**.
6. Click **Execute workflow**. All nodes should show a green tick.

### Step 4: Create the chat and AI Agent

On the same canvas, below the loading nodes:

1. Add **Chat Trigger** ("On chat message").
2. Add **AI Agent** after it.
3. Under **Chat Model**, add **Google Gemini Chat Model** and pick a Flash model.
4. Under **Memory**, add **Simple Memory** (default settings).

```
Chat Trigger → AI Agent
                 ├── Gemini Chat Model
                 └── Simple Memory
```

### Step 5: Connect the FAQ to the agent

1. Under the AI Agent, click **+** on **Tool** and choose **Simple Vector Store**.
2. Set these values:

| Setting | Value |
|---|---|
| Operation Mode | Retrieve Documents (As Tool for AI Agent) |
| Name | `faq_search` |
| Description | Company FAQ answers. Use this for all customer questions. |
| Memory Key | `company_faq` |

3. Under this node, add **Embeddings Google Gemini** using the **same model as in Step 3**.

### Step 6: Add the Gmail tool

1. Under the AI Agent, click **+** on **Tool** and choose **Gmail Tool**. Do not choose the option under *Human review*, which asks for approval before it runs.
2. Create a credential with **Sign in with Google**.
3. Set these values:

| Field | Value |
|---|---|
| Resource | Message |
| Operation | Send (not "Send and Wait for Response") |
| To | Your team's email (use your own while testing) |
| Email Type | Text |
| Subject | AI-filled |
| Message | AI-filled |

If a field has no AI-fill button, switch it to **Expression** and use `$fromAI`, for example:

```
{{ $fromAI('message', 'Customer name, email, question and short chat summary') }}
```

### Step 7: Add the case log

1. In `Company FAQ`, add a new tab named `Cases` with these headers in row 1:

| A | B | C | D |
|---|---|---|---|
| Date | Name | Email | Question |

2. Under the AI Agent, add **Google Sheets Tool** and set:

| Field | Value |
|---|---|
| Resource | Sheet Within Document |
| Operation | Append Row |
| Document | Company FAQ |
| Sheet | Cases |
| Date | `{{ $now.toFormat('dd-MM-yyyy HH:mm') }}` (Expression) |
| Name | AI-filled |
| Email | AI-filled |
| Question | AI-filled |

### Step 8: Add the system message

Open the AI Agent, click **Add Option → System Message** and paste:

```
You are a customer support helper for our company.
Always search the FAQ tool before answering a question.
Answer only from the FAQ, in short and simple English.
Do not guess or make up answers.

Send the case to the team if:
- the answer is not in the FAQ, or
- the customer is angry, or
- the customer asks for a real person.

Before sending, ask for the customer's name and email.
Then do both:
1. Send one email using the Gmail tool with the name, email,
   question and a short summary of the chat.
2. Add one row to the Cases sheet using the Google Sheets tool.

Only after both work, tell the customer the team will contact them.
Never say the case is sent unless you have used the Gmail tool.
Accept any email address that contains "@" and a domain like ".com".
```

Save with **Ctrl + S**.

### Final canvas

```
AI Agent
 ├── Google Gemini Chat Model
 ├── Simple Memory
 ├── Tool: Simple Vector Store (faq_search)  ── Embeddings Google Gemini
 ├── Tool: Gmail (Send)
 └── Tool: Google Sheets (Append Row, Cases)
```

## Testing

Start a **new chat** before each tricky case (click the refresh icon next to **Session** in the chat panel).

**FAQ questions (the agent should answer):**

| Ask this | Expected answer |
|---|---|
| What are your working hours? | Monday to Saturday, 9 AM to 6 PM |
| How long does a refund take? | 5–7 working days |
| Where is my order? | Use the tracking link in your email |
| I want to cancel my order | Yes, before it is shipped |
| I forgot my password | Click "Forgot Password" |
| Do you sell laptops? | Sorry, I don't have that information |

**Tricky cases (the agent should ask for name and email, email the team and log the case):**

| Ask this | Why it goes to the team |
|---|---|
| My product arrived broken | Not in the FAQ |
| I was charged twice | Not in the FAQ |
| This is the worst service ever! | Angry customer |
| I want to talk to a real person | Asks for a human |

**Final test:**

1. `What are your working hours?` → answer comes from the FAQ.
2. `I want to talk to a person` → the agent asks for your name and email.
3. `My name is <name> and my email is <your real email>. My product arrived broken.`

Check that:

- [ ] The chat says the team will contact you
- [ ] The email arrives (also check Spam)
- [ ] A new row appears in the `Cases` tab

## Troubleshooting

| Problem | Fix |
|---|---|
| "You don't have access to the credentials" | Create a new Google credential with your own account and select it in the node |
| Agent can't find FAQ answers | Run the loading workflow (Manual Trigger) again; the Simple Vector Store loses data after a restart |
| Agent says "I don't know" for a FAQ question | Check that both vector store nodes use the same memory key and the same embedding model |
| Gmail tool shows "The agent wants to run this tool" | You added the approval version. Delete it and add the normal **Gmail Tool** |
| Gmail node has no Message field | Set Resource = Message and Operation = Send, or re-add the node |
| Agent rejects a test email address | Use your real email, or add the "Accept any email address" line to the system message |
| Agent says "sent" but no email arrived | Add: `Never say the case is sent unless you have used the Gmail tool.` |
| Agent forgets the name and email | Check that Simple Memory is connected to the AI Agent |
| "The service is receiving too many requests" | Wait 1–2 minutes, use a Flash-Lite model, and enable **Retry On Fail** in the node settings |

## Limitations

- **Simple Vector Store is not persistent.** n8n recommends it for development only. For production, use a persistent store such as Pinecone, Qdrant or Supabase.
- **Public chat links:** anyone with the link can use the chat and trigger emails. Share it only with testers.
- **API limits:** the free Gemini tier has request limits.
- **Test addresses:** replace the test email in the Gmail node with your real team inbox before going live.

## Optional: Share the Chat

1. Open the **Chat Trigger** node.
2. Turn on **Make Chat Publicly Available** and copy the chat URL.
3. Click **Publish** (or switch the workflow to **Active**).
4. Open the URL in a new tab to test.

## Demo Checklist

| Demo | Type this | What to show |
|---|---|---|
| FAQ answer | `What is the refund time?` | Reply from the sheet |
| Human handoff | `I want to talk to a person` | Email in the inbox |
| Case logging | Give a test name and email | New row in `Cases` |

## Future Improvements
- Add WhatsApp or Telegram as a chat channel
- Replace Simple Vector Store with a persistent vector database
- Add priority levels to logged cases
- Add more agents (see the manager and specialist agent design)
