# WhatsApp Sending

By default you send videos yourself: **Copy video** and **Confirm & copy message** in the
[[Review Window]], then paste into WhatsApp. That works everywhere and needs nothing else.

There is also an optional **Send to …** button for posting straight to one WhatsApp chat (for
example a group of your own devices, from which you forward to others). It's **off by default**.

## How it works

ScreenRec doesn't connect to WhatsApp itself. The button:

1. saves your message and copies the video and message to `Documents\ScreenRec\Sent`;
2. opens a **Claude Code** window with the send already written out;
3. Claude Code posts it through the MCP-WhatsApp plugin, which **asks you to approve** the send.

Every send needs that approval: the plugin doesn't allow automatic or background sends to groups.

## Turning it on

You need Claude Code with the MCP-WhatsApp plugin installed and linked to your phone, and sending
switched on in that plugin. Then, in [[Settings Reference]]:

```json
"whatsapp_chat_id": "1203630000000000@g.us",
"whatsapp_chat_name": "Tutorials"
```

Ask Claude Code to look up the chat (`wa_chats`) to get its ID and exact title.

## Turning it off

Set `"whatsapp_chat_id": null`. The review window goes back to the copy buttons.
