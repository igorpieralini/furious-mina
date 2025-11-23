# FURIOUS-MINA Plugin ⛏️

**FURIOUS-MINA** is a lightweight Minecraft Paper plugin (version 1.8.8) that creates a **separate mining world** and automatically sends earned money to the **main server**. Developed in **Java** using **Maven**, it provides a seamless mining experience while keeping the economy centralized.

## Features ✨

* Automatically teleports players to a dedicated mining world.
* Mines in the mining world are converted to money and sent to the main server.
* Easy integration with Paper 1.8.8 servers and existing economy plugins (Vault compatible).
* Configurable mining world, rewards, and multipliers.

## Installation 🚀

1. Download the latest `FURIOUS-MINA.jar` from the repository or build it using Maven:

```bash
mvn clean package
```

2. Place the `.jar` file in your server’s `plugins` folder.
3. Restart or reload your server.

---

## Configuration ⚙️

Edit the `mina.yml` file (generated on first run):

```yaml
minerios:
  - "IRON_INGOT": 10
  - "DIAMOND": 4
  - "REDSTONE": 10
  - "GOLD_INGOT": 7
  - "EMERALD": 2
  - "COAL": 12
  - "LAPIS_LAZULI": 7

fortunas:
  - 2: 1000
  - 3: 2000
  - 4: 3000
  - 5: 5000
```

* `mining-world`: Name of the mining world.
* `main-server-account`: Account where mined money will be sent.
* `money-per-block`: How much money is given per mined block.
* `auto-teleport`: Automatically teleport players to the mining world on command or join.
* 
---

## Usage 🎮

1. Players can enter the mining world using the configured teleport command or automatically on join.
2. Every mined block in the mining world is converted to money and added to the main server account automatically.
3. Admins can configure rewards, multipliers, and world behavior in the `config.yml`.

---

## Development 🛠️

* Java 8 compatible.
* Built with Maven.
* Developer: **Igor Pieralini**

