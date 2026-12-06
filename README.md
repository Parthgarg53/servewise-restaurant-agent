# ServeWise

ServeWise is a GenAI product concept for small restaurant counters. Its landing page introduces the use case and product boundaries; the order desk provides a working order-assistant prototype with a sample menu, a natural-language conversation, scenario controls, and a Python-checked bill.

The language model interprets a customer's words and produces a typed order intent. Python validates stock, prices, retry limits, and totals. LangGraph moves the order through those deterministic steps and their recovery paths. The marketing pages make those product boundaries visible to a judge or prospective user.

## Scope

- One dish per order session, using a small in-memory demo menu.
- Natural-language dish and quantity extraction through Groq.
- Partial and sold-out order handling.
- Simulated kitchen and serving retry flows.
- A predictable bill calculated by Python.
- Editorial landing page with a sample ticket and the five-dish menu.
- Order desk with menu selection, a conversation pane, a live ticket, demo scenarios, and responsive mobile controls.
- Honest preview mode when no Groq key is configured: menu and draft totals remain available, while live AI submission is disabled.

There are no real restaurant integrations, payments, reservations, or shared inventory. The menu is sample data and stock is not persisted between sessions.

## Run locally

1. Install dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

2. Optional live mode: copy the example environment file and add a Groq API key from [console.groq.com](https://console.groq.com).

   ```bash
   cp .env.example .env
   ```

   ```
   GROQ_API_KEY=your_groq_api_key_here
   GROQ_MODEL=openai/gpt-oss-120b
   ```

   `.env` is git-ignored and must never be committed.

3. Start the two-page site:

   ```bash
   streamlit run app.py
   ```

Without a key, the order desk runs in preview mode and says so: menu selection and draft totals work, but live submission controls are disabled rather than producing fake assistant replies. Set `GROQ_MODEL` to override the default model. The API is used for intent extraction only; menu, stock, retries, workflow, and billing are handled or validated by application logic.

## Demo path

From the landing page, choose **Try the demo**. On the order desk, choose a workflow scenario under **Demo controls** and submit an order by selecting a dish or writing in the conversation.

- **Partial availability:** order more masala dosas than the two listed in stock, then accept the offered quantity and available total.
- **Kitchen and serving recovery:** combines both retries.
- **Cooking failure:** asks for another dish after the kitchen retry limit.
- **Retry-limit failure:** demonstrates safe cancellation after serving recovery limits are used.

## Tests

Run the deterministic workflow scenarios without a Groq key:

```bash
python test_scenarios.py
```

These checks use a small fake intent extractor, so they verify graph transitions and retry accounting rather than LLM response quality.

## Project structure

- `app.py` — landing page wrapper.
- `pages/1_Product_Demo.py` — order desk wrapper.
- `servewise/landing.py`, `servewise/ordering.py` — page content and interactions.
- `servewise/ui.py` + `servewise/theme-*.css` — shared components and responsive design system.
- `servewise/agent.py` — LangGraph workflow and menu rules.
- `servewise/menu.py` — sample menu, prices, stock, and item matching.
- `test_scenarios.py` — offline deterministic checks for partial orders, recovery, and retry exhaustion.
- `.env.example` — template for the Groq key and model.
- `requirements.txt` — Python dependencies.

## Current implementation status

The landing page and order desk run locally on Streamlit. The live Groq flow has been exercised end to end: a five-dosa request produced a two-dosa partial offer, acceptance completed the order for ₹240, and a one-chicken-burger chat request completed for ₹220. The **One kitchen retry** scenario was also exercised through a partial acceptance and kitchen recovery. All five deterministic workflow checks pass. Desktop, tablet, and mobile layouts were checked at 1440, 1024, 768, and 390 pixels, including the mobile bill bar, scenario reset, navigation anchors, and honest no-key preview mode.

Failure and retry scenarios are deterministic simulations and do not represent live kitchen or restaurant operations. Course deliverables (report, final deck, recorded demo) are separate submission materials and are not stored in this repository.
