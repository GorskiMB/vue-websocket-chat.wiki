# Projektplan
## Ideèn
Tanken är en simpel men rik chatt applikation i Vue.js med en WebSocket server i Node.js. Man ska kunna delta i olika chatt kanaler och kunna skicka och ta emot meddelanden och media till/från andra användare i realtid.

* En enkel, smidig och responsiv Vue frontend.
* Media support (Dela med bilder och länkar, kanske även några embeds).
* WebSocket kommunikationsteknik för realtid kommunikation mellan klienter och server.
* SQLite databas för chatt historik.

## Schema
| Vecka | Uppgift                                                         | Status |
|-------|-----------------------------------------------------------------|--------|
| 45    | Börja på WebSocket servern                                      | ✓      |
|       | Hantera enkel kommunikation (Koppling, meddelanden, avkoppling) | ✓      |
|       | JSON validering                                                 | ✓      |
| 46    | Enkel Vue chatt klient                                          |        |
|       | Få klienten och servern att kommunicera                         |        |