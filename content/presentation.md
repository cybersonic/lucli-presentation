---
title: LuCLI Presentation
layout: presentation
slidesFooter: <a href="iterm2://exitmessage?command=open%20-a%20iTerm">🖥️</a> - <a href="vscode://file/Users/markdrew/Code/Demos/cfcamp2026/lucli/code">📝</a> - <a href="vscode://file/Users/markdrew/Code/Demos/cfcamp2026/lucli/lucli_presentation">💻</a>
---

# LuCLI at CFCamp
## CLI toolbox for all things Lucee 

<img src="/img/lucli-logo.png" width="400" height="400" style="margin: 0 auto; display: block;" />

### Mark Drew - DistroKid

> Speaker note: one terminal workflow for server management, CFML execution, and automation.

---

## Who Dis?


- "Hello! I am **Mark Drew**"
- _Annoying_ Lucee Team Back-Seat Driver
- CFEclipse, Lucee, and CFML "stuff" contributor
- **DevOps and System Architecture**
- Rolls up sleeves daily to code too. 
- Works at DistroKid https://distrokid.com

<!-- two-col -->

<img src="/img/stagdrew_med square.jpg" width="400" height="400" style="margin: 0 auto; display: block;" />

> Speaker note: At least I have 200+ repos on github. I must be doing _something_

---

## DistroKid

- Leading music distribution service for independent artists
- 1.5M+ artists, 100M+ tracks, Delivers to Most Streaming Services
- 100% in-house engineering team, Lucee backend
- 100's of servers and services, and environments
- Lucee is the backbone of our services, and we use it to power our APIs, Workers, Websites and Internal Tools.
- Various environments and servers, and we need a consistent way to manage them all.

<!-- two-col -->
<img src="/img/distrokid-logo.webp" width="100%" style="margin: 0 auto; display: block;" />

---

## LuCLI? How do you say that?

## Loo-See-El-Eye
or
## Loo-KLEE (like Lucky!)

### YOU DECIDE! 

- _(I lie. I will say it Loo-KLEE but you can say it however you want)_

---

## The Why and the What of LuCLI
- CommandBox is **Awesome**! but...
- Toolbox for **Lucee**, just **Lucee**.
- `lucee.json`:  One file to rule them all
- **Server Management** start, inspect and stop Lucee Servers
- **Secret management** so passwords and API keys are not in source control
- **Environment management** dev, test, staging and prod? No prob!
- Run `.cfm`, `.cfs` and `.lucli` scripts in a REPL or script mode
- **Runtimes**: Choose your Server: Tomcat, Lucee Express, Jetty (more to come!)
- **Modules**: New commands in CLI, MCP and Sockets!
- **White-labeling**: Build branded CLIs for your products and teams 
- And **MORE**!

<!-- two-col -->
<img src="/img/elephant_in_the_room_by_pepey_dcd1vj9.jpg" width="400" style="margin: 0 auto; display: block;" />

> Speaker note: Commandbox is awesome and has inspired LuCLI, and it's a high bar to meet. 

> Speaker note: LuCLI is not a replacement for CommandBox, but aims to do it's own thing for Lucee server management and CFML execution.

> Speaker note: We want to make it easy to manage Lucee servers, run CFML code, and automate tasks in a consistent way across environments.

> Speaker note: Enough features for both the CFML developer and the DevOps engineer all in one tool.

> Speaker note: Allows you to also create a branded CLI for your product 

---

## Demo: Interactive CFML terminal
- `lucli --version`
- `cfml now()`
- `cfml dateFormat(now(), "yyyy-mm-dd")`
- `prompt dev`
- `lucli helloworld.cfs`
- `lucli helloworld.lucli`

> Speaker note: Talking point: REPL confidence before writing full application code. Use tab for completion

---

## Demo: Instant server lifecycle

- `lucli server new`
- `lucli server start`
- `lucli server status`
- `lucli server list`
- `lucli server stop`

<!-- two-col -->
```
{
  "name" : "01_server",
  "version" : "1.0.1",
  "lucee" : {
    "version" : "8.0.0.95-ALPHA",
    "variant" : "standard"
  },
  "port" : 8000,
  "shutdownPort" : 9000,
  "webroot" : "./",
  "admin" : {
    "enabled" : true,
    "password" : "admin213"
  },
  "enableLucee" : true,
  "openBrowser" : true,
  "envVars" : { },
  "environments" : { },
  "runtime" : {
    "type" : "lucee-express",
    "shared" : false,
    "webappsDir" : "webapps",
    "runMode" : "mount"
  }
}
```

> Speaker note: per-project defaults and fast startup

> Speaker note: A new lucee.json file has been created in the current directory.

---

## Demo: Monitoring and logs
- `lucli server monitor`
- `lucli server log --type server --follow`

[Demo](https://localhost:8443/)

<!-- two-col -->
<img src="/img/lucli-monitor.png" width="100%" style="margin: 0 auto; display: block;" />

> Speaker note: Talking point: real-time operational visibility in the terminal

---
## Lucee Configuration

Configuring lucee is easy with LuCLI. You can manage your server configuration in a single file, and override settings for different environments.

- `configuration` and `configurationFile` keys in lucee.json
- `configuration` is a JSON object that is merged into the Lucee server configuration at runtime
- `configurationFile` links to a lucee .cfconfig file

```
{
  ...
  "configurationFile": "config.json",
  "configuration":{
    "preserveCase": true
  }
  ...
}
```
- `"preserveCase":true` is an explicit override of what is in `config.json` 
- `configurationFile` &lt; `configuration` &lt; `environments[env].configurationFile` &lt; `environments[env].configuration`
- `system env` &lt `envFile` &lt; `envVars` &lt; `environments[env].envFile` &lt; `environments[env].envVars`

> Speaker note: Lucee configuration can be managed in a single file, and can be overridden by environment-specific files and settings. This allows for easy management of different environments (dev, staging, prod) without having to maintain multiple configuration files.

> Speaker note: Settings are deep-merged, so you can override only the settings you need to change for a specific environment.
> Also works with .env files
---

## LuCLI Environments and overrides

Same as with the configuration, we can also override server settings for different environments.
<!-- hl: 3,8, 13, 18, 21-23 -->
```
{
  "admin": {
    "enabled": true,
    "password": "admin213"
  },
  "configurationFile": "config.json",
  "configuration":{
    "preserveCase": true
  },
  "environments": {
    "dev": {
      "admin:": {
        "enabled": true
      }
    },
    "prod": {
      "admin:": {
        "enabled": false
      },
      "configuration": {
        "errorGeneralTemplate": "/lucee/templates/error/error-public.cfm",
        "errorMissingTemplate": "/lucee/templates/error/error.cfm",
        "errorStatusCode": false
      }
    }
  }
```


> Speaker note: We can override server settings as well as lucee configuration settings

---

## Demo: Environment-based configuration
- `lucli server start --env=dev --dry-run`
- `lucli server start --env=prod --dry-run`
- `lucli server start --env=dev --config lucee-env.json --dry-run`
- `lucli server start --dry-run --include-all`
- `lucli server start --dry-run --include-env`
- `lucli server start --dry-run --include-lucee`
- `lucli server start --dry-run --include-tomcat-server`
- `lucli server start --dry-run --include-tomcat-web`


> Speaker Note: Multiple envs in a single file, with overrides and deep-merge. 

---

## Dependencies

- Projects need dependencies, and LuCLI can manage them for you.
- `dependencies` key in lucee.json
- `lucli deps install` - install dependencies
- Git, Forgebox, local, Lucee Extensions

<!-- two-col -->

<!-- hl: 4,5,6,7,8,9,10,11 -->
```json
{
 ...
  "dependencies": {
    "fw1": {
      "type": "cfml",
      "source": "git",
      "url": "https://github.com/framework-one/fw1.git",
      "ref": "v4.3.0",
      "installPath": "dependencies/fw1",
      "subPath": "framework",
      "mapping": "/framework"
    }
  }
  ...
}
```

[Demo]( vscode://file/Users/markdrew/Code/Demos/cfcamp2026/lucli/code/01_server/)

---

## Demo: Secrets Management

### _Shh!_  dont tell anytone! 

- `lucli secrets`
- `lucli secrets init`
- `lucli secrets list`
- `lucli secrets set <mySecret>` 
- `lucli secrets get <mySecret> --show`
- Only parsed by lucli, and encrypted
- Use in lucee.json with `#secret:<name of Secret>#` syntax
- The same with `#env:<name of Env Var>#` syntax for environment variables

 <!-- two-col -->
<!-- hl: 4,6-->
```json
{
  "admin": {
    "enabled": true,
    "password": "#secret:adminPassword#"
  },
  "port": "#env:LUCEE_PORT#"
}
```

> Speaker note: Allows secrets to be kept out of source control, and only accessible to the LuCLI runtime.

> Speaker note: Formatted so that they are different from runmtime variables in other configs

> Speaker note: In the future, we will add support for external secret managers like HashiCorp Vault and AWS Secrets Manager.

---

## Demo: Module system
- `lucli modules list`
- `lucli cfcamp2026`
- `lucli mcp cfcamp2026`
- `lucli daemon --port 6666`  - cli daemon
- `lucli daemon --port 6666 --client` - client to daemon
- `lucli daemon --port 6666 --lsp`



> Speaker note: progression from script to reusable team tool

<!-- two-col -->
``` lucee.json
{
  "cfcamp2026": {
    "args": [
      "mcp",
      "cfcamp2026"
    ],
    "command": "lucli"
  }
}
```
---

## Creating Modules

- `lucl modules init <moduleName>`
- `lucl modules list`
- Stored in `~/.lucli/modules` or `${LUCLI_HOME}/modules`
- generates `module.json` and `Module.cfc`

<!-- two-col -->
```cfml  
component extends="modules.BaseModule" {

    function main() {
        // Main module logic goes here
        out("Hello from your module!");
        out("Arguments passed:");
        return "Module executed successfully";
    }
    
}

```
---


## CI/CD integration story

We need LuClI not just for CFML related things

- We can run any command in a pipeline
- linting, formatting, and other tools in different contentxt
- Fast startup, since it doesnt need to download anything
- Use one-shot LuCLI commands in automation pipelines
- Prewarm runtime artifacts to reduce startup latency  `lucli server start --prewarm`
- Validate environment-specific configuration with `--dry-run`
- Use env in .lucli files to select different settings for dev, staging, and prod

<!-- two-col -->

``` config.lucli
#only do this in production!
#@env:prod
server start --prewarm
#@end

server start --env  #env:LUCLI_ENV#
```
---

# CI/CD integration story (cont.)

- docker images in `markdrew/lucli` on dockerhub
- can be used in pipelines or actions to run lucli commands
- pre-built with bitbucket and linter. 
- BYO modules, or build your own docker image with your modules pre-installed

--- 

# You thought you got away with it huh?

- of course it does AI. 

---

# AI integration

- `lucli ai` 
- `lucli ai config` - install and configure different API providers and models
- `lucli ai prompt` - interactive chat with AI model
- Can pass context and rules etc. 
[Demo](vscode://file/Users/markdrew/Code/Demos/cfcamp2026/lucli/code/ai.lucli)

> Speaker note: LuCLI is a great tool for managing Lucee servers and running CFML code, but it can also be used to integrate with AI services like OpenAI's GPT models. This allows developers to build intelligent applications that can understand and generate natural language.


 <!-- two-col -->
<img src="/img/marvin.webp" width="400" style="margin: 0 auto; display: block;" />

---

## AI integration

<!-- hl: 1-4,6, 8,9,10,11-->
```
ai config add --class lucee.runtime.ai.openai.OpenAIEngine \
        --model gpt-4o --secret-key #secret:OPEN_AI_LUCLI_KEY# \
        --message "Keep all answers as short as possible" \
        --type openai --name OpenAI --quiet

ai list

ai prompt --endpoint OpenAI \
          --prompt "Write a LuCLI module that prints 'Hello World' and the current date and time"
          --system @./allmyRules.md \
          --rules-folder ../../../.cursor/rules/ 
```

<!--
# ai prompt \
#         --endpoint OpenAI \
#         --system @./pr_review_prompt.md \
#         --rules-folder ../../../.cursor/rules/ \
#         --text @./out/pr_context.json \
#         --output-file ./out/pr_report.md \
#         --force
-->


---
## White-label functionality

- Build branded binaries using LuCLI build-time branding properties
- Customize binary name, prompt prefix, display name, home directory, and banner
- Ship product-specific CLIs from a shared LuCLI core
- (launcher script) + (LuCLI shaded JAR) + (bundled module files) + (branding config) = PROFIT!
- CFWheels with `wheels`
- Markspresso with `markspresso`
- Delivered as brew formula, or as a downloadable binary for Mac, Linux, and Windows


<!-- two-col -->
<img src="/img/white-label.png" width="400" style="margin: 0 auto; display: block;" />


> Speaker note: LuCLI can be used to create branded CLIs for your products, allowing you to ship a consistent command-line experience to your users.

> Speaker note: This is great for creating products without having to even talk about CFML, but still have the power of Lucee and CFML under the hood.

--- 

## But there is more!

- `lucli system` - system information and diagnostics and backups
- Env selection in lucli files. 
- Run as a daemon
- Parrot! 🦜
- More modules (Lint, Formatter, bitbucket)
- It's Open Source! - Help us make it better!


---

## Closing
- LuCLI accelerates everyday CFML workflows
- One platform from local dev to team automation
- White-labeling enables distributable branded CLIs
- Q&A
- http://lucli.dev
- http://github.com/cybersonic/lucli-presentation
- ### Come to the session on Markspresso next! 

 <!-- two-col -->
<br>
<br>
<img src="/img/qr.png" width="400" style="margin: 0 auto; display: block;" />

