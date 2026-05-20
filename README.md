
# Atlantean MC SERVER
## Bot Security Issue

[Description](#description)  
[Solution](#Solution)  
[Examples](#Examples)
---

## Description

A security vulnerability was identified in the LungSMP Discord bot configuration system.

### What an attacker could do

- [x] Add or remove words from the blacklist
- [x] Create or edit triggers
- [x] Affect configurations across multiple servers

How you may ask?
https://discord.com/oauth2/authorize?client_id=1498727633955983502&scope=bot&applications.command&permissions=8
that link makes the bot join any DC server you know
then you can use o!help to get all of the commands and update lists etc

---

## Why did it happen?

The bot stored blacklist and trigger data using **global variables**.

Because of this, all servers shared the same configuration.  
Any modification made in one server automatically applied to every server using the bot.

This created a cross-server configuration vulnerability.

---

## Solution

Blacklist and trigger data should be stored per server instead of globally.

Each configuration entry must be associated with a unique **Server ID**.

---

## Examples

![Database](https://img.shields.io/badge/database-1.1-yellow)

| ID | Word | Trigger | Message | ServerId |
|----|------|---------|---------|----------|
| 0  | Something  | blacklist | None | 123533522 |
| 1  | Something2 | trigger   | hi   | 123533512 |

---

## Example JSON Structure

![JSON](https://img.shields.io/badge/json-1.0-red)

```json
{
  "123533522": {
    "word1": {
      "trigger": "blacklist",
      "message": null
    }
  },
  "123533512": {
    "word2": {
      "trigger": "trigger",
      "message": "hello"
    }
  }
}

```
### With the given code you will have:
+ Fixed security issue
+ Scalable bot
---
![Lic](https://img.shields.io/badge/LICENSE-MIT-purple)

Author: 
@Jhon_ (hatbax) discord
