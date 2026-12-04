# tabnews-clone
Implementação do https://tabnews.com.br para o https://curso.dev

FastTrack

Carl Sagan

"Se você deseja fazer uma torta de maçã do zero, você deve, primeiro criar o universo."

node.js lts/hydrogen

.nvmrc

Wikipédia
Paralisia por análise (Analysis Paralysis)

npm init

code package.json
{
  "name": "tabnews-clone",
  "version": "1.0.0",
  "description": "Implementação do https://tabnews.com.br para o https://curso.dev",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
  },
  "author": "";
  "license": "MIT",
  "dependecies": {
    "next": "^13.1.6",
    "react": "^18.2.0",
    "react-dom": "18.2.0"
  }
}

Ambientes:
- Desenvolvimento
  - React.js
  - Next.js 13 By Vercel (FrameWork/WebHost)
    - Bringing the power of full-stack to the frontend
- Produção

@GeovaRS ➜ /workspaces/tabnews-clone (main) $ npm init
This utility will walk you through creating a package.json file.
It only covers the most common items, and tries to guess sensible defaults.

See `npm help init` for definitive documentation on these fields and exactly what they do.

Use `npm install <pkg>` afterwards to install a package and save it as a dependency in the package.json file.

Press ^C at any time to quit.
package name: (tabnews-clone) 
version: (1.0.0) 
description: Implementação do https://tabnews.com.br para o https://curso.dev
entry point: (index.js) 
test command: echo "Error: no test specified"&& exit 1"
git repository: (https://github.com/GeovaRS/tabnews-clone) 
keywords: TabNews-Clone
author: GeovaRS
license: (ISC) MIT
type: (commonjs) 
About to write to /workspaces/tabnews-clone/package.json:

{
  "name": "tabnews-clone",
  "version": "1.0.0",
  "description": "Implementação do https://tabnews.com.br para o https://curso.dev",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\"&& exit 1\""
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/GeovaRS/tabnews-clone.git"
  },
  "keywords": [
    "TabNews-Clone"
  ],
  "author": "GeovaRS",
  "license": "MIT",
  "type": "commonjs",
  "bugs": {
    "url": "https://github.com/GeovaRS/tabnews-clone/issues"
  },
  "homepage": "https://github.com/GeovaRS/tabnews-clone#readme"
}


Is this OK? (yes) 
@GeovaRS ➜ /workspaces/tabnews-clone (main) $

@GeovaRS ➜ /workspaces/tabnews-clone (main) $ nvm

Node Version Manager (v0.40.8)

Note: <version> refers to any version-like string nvm understands. This includes:
  - full or partial version numbers, starting with an optional "v" (0.10, v0.1.2, v1)
  - default (built-in) aliases: node, stable, unstable, iojs, system
  - custom aliases you define with `nvm alias foo`

 Any options that produce colorized output should respect the `--no-colors` option.

Usage:
  nvm --help                                  Show this message
    --no-colors                               Suppress colored output
  nvm --version                               Print out the installed version of nvm
  nvm install [<version>]                     Download and install a <version>. Uses .nvmrc if version is omitted; otherwise errors.
   The following optional arguments, if provided, must appear directly after `nvm install`:
    -s                                        Skip binary download, install from source only.
    -b                                        Skip source download, install from binary only.
                                              (set NVM_NO_SOURCE_FALLBACK=1 to make this the default for every install)
    --reinstall-packages-from=<version>       When installing, reinstall packages installed in <node|iojs|node version number>
    --lts                                     When installing, only select from LTS (long-term support) versions
    --lts=<LTS name>                          When installing, only select from versions for a specific LTS line
    --skip-default-packages                   When installing, skip the default-packages file if it exists
    --latest-npm                              After installing, attempt to upgrade to the latest working npm on the given node version
    --no-progress                             Disable the progress bar on any downloads
    --offline                                 Install from cache only, without downloading anything
    --alias=<name>                            After installing, set the alias specified to the version specified. (same as: nvm alias <name> <version>)
    --default                                 After installing, set default alias to the version specified. (same as: nvm alias default <version>)
    --save                                    After installing, write the specified version to .nvmrc
  nvm uninstall <version>                     Uninstall a version
  nvm uninstall --lts                         Uninstall using automatic LTS (long-term support) alias `lts/*`, if available.
  nvm uninstall --lts=<LTS name>              Uninstall using automatic alias for provided LTS line, if available.
  nvm use [current | <version>]               Modify PATH to use <version>. Uses .nvmrc if version is omitted; otherwise errors.
   The following optional arguments, if provided, must appear directly after `nvm use`:
    --silent                                  Silences stdout/stderr output
    --lts                                     Uses automatic LTS (long-term support) alias `lts/*`, if available.
    --lts=<LTS name>                          Uses automatic alias for provided LTS line, if available.
    --save                                    Writes the specified version to .nvmrc.
  nvm exec [current | <version>] [<command>]  Run <command> on <version>. Uses .nvmrc if version is omitted; otherwise errors.
   The following optional arguments, if provided, must appear directly after `nvm exec`:
    --silent                                  Silences stdout/stderr output
    --lts                                     Uses automatic LTS (long-term support) alias `lts/*`, if available.
    --lts=<LTS name>                          Uses automatic alias for provided LTS line, if available.
  nvm run [current | <version>] [<args>]      Run `node` on <version> with <args> as arguments. Uses .nvmrc if version is omitted; otherwise errors.
   The following optional arguments, if provided, must appear directly after `nvm run`:
    --silent                                  Silences stdout/stderr output
    --lts                                     Uses automatic LTS (long-term support) alias `lts/*`, if available.
    --lts=<LTS name>                          Uses automatic alias for provided LTS line, if available.
  nvm current                                 Display the active node version (resolved via $PATH; not affected by .nvmrc).
  nvm ls [<version>]                          List installed versions, matching a given <version> if provided
    --no-colors                               Suppress colored output
    --no-alias                                Suppress `nvm alias` output
  nvm ls-remote [<version>]                   List remote versions available for install, matching a given <version> if provided
    --lts                                     When listing, only show LTS (long-term support) versions
    --lts=<LTS name>                          When listing, only show versions for a specific LTS line
    --no-colors                               Suppress colored output
  nvm version <version>                       Resolve the given description to a single local version
  nvm version-remote <version>                Resolve the given description to a single remote version
    --lts                                     When listing, only select from LTS (long-term support) versions
    --lts=<LTS name>                          When listing, only select from versions for a specific LTS line
  nvm deactivate                              Undo effects of `nvm` on current shell
    --silent                                  Silences stdout/stderr output
  nvm alias [<pattern>]                       Show all aliases beginning with <pattern>
    --no-colors                               Suppress colored output
  nvm alias <name> <version>                  Set an alias named <name> pointing to <version>
  nvm unalias <name>                          Deletes the alias named <name>
  nvm install-latest-npm                      Attempt to upgrade to the latest working `npm` on the current node version
  nvm reinstall-packages <version>            Reinstall global `npm` packages contained in <version> to current version
  nvm unload                                  Unload `nvm` from shell
  nvm which [current | <version>]             Display path to installed node version. Uses .nvmrc if version is omitted; otherwise errors.
    --silent                                  Silences stdout/stderr output when a version is omitted
  nvm cache dir                               Display path to the cache directory for nvm
  nvm cache clear                             Empty cache directory for nvm
  nvm set-colors [<color codes>]              Set five text colors using format "yMeBg". Available when supported.
                                               Initial colors are:
                                                  bygre
                                               Color codes:
                                                r/R = red / bold red
                                                g/G = green / bold green
                                                b/B = blue / bold blue
                                                c/C = cyan / bold cyan
                                                m/M = magenta / bold magenta
                                                y/Y = yellow / bold yellow
                                                k/K = black / bold black
                                                e/W = light grey / white
Example:
  nvm install 8.0.0                     Install a specific version number
  nvm use 8.0                           Use the latest available 8.0.x release
  nvm run 6.10.3 app.js                 Run app.js using node 6.10.3
  nvm exec 4.8.3 node app.js            Run `node app.js` with the PATH pointing to node 4.8.3
  nvm alias default 8.1.0               Set default node version on a shell
  nvm alias default node                Always default to the latest available node version on a shell

  nvm install node                      Install the latest available version
  nvm use node                          Use the latest version
  nvm install --lts                     Install the latest LTS version
  nvm use --lts                         Use the latest LTS version

  nvm set-colors cgYmW                  Set text colors to cyan, green, bold yellow, magenta, and white

Note:
  to remove, delete, or uninstall nvm - just remove the `$NVM_DIR` folder (usually `~/.nvm`)

@GeovaRS ➜ /workspaces/tabnews-clone (main) $ nvm use lts/hydrogen
N/A: version "lts/hydrogen -> v18.20.8" is not yet installed.

You need to run `nvm install lts/hydrogen` to install and use it.
@GeovaRS ➜ /workspaces/tabnews-clone (main) $ nvm install lts/hydrogen
Downloading and installing node v18.20.8...
Downloading https://nodejs.org/dist/v18.20.8/node-v18.20.8-linux-x64.tar.xz...
################################################################################################ 100.0%
Computing checksum with sha256sum
Checksums matched!
Now using node v18.20.8 (npm v10.8.2)
@GeovaRS ➜ /workspaces/tabnews-clone (main) $ nvm use lts/hydrogen
Now using node v18.20.8 (npm v10.8.2)
@GeovaRS ➜ /workspaces/tabnews-clone (main) $ 

@GeovaRS ➜ /workspaces/tabnews-clone (main) $ node -v
v18.20.8
@GeovaRS ➜ /workspaces/tabnews-clone (main) $ npm -v
10.8.2
@GeovaRS ➜ /workspaces/tabnews-clone (main) $ 

@GeovaRS ➜ /workspaces/tabnews-clone (main) $ npm install next@13.1.6

added 17 packages, and audited 18 packages in 16s

3 packages are looking for funding
  run `npm fund` for details

2 vulnerabilities (1 high, 1 critical)

To address all issues (including breaking changes), run:
  npm audit fix --force

Run `npm audit` for details.
@GeovaRS ➜ /workspaces/tabnews-clone (main) $ 

@GeovaRS ➜ /workspaces/tabnews-clone (main) $ npm install react@18.2.0
npm warn ERESOLVE overriding peer dependency
npm warn While resolving: tabnews-clone@1.0.0
npm warn Found: react@18.3.1
npm warn node_modules/react
npm warn   peer react@"^18.2.0" from next@13.1.6
npm warn   node_modules/next
npm warn     next@"^13.1.6" from the root project
npm warn   3 more (react-dom, styled-jsx, the root project)
npm warn
npm warn Could not resolve dependency:
npm warn peer react@"^18.3.1" from react-dom@18.3.1
npm warn node_modules/react-dom
npm warn   peer react-dom@"^18.2.0" from next@13.1.6
npm warn   node_modules/next

added 1 package, changed 1 package, and audited 19 packages in 7s

3 packages are looking for funding
  run `npm fund` for details

2 vulnerabilities (1 high, 1 critical)

To address all issues (including breaking changes), run:
  npm audit fix --force

Run `npm audit` for details.
@GeovaRS ➜ /workspaces/tabnews-clone (main) $ npm install react-dom@18.2.0

changed 1 package, and audited 19 packages in 4s

3 packages are looking for funding
  run `npm fund` for details

2 vulnerabilities (1 high, 1 critical)

To address all issues (including breaking changes), run:
  npm audit fix --force

Run `npm audit` for details.
@GeovaRS ➜ /workspaces/tabnews-clone (main) $

@GeovaRS ➜ /workspaces/tabnews-clone (main) $ npm audit fix --force
npm warn using --force Recommended protections disabled.
npm warn audit Updating next to 16.5.0, which is a SemVer major change.

added 9 packages, removed 2 packages, changed 6 packages, and audited 26 packages in 26s

6 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
@GeovaRS ➜ /workspaces/tabnews-clone (main) $ 

Protocolos

HTTP HyperText Transfer Protocol

FTP File Transfer Protocol

SMTP Simple Mail Transfer Protocol

TCP Transfer Control, Protocol
Error Recovering

IP Internet Protocol

UDP User Datagram Protocol (Muito usado em Jogos MultiPlayer OnLine)

geckos.io (UDP)
socket.io (TCP)

npm run dev

@GeovaRS ➜ /workspaces/tabnews-clone (main) $ npm run dev

> tabnews-clone@1.0.0 dev
> next dev

▲ Next.js 16.5.0 (Turbopack)
- Local:         http://localhost:3000
- Network:       http://10.0.2.16:3000
✓ Ready in 424ms
⚠ React 18 support is deprecated in Next.js 16 and will be removed in Next.js 17. Please upgrade to React 19. Learn more: https://nextjs.org/docs/messages/react-version
✓ Running next.config took 118ms
Attention: Next.js now collects completely anonymous telemetry regarding usage.
This information is used to shape Next.js' roadmap and prioritize features.
You can learn more, including how to opt-out if you'd not like to participate in this anonymous program, by visiting the following URL:
https://nextjs.org/telemetry

Error: > Couldn't find any `pages` or `app` directory. Please create one under the project root
    at ignore-listed frames

@GeovaRS ➜ /workspaces/tabnews-clone (main) $

clear
ctrl + l

code pages/index.js

@GeovaRS ➜ /workspaces/tabnews-clone (main) $ npm run dev

> tabnews-clone@1.0.0 dev
> next dev

▲ Next.js 16.5.0 (Turbopack)
- Local:         http://localhost:3000
- Network:       http://10.0.2.16:3000
✓ Ready in 301ms
⚠ React 18 support is deprecated in Next.js 16 and will be removed in Next.js 17. Please upgrade to React 19. Learn more: https://nextjs.org/docs/messages/react-version
✓ Running next.config took 43ms

✓ Generated AGENTS.md for AI agents. Set `agentRules: false` in next.config to disable.
✓ Generated upgrade instructions in AGENTS.md. Set `experimental.agentUpgrade: false` in next.config to disable.
 GET / 500 in 259ms (next.js: 181ms, application-code: 78ms)
[browser] Uncaught Error: ./pages/index.js
Error: Specified module format (CommonJs) is not matching the module format of the source code (EcmaScript Modules)
The CommonJs module format was specified in the package.json that is affecting this source file or by using an special extension, but Ecmascript import/export syntax is used in the source code.
The module was automatically converted to an EcmaScript module, but that is in conflict with the specified module format. Either change the "type" field in the package.json or replace EcmaScript import/export syntax with CommonJs syntas in the source file.
In some cases EcmaScript import/export syntax is added by an transform and isn't actually part of the source code. In these cases revisit transformation options to inject the correct syntax.


[browser] ./pages/index.js
Error: Specified module format (CommonJs) is not matching the module format of the source code (EcmaScript Modules)
The CommonJs module format was specified in the package.json that is affecting this source file or by using an special extension, but Ecmascript import/export syntax is used in the source code.
The module was automatically converted to an EcmaScript module, but that is in conflict with the specified module format. Either change the "type" field in the package.json or replace EcmaScript import/export syntax with CommonJs syntas in the source file.
In some cases EcmaScript import/export syntax is added by an transform and isn't actually part of the source code. In these cases revisit transformation options to inject the correct syntax. 
[browser] ./pages/index.js
Error: Specified module format (CommonJs) is not matching the module format of the source code (EcmaScript Modules)
The CommonJs module format was specified in the package.json that is affecting this source file or by using an special extension, but Ecmascript import/export syntax is used in the source code.
The module was automatically converted to an EcmaScript module, but that is in conflict with the specified module format. Either change the "type" field in the package.json or replace EcmaScript import/export syntax with CommonJs syntas in the source file.
In some cases EcmaScript import/export syntax is added by an transform and isn't actually part of the source code. In these cases revisit transformation options to inject the correct syntax. 
[browser] ./pages/index.js
Error: Specified module format (CommonJs) is not matching the module format of the source code (EcmaScript Modules)
The CommonJs module format was specified in the package.json that is affecting this source file or by using an special extension, but Ecmascript import/export syntax is used in the source code.
The module was automatically converted to an EcmaScript module, but that is in conflict with the specified module format. Either change the "type" field in the package.json or replace EcmaScript import/export syntax with CommonJs syntas in the source file.
In some cases EcmaScript import/export syntax is added by an transform and isn't actually part of the source code. In these cases revisit transformation options to inject the correct syntax. 
[browser] ./pages/index.js
Error: Specified module format (CommonJs) is not matching the module format of the source code (EcmaScript Modules)
The CommonJs module format was specified in the package.json that is affecting this source file or by using an special extension, but Ecmascript import/export syntax is used in the source code.
The module was automatically converted to an EcmaScript module, but that is in conflict with the specified module format. Either change the "type" field in the package.json or replace EcmaScript import/export syntax with CommonJs syntas in the source file.
In some cases EcmaScript import/export syntax is added by an transform and isn't actually part of the source code. In these cases revisit transformation options to inject the correct syntax. 
[browser] ./pages/index.js
Error: Specified module format (CommonJs) is not matching the module format of the source code (EcmaScript Modules)
The CommonJs module format was specified in the package.json that is affecting this source file or by using an special extension, but Ecmascript import/export syntax is used in the source code.
The module was automatically converted to an EcmaScript module, but that is in conflict with the specified module format. Either change the "type" field in the package.json or replace EcmaScript import/export syntax with CommonJs syntas in the source file.
In some cases EcmaScript import/export syntax is added by an transform and isn't actually part of the source code. In these cases revisit transformation options to inject the correct syntax. 
 GET / 500 in 10ms (next.js: 3ms, application-code: 7ms)
[browser] Uncaught Error: ./pages/index.js
Error: Specified module format (CommonJs) is not matching the module format of the source code (EcmaScript Modules)
The CommonJs module format was specified in the package.json that is affecting this source file or by using an special extension, but Ecmascript import/export syntax is used in the source code.
The module was automatically converted to an EcmaScript module, but that is in conflict with the specified module format. Either change the "type" field in the package.json or replace EcmaScript import/export syntax with CommonJs syntas in the source file.
In some cases EcmaScript import/export syntax is added by an transform and isn't actually part of the source code. In these cases revisit transformation options to inject the correct syntax.


[browser] ./pages/index.js
Error: Specified module format (CommonJs) is not matching the module format of the source code (EcmaScript Modules)
The CommonJs module format was specified in the package.json that is affecting this source file or by using an special extension, but Ecmascript import/export syntax is used in the source code.
The module was automatically converted to an EcmaScript module, but that is in conflict with the specified module format. Either change the "type" field in the package.json or replace EcmaScript import/export syntax with CommonJs syntas in the source file.
In some cases EcmaScript import/export syntax is added by an transform and isn't actually part of the source code. In these cases revisit transformation options to inject the correct syntax. 
[browser] ./pages/index.js
Error: Specified module format (CommonJs) is not matching the module format of the source code (EcmaScript Modules)
The CommonJs module format was specified in the package.json that is affecting this source file or by using an special extension, but Ecmascript import/export syntax is used in the source code.
The module was automatically converted to an EcmaScript module, but that is in conflict with the specified module format. Either change the "type" field in the package.json or replace EcmaScript import/export syntax with CommonJs syntas in the source file.
In some cases EcmaScript import/export syntax is added by an transform and isn't actually part of the source code. In these cases revisit transformation options to inject the correct syntax. 
[browser] ./pages/index.js
Error: Specified module format (CommonJs) is not matching the module format of the source code (EcmaScript Modules)
The CommonJs module format was specified in the package.json that is affecting this source file or by using an special extension, but Ecmascript import/export syntax is used in the source code.
The module was automatically converted to an EcmaScript module, but that is in conflict with the specified module format. Either change the "type" field in the package.json or replace EcmaScript import/export syntax with CommonJs syntas in the source file.
In some cases EcmaScript import/export syntax is added by an transform and isn't actually part of the source code. In these cases revisit transformation options to inject the correct syntax. 
[browser] ./pages/index.js
Error: Specified module format (CommonJs) is not matching the module format of the source code (EcmaScript Modules)
The CommonJs module format was specified in the package.json that is affecting this source file or by using an special extension, but Ecmascript import/export syntax is used in the source code.
The module was automatically converted to an EcmaScript module, but that is in conflict with the specified module format. Either change the "type" field in the package.json or replace EcmaScript import/export syntax with CommonJs syntas in the source file.
In some cases EcmaScript import/export syntax is added by an transform and isn't actually part of the source code. In these cases revisit transformation options to inject the correct syntax. 
 GET / 500 in 9ms (next.js: 2ms, application-code: 7ms)
[browser] Uncaught Error: ./pages/index.js
Error: Specified module format (CommonJs) is not matching the module format of the source code (EcmaScript Modules)
The CommonJs module format was specified in the package.json that is affecting this source file or by using an special extension, but Ecmascript import/export syntax is used in the source code.
The module was automatically converted to an EcmaScript module, but that is in conflict with the specified module format. Either change the "type" field in the package.json or replace EcmaScript import/export syntax with CommonJs syntas in the source file.
In some cases EcmaScript import/export syntax is added by an transform and isn't actually part of the source code. In these cases revisit transformation options to inject the correct syntax.


[browser] ./pages/index.js
Error: Specified module format (CommonJs) is not matching the module format of the source code (EcmaScript Modules)
The CommonJs module format was specified in the package.json that is affecting this source file or by using an special extension, but Ecmascript import/export syntax is used in the source code.
The module was automatically converted to an EcmaScript module, but that is in conflict with the specified module format. Either change the "type" field in the package.json or replace EcmaScript import/export syntax with CommonJs syntas in the source file.
In some cases EcmaScript import/export syntax is added by an transform and isn't actually part of the source code. In these cases revisit transformation options to inject the correct syntax. 
[browser] ./pages/index.js
Error: Specified module format (CommonJs) is not matching the module format of the source code (EcmaScript Modules)
The CommonJs module format was specified in the package.json that is affecting this source file or by using an special extension, but Ecmascript import/export syntax is used in the source code.
The module was automatically converted to an EcmaScript module, but that is in conflict with the specified module format. Either change the "type" field in the package.json or replace EcmaScript import/export syntax with CommonJs syntas in the source file.
In some cases EcmaScript import/export syntax is added by an transform and isn't actually part of the source code. In these cases revisit transformation options to inject the correct syntax. 
[browser] ./pages/index.js
Error: Specified module format (CommonJs) is not matching the module format of the source code (EcmaScript Modules)
The CommonJs module format was specified in the package.json that is affecting this source file or by using an special extension, but Ecmascript import/export syntax is used in the source code.
The module was automatically converted to an EcmaScript module, but that is in conflict with the specified module format. Either change the "type" field in the package.json or replace EcmaScript import/export syntax with CommonJs syntas in the source file.
In some cases EcmaScript import/export syntax is added by an transform and isn't actually part of the source code. In these cases revisit transformation options to inject the correct syntax. 
[browser] ./pages/index.js
Error: Specified module format (CommonJs) is not matching the module format of the source code (EcmaScript Modules)
The CommonJs module format was specified in the package.json that is affecting this source file or by using an special extension, but Ecmascript import/export syntax is used in the source code.
The module was automatically converted to an EcmaScript module, but that is in conflict with the specified module format. Either change the "type" field in the package.json or replace EcmaScript import/export syntax with CommonJs syntas in the source file.
In some cases EcmaScript import/export syntax is added by an transform and isn't actually part of the source code. In these cases revisit transformation options to inject the correct syntax. 
[browser] ./pages/index.js
Error: Specified module format (CommonJs) is not matching the module format of the source code (EcmaScript Modules)
The CommonJs module format was specified in the package.json that is affecting this source file or by using an special extension, but Ecmascript import/export syntax is used in the source code.
The module was automatically converted to an EcmaScript module, but that is in conflict with the specified module format. Either change the "type" field in the package.json or replace EcmaScript import/export syntax with CommonJs syntas in the source file.
In some cases EcmaScript import/export syntax is added by an transform and isn't actually part of the source code. In these cases revisit transformation options to inject the correct syntax. 
[browser] ./pages/index.js
Error: Specified module format (CommonJs) is not matching the module format of the source code (EcmaScript Modules)
The CommonJs module format was specified in the package.json that is affecting this source file or by using an special extension, but Ecmascript import/export syntax is used in the source code.
The module was automatically converted to an EcmaScript module, but that is in conflict with the specified module format. Either change the "type" field in the package.json or replace EcmaScript import/export syntax with CommonJs syntas in the source file.
In some cases EcmaScript import/export syntax is added by an transform and isn't actually part of the source code. In these cases revisit transformation options to inject the correct syntax. 
✓ Compiled in 20ms
⚠ Fast Refresh had to perform a full reload due to a runtime error.
 GET / 200 in 45ms (next.js: 25ms, application-code: 20ms)
 GET / 200 in 5ms (next.js: 0.9ms, application-code: 4ms)
✓ Compiled in 10ms
✓ Compiled in 3ms
✓ Compiled in 4ms
 GET / 200 in 15ms (next.js: 8ms, application-code: 7ms)
^C

@GeovaRS ➜ /workspaces/tabnews-clone (main) $ 

https://improved-happiness-xxr99xp5qv3gjx.github.dev/