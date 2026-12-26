# LiveKit outbound voice agent over Vobiz SIP

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB.svg)](https://www.python.org/)
[![Vobiz docs](https://img.shields.io/badge/Vobiz-docs-E83C00.svg)](https://www.vobiz.ai/docs/examples/livekit-vobiz-outbound)

Place outbound calls from a LiveKit AI agent through your Vobiz SIP trunk, with your Vobiz number as caller ID.

**Built with:** Python, LiveKit Agents with LiveKit Inference for speech and language models, a Vobiz outbound SIP trunk

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/how-it-works-dark.svg">
  <img src="./assets/how-it-works-light.svg" alt="make_call.py dispatches the agent, the agent dials through the LiveKit outbound trunk and Vobiz, and Vobiz calls the number with your caller ID.">
</picture>

1. `make_call.py` dispatches the agent, which joins a room and dials through the LiveKit outbound trunk to your Vobiz trunk.
2. Vobiz places the call on the phone network with your Vobiz number as caller ID.
3. The phone network rings the person's phone.
4. The person answers.
5. The phone network carries their voice through Vobiz to the agent, which replies once they've spoken.

The caller ID must be a number on your Vobiz account, or the call is rejected. If the agent log shows `call did not connect`, the line includes the SIP status: check the call in the Vobiz console logs.

## Before you start

- Python 3.10 or newer, and [uv](https://docs.astral.sh/uv/).
- A [LiveKit Cloud](https://cloud.livekit.io) project.
- A Vobiz phone number, an outbound SIP trunk, and a SIP credential attached to that trunk. See [Outbound Trunks](https://www.vobiz.ai/docs/platform/sip/outbound-trunks).

The agent uses LiveKit Inference for speech and language models, so you don't need separate model provider keys.

## Run it

### 1. Clone the repo and install

```bash
git clone https://github.com/vobiz-ai/LiveKit-Vobiz-Outbound.git
cd LiveKit-Vobiz-Outbound
uv venv && uv pip install -r requirements.txt
cp .env.example .env.local
```

### 2. Configure

Fill in `.env.local` with the variables under [Configuration](#configuration). `VOBIZ_SIP_DOMAIN` is the domain of your Vobiz outbound trunk.

### 3. Create the LiveKit trunk

```bash
uv run python setup_trunk.py
```

Add the printed `SIP_OUTBOUND_TRUNK_ID` to `.env.local`. Run the script again later to update that trunk's credentials.

### 4. Start the agent

```bash
uv run python agent.py dev
```

### 5. Place a call

In a second terminal:

```bash
uv run python make_call.py --to +91XXXXXXXXXX
```

### 6. Test it

Answer the call and say hello. The agent replies once you've spoken. To have it speak first, see the comment at the end of `agent.py`.

## Configuration

| Variable | Required | Default | Description |
|---|---|---|---|
| `LIVEKIT_URL` | Yes | None | LiveKit project URL. |
| `LIVEKIT_API_KEY` | Yes | None | LiveKit API key. |
| `LIVEKIT_API_SECRET` | Yes | None | LiveKit API secret. |
| `VOBIZ_SIP_DOMAIN` | Yes | None | Domain of your Vobiz outbound trunk. |
| `VOBIZ_USERNAME` | Yes | None | SIP credential username. |
| `VOBIZ_PASSWORD` | Yes | None | SIP credential password. |
| `VOBIZ_OUTBOUND_NUMBER` | Yes | None | Caller ID, in E.164 format. |
| `SIP_OUTBOUND_TRUNK_ID` | Yes | None | Printed by `setup_trunk.py`. |

To change the voice, models or prompt, edit `agent.py`.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| The dispatch succeeds but nothing happens | The worker must be running and registered, on the same LiveKit project as `make_call.py` |
| The call is rejected, or shows the wrong number | The caller ID must be a number on your Vobiz account |
| `call did not connect` in the agent log | The log line includes the SIP status. Check the call in the Vobiz Console logs |

## Learn more

- [Match inbound calls to Vobiz records](./INBOUND-CALL-CORRELATION.md)
- [Docs page for this example](https://www.vobiz.ai/docs/examples/livekit-vobiz-outbound)
- [LiveKit inbound voice agent on a Vobiz number](https://github.com/vobiz-ai/Livekit-vobiz-inbound): answer calls with a LiveKit agent too.
- [LiveKit answering machine detection agent](https://github.com/vobiz-ai/Livekit-Vobiz-Machine-Detection-Agent-example): check for voicemail before the agent speaks.
- [Place outbound phone calls from your AI agent](https://www.vobiz.ai/docs/guides/ai-voice-agent/outbound): the outbound pattern for any AI platform.
- [LiveKit and Vobiz: real-time AI calls on SIP](https://www.vobiz.ai/docs/integrations/livekit): the full Vobiz and LiveKit setup guide.

## Support

- **A problem with this example:** [open an issue](https://github.com/vobiz-ai/LiveKit-Vobiz-Outbound/issues).
- **Your account, your numbers or a live call:** in the [Vobiz Console](https://console.vobiz.ai), click **Support** > **Submit a Ticket**. Include the call UUID and the time of the call. Never share your Auth Token.
- **Platform status:** [status.vobiz.ai](https://status.vobiz.ai)

## License

[MIT](./LICENSE) © Vobiz
