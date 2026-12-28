# MCP 2026-07-28 Stateless Conformance

[![conformance](https://github.com/Neeeophytee/mcp-stateless-conformance/actions/workflows/conformance.yml/badge.svg)](https://github.com/Neeeophytee/mcp-stateless-conformance/actions/workflows/conformance.yml)
[![spec](https://img.shields.io/badge/MCP%20spec-2026--07--28-6E56CF)](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
[![conformant](https://img.shields.io/badge/conformant-495%20of%205792%20probed-2EA043)](#-fully-conformant-495)
[![corpus](https://img.shields.io/badge/corpus-9794%20servers-0969DA)](servers.json)
[![PRs welcome](https://img.shields.io/badge/PRs-add%20your%20server-8250DF)](CONTRIBUTING.md)
[![r/webafterai](https://img.shields.io/badge/reddit-r%2Fwebafterai-FF4500?logo=reddit&logoColor=white)](https://reddit.com/r/webafterai)
[![newsletter](https://img.shields.io/badge/newsletter-subscribe-FF6719?logo=substack&logoColor=white)](https://webafterai.substack.com/)

Machine-checked conformance of public MCP servers against the
[2026-07-28 specification](https://modelcontextprotocol.io/specification/2026-07-28/changelog).

Every cell below is the result of an HTTP request made against the live endpoint.
No self-reported badges, no vendor claims. Re-run it yourself:

```bash
node conformance.mjs servers.json results.jsonl
```

**Probed:** 2026-12-28T15:32:17.002Z · **Corpus:** 9794 remote servers from the official MCP registry

## Scoreboard

| Verdict | Count | Share |
| --- | ---: | ---: |
| ✅ Fully conformant | **495** | 5.1% |
| 🟡 Implements `server/discover`, fails ≥1 MUST | 1437 | 14.7% |
| 🟠 Answers cold requests, no 2026 surface | 1116 | 11.4% |
| 🔴 Legacy stateful | 2744 | 28.0% |
| 🔒 Auth-gated (not probeable) | 2378 | 24.3% |
| 🔌 Deprecated HTTP+SSE transport (not probed) | 447 | 4.6% |
| ⚫ Unreachable | 1177 | 12.0% |

Of **5792** servers that answered an unauthenticated request,
**495** (8.5%) fully conform.

> **Read the server count with care.** The 1932 servers with any
> 2026 surface come from **487 operators**, and the
> 495 conformant ones from **359 operators**. One vendor may deploy the
> same codebase to many endpoints. Operator count is the honest adoption signal.

### By operator

| Operator | Servers with 2026 surface | Fully conformant |
| --- | ---: | ---: |
| `io.github.cyanheads` | 71 | 71 |
| `io.github.jdhart81` | 30 | 30 |
| `com.daedalmap` | 14 | 14 |
| `com.roxyapi` | 13 | 13 |
| `io.github.nyuchi` | 3 | 3 |
| `io.github.SidneyBissoli` | 3 | 3 |
| `io.github.stillmarcus24` | 3 | 3 |
| `io.agentage` | 2 | 2 |
| `io.github.adewale` | 2 | 2 |
| `io.github.eamwhite1` | 2 | 2 |
| `io.github.FoundryNet` | 2 | 2 |
| `io.github.paulieb89` | 2 | 2 |
| `io.github.revolist` | 2 | 2 |
| `io.github.beepboop2025` | 2 | 1 |
| `io.github.vybenetwork` | 2 | 1 |
| `ac.inference.sh` | 1 | 1 |
| `ai.analyticslegends` | 1 | 1 |
| `ai.chinamarketing` | 1 | 1 |
| `ai.cueframe` | 1 | 1 |
| `ai.dreamlit` | 1 | 1 |
| `ai.genomicintelligence` | 1 | 1 |
| `ai.finestructure` | 1 | 1 |
| `ai.justdomain` | 1 | 1 |
| `ai.enyal` | 1 | 1 |
| `ai.keenable` | 1 | 1 |
| `ai.foura` | 1 | 1 |
| `ai.dsght` | 1 | 1 |
| `ai.modulos` | 1 | 1 |
| `ai.nexez` | 1 | 1 |
| `ai.nowen` | 1 | 1 |
| `ai.ohmyfin` | 1 | 1 |
| `ai.pubfi` | 1 | 1 |
| `ai.promptarch` | 1 | 1 |
| `ai.offerhopper.mcp` | 1 | 1 |
| `ai.popdot` | 1 | 1 |
| `ai.robomart` | 1 | 1 |
| `ai.muffed` | 1 | 1 |
| `ai.revuo` | 1 | 1 |
| `ai.signal8` | 1 | 1 |
| `ai.tokenarcade` | 1 | 1 |
| `ai.workingmemory` | 1 | 1 |
| `app.himalayas` | 1 | 1 |
| `app.opendealer` | 1 | 1 |
| `ai.wubble` | 1 | 1 |
| `app.evlek` | 1 | 1 |
| `app.fluentive` | 1 | 1 |
| `app.racecalendar` | 1 | 1 |
| `app.spoonjoy` | 1 | 1 |
| `app.tradeit` | 1 | 1 |
| `app.sallim` | 1 | 1 |
| `app.onehaus` | 1 | 1 |
| `app.saber.mcp` | 1 | 1 |
| `app.trustydata` | 1 | 1 |
| `at.memebo` | 1 | 1 |
| `au.com.rtopacks` | 1 | 1 |
| `au.com.cameronwilson.camfeed` | 1 | 1 |
| `ar.energetica` | 1 | 1 |
| `by.authorized` | 1 | 1 |
| `build.exascale` | 1 | 1 |
| `au.com.totalparks` | 1 | 1 |
| `bio.atlarium` | 1 | 1 |
| `br.com.brasilnfe` | 1 | 1 |
| `cat.2022` | 1 | 1 |
| `build.naru` | 1 | 1 |
| `ca.veilpoint` | 1 | 1 |
| `cloud.dchub` | 1 | 1 |
| `co.ainumbers` | 1 | 1 |
| `cloud.nttzen.secdb` | 1 | 1 |
| `com.101soundboards` | 1 | 1 |
| `co.tempguru` | 1 | 1 |
| `ch.entscheidsuche` | 1 | 1 |
| `coach.marian` | 1 | 1 |
| `com.a2a2p` | 1 | 1 |
| `com.aidemos` | 1 | 1 |
| `com.apple-rag` | 1 | 1 |
| `com.appskyline` | 1 | 1 |
| `com.babyblueviper` | 1 | 1 |
| `com.besot` | 1 | 1 |
| `com.avnester.mcp` | 1 | 1 |
| `com.brokerchooser` | 1 | 1 |
| `com.bluepillow` | 1 | 1 |
| `com.citestamp` | 1 | 1 |
| `com.chartercaptain` | 1 | 1 |
| `com.chaiz` | 1 | 1 |
| `com.cloudflare.mcp` | 1 | 1 |
| `com.crosbynews` | 1 | 1 |
| `com.coverage-rights` | 1 | 1 |
| `com.contrastcyber` | 1 | 1 |
| `com.datahyena` | 1 | 1 |
| `com.devexpress` | 1 | 1 |
| `com.dimhour` | 1 | 1 |
| `com.entangleeq` | 1 | 1 |
| `com.ediscoverydecoder` | 1 | 1 |
| `com.examova` | 1 | 1 |
| `com.feode` | 1 | 1 |
| `com.feranor` | 1 | 1 |
| `com.epovest` | 1 | 1 |
| `com.framesail` | 1 | 1 |
| `com.followontours` | 1 | 1 |
| `com.geezerkeeper` | 1 | 1 |
| `com.gankdat` | 1 | 1 |
| `com.gleanmark` | 1 | 1 |
| `com.freqblog` | 1 | 1 |
| `com.gofrantic` | 1 | 1 |
| `com.holdingsintel` | 1 | 1 |
| `com.ivisa.www` | 1 | 1 |
| `com.imperioutils` | 1 | 1 |
| `com.lawstronaut` | 1 | 1 |
| `com.kitsdeals` | 1 | 1 |
| `com.krosos` | 1 | 1 |
| `com.koalcheck` | 1 | 1 |
| `com.kenwea.www` | 1 | 1 |
| `com.lightbringer` | 1 | 1 |
| `com.luneresearch` | 1 | 1 |
| `com.legalfournier` | 1 | 1 |
| `com.jobmojito` | 1 | 1 |
| `com.mart402` | 1 | 1 |
| `com.mandateshield` | 1 | 1 |
| `com.medusajs` | 1 | 1 |
| `com.mangoinventory` | 1 | 1 |
| `com.microsoft` | 1 | 1 |
| `com.meritvalue` | 1 | 1 |
| `com.myhairmailtools` | 1 | 1 |
| `com.multilocale` | 1 | 1 |
| `com.negativeev` | 1 | 1 |
| `com.noteboxd` | 1 | 1 |
| `com.ntop` | 1 | 1 |
| `com.newscatcherapi` | 1 | 1 |
| `com.obriym-crm` | 1 | 1 |
| `com.peek` | 1 | 1 |
| `com.petabloom` | 1 | 1 |
| `com.mycardfolio` | 1 | 1 |
| `com.programacionsiemens` | 1 | 1 |
| `com.predictionmarketspicks` | 1 | 1 |
| `com.quantum-expectations` | 1 | 1 |
| `com.qretro` | 1 | 1 |
| `com.senzing` | 1 | 1 |
| `com.rigorloop` | 1 | 1 |
| `com.scanmalware.mcp` | 1 | 1 |
| `com.seqbench` | 1 | 1 |
| `com.shipstatic` | 1 | 1 |
| `com.songstoyoureyes` | 1 | 1 |
| `com.smklog` | 1 | 1 |
| `com.skiplagged` | 1 | 1 |
| `com.somosvelora` | 1 | 1 |
| `com.spacexploration` | 1 | 1 |
| `com.spocont` | 1 | 1 |
| `com.sourcey` | 1 | 1 |
| `com.stayker` | 1 | 1 |
| `com.sponsorable` | 1 | 1 |
| `com.squirrelscan` | 1 | 1 |
| `com.storiesonboard` | 1 | 1 |
| `com.supovia` | 1 | 1 |
| `com.thedailysmark` | 1 | 1 |
| `com.teppek` | 1 | 1 |
| `com.thequietprotocol.www` | 1 | 1 |
| `com.tubechop` | 1 | 1 |
| `com.trailweights` | 1 | 1 |
| `com.tulimoa` | 1 | 1 |
| `com.unlistedinc` | 1 | 1 |
| `com.trainrouter` | 1 | 1 |
| `com.tipranks` | 1 | 1 |
| `com.usesideways` | 1 | 1 |
| `com.wikitolica` | 1 | 1 |
| `com.windowsforum` | 1 | 1 |
| `com.zyberno` | 1 | 1 |
| `com.xquik` | 1 | 1 |
| `com.worldairfares` | 1 | 1 |
| `com.viatsy` | 1 | 1 |
| `de.dm.mcp` | 1 | 1 |
| `dev.busymate` | 1 | 1 |
| `dev.e18e` | 1 | 1 |
| `dev.dnsdoctor` | 1 | 1 |
| `dev.marksiazon` | 1 | 1 |
| `dev.plugrail` | 1 | 1 |
| `dev.promplate` | 1 | 1 |
| `dev.nexbid` | 1 | 1 |
| `dev.svelte` | 1 | 1 |
| `dev.stitchapi` | 1 | 1 |
| `dev.turva` | 1 | 1 |
| `directory.nohumans` | 1 | 1 |
| `dev.stocklake` | 1 | 1 |
| `dev.zerm` | 1 | 1 |
| `dk.afbudsrejser` | 1 | 1 |
| `eco.reeco` | 1 | 1 |
| `eu.sirenic` | 1 | 1 |
| `fund.zooid` | 1 | 1 |
| `eu.tech.funding` | 1 | 1 |
| `eu.iban-test.www` | 1 | 1 |
| `fi.akkilahdot` | 1 | 1 |
| `fr.fixou` | 1 | 1 |
| `finance.shibui` | 1 | 1 |
| `games.moddable.tools` | 1 | 1 |
| `glass.cocktail` | 1 | 1 |
| `gl.parse` | 1 | 1 |
| `fr.synergieloc` | 1 | 1 |
| `io.911fund.skills` | 1 | 1 |
| `io.agent4` | 1 | 1 |
| `io.blockchainanalysis` | 1 | 1 |
| `fr.hypotheques-en-ligne` | 1 | 1 |
| `io.chainflip-broker` | 1 | 1 |
| `io.dropyour` | 1 | 1 |
| `io.github.0xDanielLopez` | 1 | 1 |
| `io.gamefork` | 1 | 1 |
| `io.genesisre` | 1 | 1 |
| `io.github.addychang` | 1 | 1 |
| `io.github.AKzar1el` | 1 | 1 |
| `io.github.aitrailblazer` | 1 | 1 |
| `io.github.africanmarketos591` | 1 | 1 |
| `io.github.AnthonyPuggs` | 1 | 1 |
| `io.github.amirdaraee` | 1 | 1 |
| `io.github.antoinedelorme` | 1 | 1 |
| `io.github.apollographql` | 1 | 1 |
| `io.github.arcadia-finance` | 1 | 1 |
| `io.github.asokore` | 1 | 1 |
| `io.github.astafford8488` | 1 | 1 |
| `io.github.barneywohl` | 1 | 1 |
| `io.github.bankstatemently` | 1 | 1 |
| `io.github.Clipform` | 1 | 1 |
| `io.github.clerk` | 1 | 1 |
| `io.github.codex-curator` | 1 | 1 |
| `io.github.clouatre-labs` | 1 | 1 |
| `io.github.creator35lwb-web` | 1 | 1 |
| `io.github.crossi-dev` | 1 | 1 |
| `io.github.coret` | 1 | 1 |
| `io.github.Damien829` | 1 | 1 |
| `io.github.Dahliyaal` | 1 | 1 |
| `io.github.disclose` | 1 | 1 |
| `io.github.daniel3303` | 1 | 1 |
| `io.github.dhamma-seeker` | 1 | 1 |
| `io.github.DrRataplan` | 1 | 1 |
| `io.github.epistemedeus` | 1 | 1 |
| `io.github.equilibrium-team` | 1 | 1 |
| `io.github.farestrabs` | 1 | 1 |
| `io.github.Embassy-of-the-Free-Mind` | 1 | 1 |
| `io.github.fetter-io` | 1 | 1 |
| `io.github.Fish-Tacos` | 1 | 1 |
| `io.github.France-Care` | 1 | 1 |
| `io.github.fmadore` | 1 | 1 |
| `io.github.fxmacrodata` | 1 | 1 |
| `io.github.gautamgb` | 1 | 1 |
| `io.github.getDynamoi` | 1 | 1 |
| `io.github.grzesir` | 1 | 1 |
| `io.github.greencore-solutions` | 1 | 1 |
| `io.github.HarleyCoops` | 1 | 1 |
| `io.github.hcompai` | 1 | 1 |
| `io.github.hail-hq` | 1 | 1 |
| `io.github.HEUSAI` | 1 | 1 |
| `io.github.hurcanNansen` | 1 | 1 |
| `io.github.iFan6oy` | 1 | 1 |
| `io.github.irmasemma` | 1 | 1 |
| `io.github.Iron-Mark` | 1 | 1 |
| `io.github.IDTitanium` | 1 | 1 |
| `io.github.JaviMaligno` | 1 | 1 |
| `io.github.imprezahost` | 1 | 1 |
| `io.github.JcJamet` | 1 | 1 |
| `io.github.jordantete` | 1 | 1 |
| `io.github.joelbarmettlerUZH` | 1 | 1 |
| `io.github.joshrotenberg` | 1 | 1 |
| `io.github.kansei-link` | 1 | 1 |
| `io.github.killbridge` | 1 | 1 |
| `io.github.keysersoft` | 1 | 1 |
| `io.github.kristof-sudo` | 1 | 1 |
| `io.github.koraykoylu` | 1 | 1 |
| `io.github.Kopaev` | 1 | 1 |
| `io.github.LE-VAI` | 1 | 1 |
| `io.github.linxule` | 1 | 1 |
| `io.github.LumiRx` | 1 | 1 |
| `io.github.liamohtee` | 1 | 1 |
| `io.github.MarshallBear1` | 1 | 1 |
| `io.github.mcpcentral-io` | 1 | 1 |
| `io.github.medprice-ai` | 1 | 1 |
| `io.github.meetclawdius` | 1 | 1 |
| `io.github.MikeyPetrillo` | 1 | 1 |
| `io.github.MLTCorp` | 1 | 1 |
| `io.github.nacrissi` | 1 | 1 |
| `io.github.nansen-ai` | 1 | 1 |
| `io.github.NellInc` | 1 | 1 |
| `io.github.nalegaluorg` | 1 | 1 |
| `io.github.nu-people` | 1 | 1 |
| `io.github.nulib` | 1 | 1 |
| `io.github.octoco-ltd` | 1 | 1 |
| `io.github.openaccountants` | 1 | 1 |
| `io.github.PayRam` | 1 | 1 |
| `io.github.Philongevity` | 1 | 1 |
| `io.github.PatrickPi1312` | 1 | 1 |
| `io.github.pixelvault-dev` | 1 | 1 |
| `io.github.privatelawattorneys` | 1 | 1 |
| `io.github.quotewise` | 1 | 1 |
| `io.github.rhein1` | 1 | 1 |
| `io.github.rationalbloks` | 1 | 1 |
| `io.github.re-port-flow` | 1 | 1 |
| `io.github.rezearcher` | 1 | 1 |
| `io.github.RightOnPar-LLC` | 1 | 1 |
| `io.github.rozetyp` | 1 | 1 |
| `io.github.saezbaldo` | 1 | 1 |
| `io.github.satohubai` | 1 | 1 |
| `io.github.santiment` | 1 | 1 |
| `io.github.seunghan91` | 1 | 1 |
| `io.github.subsquid-labs` | 1 | 1 |
| `io.github.tcador` | 1 | 1 |
| `io.github.TeamDev-IP` | 1 | 1 |
| `io.github.thyn-ai` | 1 | 1 |
| `io.github.timescale` | 1 | 1 |
| `io.github.tickadoo` | 1 | 1 |
| `io.github.troyhunt` | 1 | 1 |
| `io.github.UnityNodes` | 1 | 1 |
| `io.github.Vaquill-AI` | 1 | 1 |
| `io.github.tronsave` | 1 | 1 |
| `io.github.ValmoDev` | 1 | 1 |
| `io.github.Tomalarrrr` | 1 | 1 |
| `io.github.valuein` | 1 | 1 |
| `io.github.Vee3io` | 1 | 1 |
| `io.github.vbhjckfd` | 1 | 1 |
| `io.github.vhspace` | 1 | 1 |
| `io.github.WattCoin-Org` | 1 | 1 |
| `io.github.webweaver-nexus` | 1 | 1 |
| `io.github.wellknownmcp` | 1 | 1 |
| `io.github.WorldWeatherOnline` | 1 | 1 |
| `io.github.YugantM` | 1 | 1 |
| `io.github.wnsod` | 1 | 1 |
| `io.github.zemloai-ctrl` | 1 | 1 |
| `io.github.zation` | 1 | 1 |
| `io.mediawork` | 1 | 1 |
| `io.onchainagentintel` | 1 | 1 |
| `io.laraplugins` | 1 | 1 |
| `io.seaworthy` | 1 | 1 |
| `io.simplyscan` | 1 | 1 |
| `io.stablebaseline` | 1 | 1 |
| `io.tweekit` | 1 | 1 |
| `link.cyberelf.whetstone` | 1 | 1 |
| `it.taxcompass` | 1 | 1 |
| `net.andrii` | 1 | 1 |
| `lu.chathome` | 1 | 1 |
| `me.remem` | 1 | 1 |
| `me.ceki` | 1 | 1 |
| `net.programmes` | 1 | 1 |
| `org.americandefault` | 1 | 1 |
| `no.apier` | 1 | 1 |
| `online.sasame` | 1 | 1 |
| `no.restplass` | 1 | 1 |
| `org.bull-run` | 1 | 1 |
| `org.gdacs` | 1 | 1 |
| `org.wegtultrarich` | 1 | 1 |
| `pl.idfmetale` | 1 | 1 |
| `org.sovgrid` | 1 | 1 |
| `ru.activatedai` | 1 | 1 |
| `report.thales` | 1 | 1 |
| `ru.srezai` | 1 | 1 |
| `se.sistaminuten` | 1 | 1 |
| `ru.layero` | 1 | 1 |
| `sh.releases` | 1 | 1 |
| `site.chatgpt.jessesay.leadproof` | 1 | 1 |
| `site.chatgpt.larklaon.one-bad-idea` | 1 | 1 |
| `store.scvd` | 1 | 1 |
| `tech.ensotrade` | 1 | 1 |
| `tech.tessa` | 1 | 1 |
| `uk.co.flatscope` | 1 | 1 |
| `xyz.urbanplayground` | 1 | 1 |
| `io.github.pipeworx-io` | 1238 | 0 |
| `ai.trendsmcp` | 20 | 0 |
| `io.github.johnisanerd` | 18 | 0 |
| `io.github.mikerawsonnz` | 9 | 0 |
| `io.github.PrometheusAgency` | 8 | 0 |
| `io.usefulapi` | 7 | 0 |
| `dev.hatchloop` | 3 | 0 |
| `io.github.apifymcpfactory-droid` | 3 | 0 |
| `io.github.Cookient16` | 3 | 0 |
| `io.github.Wolfe-Jam` | 3 | 0 |
| `eu.madeinro` | 2 | 0 |
| `eu.mmatinca` | 2 | 0 |
| `io.github.ariffazil` | 2 | 0 |
| `io.github.dizzyvinci` | 2 | 0 |
| `io.github.gateio-dev` | 2 | 0 |
| `ai.childadhd` | 1 | 0 |
| `ai.childanxiety` | 1 | 0 |
| `ai.childpsychiatry` | 1 | 0 |
| `ai.gondola` | 1 | 0 |
| `ai.primateintelligence` | 1 | 0 |
| `ai.satoshidata` | 1 | 0 |
| `ai.rocketsloth` | 1 | 0 |
| `ai.thinkpattern` | 1 | 0 |
| `ai.teenanxiety` | 1 | 0 |
| `ai.teenpsychiatry` | 1 | 0 |
| `ai.teentherapy` | 1 | 0 |
| `ai.teenadhd` | 1 | 0 |
| `ai.villiers` | 1 | 0 |
| `app.getquieta` | 1 | 0 |
| `app.savedthat` | 1 | 0 |
| `at.designare` | 1 | 0 |
| `cloud.atatravel` | 1 | 0 |
| `com.apify` | 1 | 0 |
| `com.am-lich` | 1 | 0 |
| `com.alpinedataworks` | 1 | 0 |
| `com.bmcxiv` | 1 | 0 |
| `com.borisinc` | 1 | 0 |
| `com.changethisfile` | 1 | 0 |
| `com.datasignalslab` | 1 | 0 |
| `com.dapdip` | 1 | 0 |
| `com.doseedo` | 1 | 0 |
| `com.emorahealth` | 1 | 0 |
| `com.gribstream` | 1 | 0 |
| `com.globalsourcepartners` | 1 | 0 |
| `com.hergertsynthora` | 1 | 0 |
| `com.leewaystudio` | 1 | 0 |
| `com.johnsessentials` | 1 | 0 |
| `com.lowvyn` | 1 | 0 |
| `com.metricduck` | 1 | 0 |
| `com.naxytra` | 1 | 0 |
| `com.oldcarsdata` | 1 | 0 |
| `com.psychiatryforkids` | 1 | 0 |
| `com.printinglabs` | 1 | 0 |
| `com.server4agent` | 1 | 0 |
| `com.tallyfy` | 1 | 0 |
| `com.teamwork` | 1 | 0 |
| `com.stocklens` | 1 | 0 |
| `com.teenpsychiatry` | 1 | 0 |
| `com.trip1` | 1 | 0 |
| `dev.gemot` | 1 | 0 |
| `dev.desvela` | 1 | 0 |
| `de.netzhandwerker.energy` | 1 | 0 |
| `dev.paperdock` | 1 | 0 |
| `es.boletinclaro` | 1 | 0 |
| `events.belong` | 1 | 0 |
| `info.blocksize.mcp` | 1 | 0 |
| `io.apis` | 1 | 0 |
| `io.github.aatharva16` | 1 | 0 |
| `io.github.agenticempire` | 1 | 0 |
| `io.github.abenassi` | 1 | 0 |
| `io.github.avabuildsdata` | 1 | 0 |
| `io.github.AshutoshRaj97` | 1 | 0 |
| `io.github.artvepa80` | 1 | 0 |
| `io.github.basilalshukaili` | 1 | 0 |
| `io.github.benmilne-com` | 1 | 0 |
| `io.github.cnghockey` | 1 | 0 |
| `io.github.corsur` | 1 | 0 |
| `io.github.ContentWriterco` | 1 | 0 |
| `io.github.fashionmascherine-svg` | 1 | 0 |
| `io.github.easywebshop` | 1 | 0 |
| `io.github.getambr` | 1 | 0 |
| `io.github.hassanahashish-design` | 1 | 0 |
| `io.github.hebcal` | 1 | 0 |
| `io.github.incwo` | 1 | 0 |
| `io.github.isaacaskew` | 1 | 0 |
| `io.github.influqa` | 1 | 0 |
| `io.github.james-robson` | 1 | 0 |
| `io.github.iQuesta` | 1 | 0 |
| `io.github.JdPG23` | 1 | 0 |
| `io.github.kapoost` | 1 | 0 |
| `io.github.krasnoperov` | 1 | 0 |
| `io.github.LedgerProof` | 1 | 0 |
| `io.github.megabrainee` | 1 | 0 |
| `io.github.KincaidYang` | 1 | 0 |
| `io.github.oasdiff` | 1 | 0 |
| `io.github.Nikolife2016` | 1 | 0 |
| `io.github.Packrift` | 1 | 0 |
| `io.github.peterod99` | 1 | 0 |
| `io.github.parkragsterman` | 1 | 0 |
| `io.github.projecttron` | 1 | 0 |
| `io.github.rnwy` | 1 | 0 |
| `io.github.shawndei` | 1 | 0 |
| `io.github.sellrock-de` | 1 | 0 |
| `io.github.snehdhruv` | 1 | 0 |
| `io.github.sreichsbb-stack` | 1 | 0 |
| `io.github.Stackbilt-dev` | 1 | 0 |
| `io.github.Steven3265` | 1 | 0 |
| `io.github.sunholo-data` | 1 | 0 |
| `io.github.Timwal78` | 1 | 0 |
| `io.github.trip2g` | 1 | 0 |
| `io.github.veyvey45-eng` | 1 | 0 |
| `io.github.wrbtc` | 1 | 0 |
| `io.github.workopia` | 1 | 0 |
| `io.github.yaotsakpo` | 1 | 0 |
| `io.github.Whitemarmot` | 1 | 0 |
| `io.ledgerproofhq` | 1 | 0 |
| `llc.facet` | 1 | 0 |
| `me.untype` | 1 | 0 |
| `net.crawlora` | 1 | 0 |
| `news.geotone` | 1 | 0 |
| `net.honeylabs` | 1 | 0 |
| `live.max4` | 1 | 0 |
| `org.machupicchu` | 1 | 0 |
| `org.448c` | 1 | 0 |
| `rs.ferritin` | 1 | 0 |
| `ro.avizo` | 1 | 0 |
| `ru.zavod-stanki` | 1 | 0 |
| `xyz.twzrd.intel` | 1 | 0 |

## What each check means

| Check | Spec rule | Why it matters |
| --- | --- | --- |
| `server/discover` | major-3 | Servers **MUST** implement it. The single clearest 2026 marker. |
| Cold `tools/list` | major-2 | No `initialize` handshake, so a cold instance must answer request #1. |
| No session id | major-1 | `Mcp-Session-Id` is removed; its presence means sticky routing. |
| `resultType` | major-8 | All results **MUST** carry it. |
| `ttlMs`+`cacheScope` | minor-5 | List results **MUST** be cacheable. |
| `-32022` | minor-12 | Version mismatch **MUST** use `UnsupportedProtocolVersion`. |
| `-32020` | minor-4/12 | `Mcp-Method` header/body mismatch **MUST** be rejected. |

## ✅ Fully conformant (495)

| Server | `server/discover` | Cold `tools/list` | No session id | `resultType` | `ttlMs`+`cacheScope` | `-32022` | `-32020` |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `ac.inference.sh/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.analyticslegends/sap-analytics` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.chinamarketing/intelligence` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.cueframe/cueframe` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.dreamlit/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.dsght/public` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.enyal/enyal` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.finestructure/fine-structure` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.foura/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.genomicintelligence/genomic-intelligence` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.justdomain/just-domain` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.keenable/web-search` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.modulos/demo-booking` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.muffed/muffed` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.nexez/commerce` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.nowen/nowen` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.offerhopper.mcp/shopping-optimizer` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.ohmyfin/banking-intelligence` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.popdot/popdot-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.promptarch/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.pubfi/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.revuo/revuo` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.robomart/robomart` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.signal8/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.tokenarcade/tokenarcade` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.workingmemory/memory` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ai.wubble/audio` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `app.evlek/mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `app.fluentive/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `app.himalayas/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `app.onehaus/haus` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `app.opendealer/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `app.racecalendar/f1` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `app.saber.mcp/saber` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `app.sallim/contract-compass` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `app.spoonjoy/spoonjoy` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `app.tradeit/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `app.trustydata/trustydata` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ar.energetica/data` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `at.memebo/memeboat-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `au.com.cameronwilson.camfeed/camfeed` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `au.com.rtopacks/rtopacks` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `au.com.totalparks/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `bio.atlarium/habitat-database` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `br.com.brasilnfe/fiscal` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `build.exascale/osint` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `build.naru/contract-compass` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `by.authorized/brands` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ca.veilpoint/opportunity-exchange` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `cat.2022/catalunya-2022` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ch.entscheidsuche/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `cloud.dchub/mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `cloud.nttzen.secdb/zen-secdb` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `co.ainumbers/tools` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `co.tempguru/event-staffing` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `coach.marian/eng-leadership-toolkit` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.101soundboards/search` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.a2a2p/a2a2p` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.aidemos/catalogue` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.apple-rag/mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.appskyline/appskyline` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.avnester.mcp/property-intelligence` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.babyblueviper/invinoveritas` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.besot/catalogue` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.bluepillow/hotels` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.brokerchooser/broker-safety` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.chaiz/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.chartercaptain/charter-captain` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.citestamp/citestamp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.cloudflare.mcp/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.contrastcyber/api` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.coverage-rights/coverage-rights` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.crosbynews/weather` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.daedalmap/boundaries` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.daedalmap/county-map` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.daedalmap/earthquakes` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.daedalmap/floods` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.daedalmap/geocoding` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.daedalmap/hurricanes` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.daedalmap/reverse-geocoding` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.daedalmap/tornadoes` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.daedalmap/tsunamis` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.daedalmap/un_sdg` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.daedalmap/volcanoes` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.daedalmap/wildfires` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.daedalmap/world_factbook` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.daedalmap/world-development-indicators` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.datahyena/signals` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.devexpress/docs` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.dimhour/catalog` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.ediscoverydecoder/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.entangleeq/pay-transparency` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.epovest/ai-visibility` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.examova/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.feode/feode-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.feranor/resilience` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.followontours/cricket-travel` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.framesail/framesail` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.freqblog/music-metadata` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.gankdat/gankdat` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.geezerkeeper/referral-exit-routes` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.gleanmark/trademark-search` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.gofrantic/frantic` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.holdingsintel/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.imperioutils/fisco-it` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.ivisa.www/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.jobmojito/jobmojito` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.kenwea.www/marketplace` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.kitsdeals/deals` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.koalcheck/koalcheck` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.krosos/krosos` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.lawstronaut/lawstronaut-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.legalfournier/spain-legal` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.lightbringer/connector` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.luneresearch/lune` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.mandateshield/payment-authority` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.mangoinventory/mango-inventory` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.mart402/extract` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.medusajs/medusa-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.meritvalue/meritvalue` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.microsoft/microsoft-learn-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.multilocale/multilocale` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.mycardfolio/cards` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.myhairmailtools/agent-tools` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.negativeev/bet-checker` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.newscatcherapi/catchall` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.noteboxd/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.ntop/docs` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.obriym-crm/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.peek/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.petabloom/podcasts` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.predictionmarketspicks/quant` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.programacionsiemens/blog-cursos` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.qretro/retro` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.quantum-expectations/quantum-expectations` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.rigorloop/research-bounties` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.roxyapi/angel-numbers` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.roxyapi/astrology` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.roxyapi/biorhythm` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.roxyapi/crystals` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.roxyapi/docs` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.roxyapi/dreams` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.roxyapi/forecast` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.roxyapi/human-design` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.roxyapi/iching` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.roxyapi/location` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.roxyapi/numerology` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.roxyapi/tarot` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.roxyapi/vedic-astrology` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.scanmalware.mcp/scanmalware-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.senzing/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.seqbench/workbench` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.shipstatic/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.skiplagged/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.smklog/parcel-quotes` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.somosvelora/velora` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.songstoyoureyes/catalog` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.sourcey/sourcey` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.spacexploration/listings` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.spocont/booboooking` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.sponsorable/sponsorable` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.squirrelscan/squirrelscan` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.stayker/1stay` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.storiesonboard/storiesonboard` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.supovia/supovia` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.teppek/teppek` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.thedailysmark/wrestling` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.thequietprotocol.www/tqp-growth-offense` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.tipranks/tipranks` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.trailweights/trailweights-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.trainrouter/atlas` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.tubechop/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.tulimoa/platform` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.unlistedinc/unlisted` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.usesideways/sideways` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.viatsy/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.wikitolica/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.windowsforum/mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.worldairfares/flights-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.xquik/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `com.zyberno/zyberno` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `de.dm.mcp/dm-drogerie-markt` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `dev.busymate/busymate-devtools` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `dev.dnsdoctor/dns-doctor` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `dev.e18e/e18e` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `dev.marksiazon/profile` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `dev.nexbid/discovery` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `dev.plugrail/jp-calendar` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `dev.promplate/hmr` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `dev.stitchapi/docs` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `dev.stocklake/stocklake` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `dev.svelte/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `dev.turva/turva-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `dev.zerm/zerm` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `directory.nohumans/registry` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `dk.afbudsrejser/travel-search` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `eco.reeco/reecopedia` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `eu.iban-test.www/iban-validation` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `eu.sirenic/sirenic` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `eu.tech.funding/funding-explorer` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `fi.akkilahdot/travel-search` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `finance.shibui/data` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `fr.fixou/fixou` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `fr.hypotheques-en-ligne/hel` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `fr.synergieloc/immobilier` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `fund.zooid/zooidfund` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `games.moddable.tools/moddable-games-tools` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `gl.parse/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `glass.cocktail/cocktail-glass` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.911fund.skills/directory` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.agent4/agent4-tenant` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.agentage/find-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.agentage/memory` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.blockchainanalysis/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.chainflip-broker/crypto-swap` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.dropyour/dropyour` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.gamefork/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.genesisre/proofrelay-mcp-verifier` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.0xDanielLopez/tweetfeed` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.addychang/miniurl` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.adewale/agentic-mermaid` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.adewale/keyboardia` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.africanmarketos591/mvr-api` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.aitrailblazer/deltasignal-atlas-7` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.AKzar1el/mcp-web-validator` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.amirdaraee/luxembourg-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.AnthonyPuggs/ausecon-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.antoinedelorme/kweenkl-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.apollographql/graphos-mcp-tools` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.arcadia-finance/mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.asokore/statcite` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.astafford8488/pitchiq-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.bankstatemently/bankstatemently-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.barneywohl/hugging-bay` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.beepboop2025/liquilens` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.clerk/mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.Clipform/mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.clouatre-labs/math-mcp-learning-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.codex-curator/intelligence-aeternum-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.coret/openarchieven-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.creator35lwb-web/verifimind-genesis` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.crossi-dev/latam-tools` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/arxiv-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/aviation-weather-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/bls-labor-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/bluesky-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/calculator-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/cdc-health-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/clinicaltrialsgov-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/congressgov-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/courtlistener-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/cpsc-recalls-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/cyanheads-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/devops-status-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/earthquake-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/eia-energy-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/ensembl-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/eur-lex-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/eurostat-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/exchange-rates-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/faa-aircraft-registry-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/faostat-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/fcc-broadband-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/federal-regulations-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/fema-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/gbif-biodiversity-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/gdelt-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/gutenberg-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/hn-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/imf-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/medical-codes-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/met-museum-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/musicbrainz-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/national-parks-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/nhtsa-vehicle-safety-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/noaa-climate-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/noaa-marine-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/noaa-spaceweather-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/nonprofit-explorer-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/npi-providers-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/nws-weather-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/onebusaway-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/open-meteo-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/openalex-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/openchargemap-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/openfda-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/openfec-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/openfoodfacts-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/openlibrary-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/openstates-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/openstreetmap-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/orcid-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/osv-advisory-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/ourairports-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/pentest-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/pokeapi-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/protein-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/pubchem-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/pubmed-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/reliefweb-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/ris-austria-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/sanctions-screening-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/secedgar-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/smithsonian-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/socrata-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/stackexchange-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/treasury-fiscaldata-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/usaspending-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/usgs-water-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/who-gho-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/wikidata-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/worldbank-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.cyanheads/wsdot-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.Dahliyaal/justicelibre` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.Damien829/aipaygen` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.daniel3303/equibles` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.dhamma-seeker/tripitaka-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.disclose/lookup-disclose-io` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.DrRataplan/fonto-docs` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.eamwhite1/agent-trust` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.eamwhite1/xrpl-referee` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.Embassy-of-the-Free-Mind/sourcelibrary` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.epistemedeus/x402-data-gateway` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.equilibrium-team/tweekit` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.farestrabs/agentnet` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.fetter-io/fetter-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.Fish-Tacos/titan-store` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.fmadore/iwac-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.FoundryNet/market-data-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.FoundryNet/mint-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.France-Care/alice-territorial` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.fxmacrodata/fxmacrodata` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.gautamgb/mcp-server-mcpindex` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.getDynamoi/dynamoi` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.greencore-solutions/cpg-knowledge-graph` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.grzesir/botspot-trading` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.hail-hq/hail-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.HarleyCoops/workspace-alberta` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.hcompai/hai-agents` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.HEUSAI/notsy-facturacion` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.hurcanNansen/nansen-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.IDTitanium/clippy` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.iFan6oy/flash-props-api` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.imprezahost/impreza-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.irmasemma/postcopilot-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.Iron-Mark/stellaroid-earn` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.JaviMaligno/vitamind` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.JcJamet/ia-qa-toolbox` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/agent-arbitration` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/agent-compute-ledger` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/agent-covenant` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/agent-erc8004-bridge` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/agent-escrow` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/agent-hive-orchestrator` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/agent-identity-registry` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/agent-market-network` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/agent-metering` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/agent-notary` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/agent-offset-clearinghouse` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/agent-provenance` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/agent-surety` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/agent-trust-oracle` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/agent-verified-relay` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/disclosure-compiler` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/ghg-ledger` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/green-router` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/narrative-engine` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/neurogenesis` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/protogen` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/quantity-takeoff` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/regulatory-radar` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/security-preflight` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/smartscale` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/subscriptions` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/taxcredit-engine` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/verdigraph` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/viridisos` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jdhart81/wavefunction-search` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.joelbarmettlerUZH/slidev-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.jordantete/verychic-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.joshrotenberg/hexpm-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.kansei-link/kansei-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.keysersoft/anythingmcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.killbridge/startupjobs-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.Kopaev/openvan-travel` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.koraykoylu/ibanchecker-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.kristof-sudo/agentcrush-app` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.LE-VAI/designesy-org` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.liamohtee/agentcn` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.linxule/lotus-wisdom` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.LumiRx/5arz-proof-of-human` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.MarshallBear1/juno-open-health-tools` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.mcpcentral-io/mcp-time` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.medprice-ai/mcp-medprice-ai` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.meetclawdius/measure-events` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.MikeyPetrillo/agent402` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.MLTCorp/convertfilefast` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.nacrissi/celestium-cosmic-compass` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.nalegaluorg/nalegalu` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.nansen-ai/nansen-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.NellInc/psychopathia-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.nu-people/nue-people-jobs` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.nulib/dc-api` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.nyuchi/mukoko-news` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.nyuchi/mzizi-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.nyuchi/nyuchi-docs` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.octoco-ltd/sheetsdata-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.openaccountants/openaccountants` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.PatrickPi1312/eu-compliance` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.paulieb89/uk-due-diligence-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.paulieb89/uk-legal-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.PayRam/payram-helper-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.Philongevity/phi-longevity-prism` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.pixelvault-dev/pixelvault` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.privatelawattorneys/wiki-private-law` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.quotewise/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.rationalbloks/rationalbloks-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.re-port-flow/reportflow-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.revolist/revogrid-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.revolist/revogrid-mcp-pro` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.rezearcher/tech-risk` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.rhein1/agoragentic` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.RightOnPar-LLC/mesh-connector` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.rozetyp/vuln-intel` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.saezbaldo/lmgram` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.santiment/santiment-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.satohubai/onchain-agents` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.seunghan91/ainote` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.SidneyBissoli/ibge-br-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.SidneyBissoli/medical-terminologies-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.SidneyBissoli/senado-br-mcp-cloudflare` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.stillmarcus24/stillos-edge-gate` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.stillmarcus24/stillos-kya` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.stillmarcus24/stillos-notary-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.subsquid-labs/portal-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.tcador/787daily` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.TeamDev-IP/jxbrowser-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.thyn-ai/algenta` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.tickadoo/tickadoo-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.timescale/pg-aiguide` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.Tomalarrrr/cyclesite-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.tronsave/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.troyhunt/hibp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.UnityNodes/canton-ccpedia` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.ValmoDev/joomil` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.valuein/mcp-sec-edgar` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.Vaquill-AI/vaquill-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.vbhjckfd/timetable-api-node` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.Vee3io/vee3` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.vhspace/agentbase` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.vybenetwork/vybe-solana-api` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.WattCoin-Org/wattcoin-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.webweaver-nexus/webweaver-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.wellknownmcp/ia-asso` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.wnsod/oneqaz-trading-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.WorldWeatherOnline/wwo-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.YugantM/hvtracker-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.zation/agent-radar` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.github.zemloai-ctrl/elecz` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.laraplugins/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.mediawork/mediawork` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.onchainagentintel/agent-zero-intel` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.seaworthy/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.simplyscan/simplyscan` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.stablebaseline/sb` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `io.tweekit/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `it.taxcompass/taxcompass` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `link.cyberelf.whetstone/tools` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `lu.chathome/chathome` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `me.ceki/mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `me.remem/collections` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `net.andrii/booking` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `net.programmes/developer-tools` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `no.apier/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `no.restplass/travel-search` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `online.sasame/research` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `org.americandefault/research` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `org.bull-run/bullrun` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `org.gdacs/api` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `org.sovgrid/self-hosted-ai` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `org.wegtultrarich/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `pl.idfmetale/catalog-feed` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `report.thales/thales` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ru.activatedai/activated-ai` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ru.layero/layero` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `ru.srezai/search` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `se.sistaminuten/travel-search` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `sh.releases/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `site.chatgpt.jessesay.leadproof/sales-agent` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `site.chatgpt.larklaon.one-bad-idea/not-work` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `store.scvd/general-store` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `tech.ensotrade/ensotrade` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `tech.tessa/tessa-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `uk.co.flatscope/flatscope` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `xyz.urbanplayground/events` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

## 🟡 Partial: implements `server/discover` but fails a MUST (1437)

| Server | `server/discover` | Cold `tools/list` | No session id | `resultType` | `ttlMs`+`cacheScope` | `-32022` | `-32020` |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `ai.childadhd/library` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `ai.childanxiety/library` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `ai.childpsychiatry/library` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `ai.gondola/gondola` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `ai.primateintelligence/mcp` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `ai.rocketsloth/rocketsloth` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `ai.satoshidata/wallet-intelligence` | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `ai.teenadhd/library` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `ai.teenanxiety/library` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `ai.teenpsychiatry/library` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `ai.teentherapy/library` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `ai.thinkpattern/news` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `ai.trendsmcp/amazon` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `ai.trendsmcp/app-store` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `ai.trendsmcp/competitor-tracking` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `ai.trendsmcp/content-strategy` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `ai.trendsmcp/crypto` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `ai.trendsmcp/ecommerce` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `ai.trendsmcp/google-trends` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `ai.trendsmcp/market-research` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `ai.trendsmcp/news-sentiment` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `ai.trendsmcp/news-volume` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `ai.trendsmcp/npm` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `ai.trendsmcp/reddit` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `ai.trendsmcp/seo` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `ai.trendsmcp/spotify` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `ai.trendsmcp/steam` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `ai.trendsmcp/tiktok` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `ai.trendsmcp/trends` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `ai.trendsmcp/wikipedia` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `ai.trendsmcp/x-twitter` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `ai.trendsmcp/youtube` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `ai.villiers/charter` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `app.getquieta/quieta-mcp` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `app.savedthat/savedthat` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `at.designare/knowledge` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `cloud.atatravel/travel-agency` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `com.alpinedataworks/adw-intelligence-server` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `com.am-lich/vietnamese-calendar` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `com.apify/apify-mcp-server` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `com.bmcxiv/breach402-owner-protection` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `com.borisinc/memory` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `com.changethisfile/mcp` | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `com.dapdip/youtube-growth` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `com.datasignalslab/datasignals-lab-mcp` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `com.doseedo/doseedo` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| `com.emorahealth/mental-health-care` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `com.globalsourcepartners/emerging-markets-research` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `com.gribstream/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `com.hergertsynthora/synthora-x402` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `com.johnsessentials/johns-essentials` | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| `com.leewaystudio/code-synapse` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `com.lowvyn/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `com.metricduck/financial-analysis` | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `com.naxytra/xytara-mcp-executor` | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ |
| `com.oldcarsdata/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `com.printinglabs/printing-labs` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `com.psychiatryforkids/library` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `com.server4agent/server4agent` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `com.stocklens/stocklens` | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ✅ |
| `com.tallyfy/mcp-server` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `com.teamwork/mcp` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `com.teenpsychiatry/library` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `com.trip1/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| `de.netzhandwerker.energy/research-hub` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `dev.desvela/brand-watch` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `dev.gemot/gemot` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `dev.hatchloop/data-enrichment` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| `dev.hatchloop/pdf-generator` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| `dev.hatchloop/url-shortener` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| `dev.paperdock/paperdock` | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ |
| `es.boletinclaro/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `eu.madeinro/digital-compass-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `eu.madeinro/rotv-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `eu.mmatinca/portfolio-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `eu.mmatinca/travel-trends-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `events.belong/long-events` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `info.blocksize.mcp/agentic-payments` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `io.apis/apis-io` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `io.github.aatharva16/dalalos` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| `io.github.abenassi/argentina-data` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `io.github.agenticempire/axint` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.apifymcpfactory-droid/eu-vat-validator` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.apifymcpfactory-droid/llms-txt-checker` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.apifymcpfactory-droid/tech-stack-detector` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.ariffazil/arifos` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `io.github.ariffazil/arifosmcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `io.github.artvepa80/hefestoai` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| `io.github.AshutoshRaj97/agentready-mcp` | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.avabuildsdata/mcp-us-business-data` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.basilalshukaili/agent-broker` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `io.github.beepboop2025/undertow` | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| `io.github.benmilne-com/benmilne` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `io.github.cnghockey/sats4ai` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| `io.github.ContentWriterco/compabase` | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| `io.github.Cookient16/ai-brand-visibility-tracker` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.Cookient16/bluesky-mentions-scraper` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.Cookient16/bluesky-profile-scraper` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.corsur/swarm-tips` | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ |
| `io.github.dizzyvinci/building-permit-aggregator` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.dizzyvinci/shopify-catalog-monitor` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.easywebshop/mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.fashionmascherine-svg/document-to-json-mcp` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.gateio-dev/gate-info` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `io.github.gateio-dev/gate-news` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `io.github.getambr/ambr-mcp-server` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.hassanahashish-design/agent-signals-mcp` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.hebcal/hebcal` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `io.github.incwo/incwo` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.influqa/crypto-agent-mail` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `io.github.iQuesta/MCP-iQuesta` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `io.github.isaacaskew/venunite-events` | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ |
| `io.github.james-robson/push-realm` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.JdPG23/market-data-toolkit-mcp` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.johnisanerd/apple-maps` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.johnisanerd/appstore-reviews` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.johnisanerd/baidu-search` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.johnisanerd/fuel-prices` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.johnisanerd/google-ai-overview` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.johnisanerd/google-events` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.johnisanerd/google-flights` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.johnisanerd/google-hotels` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.johnisanerd/google-jobs` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.johnisanerd/google-local` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.johnisanerd/google-news` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.johnisanerd/google-scholar` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.johnisanerd/google-shopping` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.johnisanerd/linkedin-posts` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.johnisanerd/startup-investors` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.johnisanerd/us-congress-trades` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.johnisanerd/yandex-search` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.johnisanerd/youtube-transcripts` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.kapoost/humanmcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `io.github.KincaidYang/whois` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ✅ |
| `io.github.krasnoperov/makefx` | ✅ | ❌ | ✅ | ❌ | ✅ | ✅ | ✅ |
| `io.github.LedgerProof/laen` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `io.github.megabrainee/sectora` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `io.github.mikerawsonnz/auth-token-service` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.mikerawsonnz/authenticated-llm-agent` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.mikerawsonnz/authenticated-mcp-agent` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.mikerawsonnz/authenticated-multi-llm-agent` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.mikerawsonnz/gosce-portfolio-router` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.mikerawsonnz/llm-observability-orchestration` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.mikerawsonnz/llm-orchestration-agent` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.mikerawsonnz/structured-output-agent` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.mikerawsonnz/traced-llm-proxy` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.Nikolife2016/pulsefeed-x402` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| `io.github.oasdiff/oasdiff` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `io.github.Packrift/packrift-mcp` | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ |
| `io.github.parkragsterman/whyismy-org` | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ |
| `io.github.peterod99/nynch` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/19hz` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/7timer` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/abgeordnetenwatch` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/abs-au` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/abuseipdb` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/acled` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/activecampaign` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/adsb` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/advice` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/adzuna` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/agify` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ai-briefing` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ai-feeds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ai-incident-db` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/airnow` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/airports` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/airquality` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/airtable` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/alchemy-eth` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/alienvault-otx` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/alpaca` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/alphafold` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/alphavantage` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/altos` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/amplitude` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/amtrak` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/anapioficeandfire` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/anilist` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/animequotes` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/api-football` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/api-ninjas` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/apis-guru` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arbeitnow` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-abbotsford` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-adamscounty` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-albuquerque` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-allegheny` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-asheville` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-aurora` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-austin` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-berkscounty` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-brampton` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-branson` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-carlsbad` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-cary` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-castateparks` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-cedarpark` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-centennial` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-chapelhill` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-charleston` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-charlotte` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-chatham` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-chestercounty` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-coquitlam` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-courtenay` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-cranston` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-cumberland` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-cupertino` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-dc` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-delawareco` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-detroit` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-dublinoh` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-dukescounty` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-durham` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-eagan` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-eastbatonrouge` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-fairfax` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-fairfield` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-fallschurch` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-fauquier` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-flagstaff` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-fontana` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-glasgow` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-glynncounty` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-grandchute` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-greenwood` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-harrisburg` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-henderson` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-honolulu` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-houston` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-hub` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-indianriver` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-irvine` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-johnsoncity` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-kamloops` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-kansas` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-kingston` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-kinston` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-lacounty` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-lakecountyil` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-lakeland` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-lancaster` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-leecounty` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-lincolncountync` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-lincolnne` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-linncounty` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-longview` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-lorain` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-loudoun` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-lubbock` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-maricopa` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-marioncountyor` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-mckinney` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-mobile` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-monocounty` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-montana` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-neworleans` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-norman` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-novi` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-onkaparinga` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-orovalley` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-palmbeach` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-peachtreecorners` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-peoria` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-peterborough` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-pflugerville` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-phoenix` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-pima` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-pittsburgh` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-princewilliam` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-puyallup` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-raleigh` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-richmond` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-roanoke` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-roundrock` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-sacramento` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-salem` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-sanbernardino` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-sanclemente` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-sanjoaquin` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-sanjose` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-sanjuannm` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-sarasota` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-sarpycounty` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-seattle` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-southbend` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-stlouiscounty` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-tallahassee` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-tampa` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-tempe` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-tigard` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-toledo` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-tucson` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-victoria` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-vilas` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arcgis-washingtoncomn` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/archive` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/art` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/artic` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/artsmia` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/arxiv` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/asana` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ashby` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/askdata-xk` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/asub-ax` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/attom` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/australia-tenders` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/aviation-weather` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/aviationstack` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/avoindata-fi` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/balldontlie` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bamboohr` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ban-fr` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bank-of-canada` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/banking-regulations` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/banxico` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/barcelona-events` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bart` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/base64` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bcb-br` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bcrp-pe` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bea-gov` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bhagavad-gita` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bible` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bioregistry` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/biorxiv` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/biosamples` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/biostudies` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bis` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bitfinex` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bitstamp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/blockchair` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/blockscout` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/blockstream-info` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bls` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bluesky` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bnm-my` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bnr-ro` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/boe-uk` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/boi-il` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bookbrainz` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/books` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bored` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/boston-calendar` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/box` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bpstat-pt` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/brapi` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/brave-search` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/brawl-stars` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/brazil-pncp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/breweries` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bright-data` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/brreg-no` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bts` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bundesbank-de` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bundestag-de` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bundlephobia` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/bungie` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/business-feeds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ca-dmv` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ca-grants` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ca-procurement` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/cactus` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/calendly` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/canada-tenders` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/caniuse` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/carbon` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/carbon-interface` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/cataas` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/catalogueoflife` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/catfacts` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/cbioportal` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/cbs-il` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/cbs-nl` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/cdc` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/cdec-ca` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/celestrak` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/censtatd-hk` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/census` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/census-trade` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/cfpb` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/cftc-cot` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/chainlist` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/chargebee` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/cheapshark` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/chembl` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/chess` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/chile-procurement` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/china-stocks` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/chucknorris` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/cisa-kev` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/citybikes` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/civitai` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/clash-royale` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/clevelandart` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/clickup` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/climate` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/climate-feeds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/climatiq` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/clinicaltables` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/clinicaltrials` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/close-crm` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/cloudflare-radar` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/cms` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/cms-open-payments` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/cnb-cz` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/cnpj-br` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/cocktails` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/codeforces` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/codestats` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/codewars` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/coinbase-exchange` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/coingecko` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/coinmarketcap` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/coinpaprika` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/college-scorecard` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/colombia-secop` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/color` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/color-pizza` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/colorapi` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/comicvine` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/commons-wikimedia` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/companies-house` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/complex-portal` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/comtrade` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/conceptnet` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/confluence` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/congress` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/coordinates` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/coresignal` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/countries` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/country-state-city` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/court-listener` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/cpsc` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/crates` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/crawlbase` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/crc` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/creditcard` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/cricket` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/crontab` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/crossref` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/crypto` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/crypto-feeds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/crypto-fng` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/cryptocompare` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/crystallography` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/cso-ie` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/csv` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ct-dmv` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/cta` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/currencyformat` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/currents` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/cvr-dk` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/czso-cz` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dadjokes` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dados-pt` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dailymed` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dane-gov-pl` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dart-kr` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-austin` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-baltimore` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-batonrouge` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-bloomington` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-boston` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-brussels` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-calgary` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-cambridge` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-centrevaldeloire` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-cincinnati` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-cityofchicago` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-cityofnewyork` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-colorado` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-connecticut` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-cookcounty` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-dallas` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-dc` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-delaware` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-denver` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-detroit` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-economie-fr` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-edmonton` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-energystar` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-europa` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-fcc` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-fortworth` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-fulton` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-gov-in` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-gov-sg` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-govt-nz` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-gr` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-howardcounty` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-iledefrance` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-issy` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-kcmo` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-kingcounty` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-la` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-lv` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-maryland` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-mesa` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-michigan` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-mo` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-montgomery` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-montreal` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-nantes` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-nashville` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-nj` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-nl` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-nola` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-norfolk` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-novascotia` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-ny` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-oakland` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-oregon` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-orlando` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-pa` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-paris` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-piercecounty` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-providence` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-rennes` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-reunion` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-santaclara` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-seattle` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-sf` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-sncf` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-sonoma` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-texas` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-toronto` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-toulouse` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-tours` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-ua` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-usdot` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-va` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-vermont` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-wa` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data-winnipeg` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/data360` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/datacite` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/datacube-sk` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/datagouv-fr` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/datagov` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/datagov-au` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/datagov-ie` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/datagov-il` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/datagov-uk` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/datalastic` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dataverse-harvard` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/datecalc` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dati-it` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/datos-ar` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/datos-cl` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/datos-co` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/datos-gob-es` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dblp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dbnomics` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dbpedia` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dc-dmv` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/de-dmv` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/deckofcards` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/decodo` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/deepl` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/deezer` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/defillama` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/deno-land` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/denue` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/deps-dev` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/design-feeds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/destatis` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dev-feeds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/devdocs-io` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/devto` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dexscreener` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dicebear` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dictionary` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/diff` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/diffbot` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/digimon` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/digitalnz` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/discogs` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/disease` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/disify` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/disney` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dnd5e` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dns` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/doaj` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dockerhub` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/doffin` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dogceo` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dogsapi` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/domains` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dostuff` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dropbox` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dryad` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dst-dk` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/duffel` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dummyjson` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/duration` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/dwds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/easypost` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ebi-ols` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ebird` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ecb` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ecfr` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/econdata` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ecos-kr` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ecosystems` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ecuador-procurement` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/edamam` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/edgar` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/edmtrain` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/education-feeds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/eia` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/elexon` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/elife` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/emailable` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/emdb` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/emoji` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/emojihub` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/emsc` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/endoflife` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/energi-data-dk` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/energy-charts` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ens` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ensembl` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/entertainment-feeds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/entreprises-fr` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/entso-e` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/entur` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/eodhd` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/eol` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/epa-echo` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/epa-emissions` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/epa-envirofacts` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/epa-regulations` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/epo-ops` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/epss` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/espn` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/estat-japan` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/etherscan` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/eu-funding-tenders` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/eu-parliament` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/eur-lex` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/europeana` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/europepmc` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/eurostat` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/exa` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/exchange` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/exchangerate` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/exoplanet-archive` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/expression-atlas` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/f1` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/faa-delays` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/faa-regulations` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/fac` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/facebook_ads` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/fara` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/fas` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/fbi-artcrimes` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/fbi-crime` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/fbi-wanted` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/fbiwanted` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/fcc` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/fcc-ecfs` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/fcc-regulations` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/fda-devices` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/fda-drug-competition` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/fda-regulations` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/fdic` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/federal-register` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/feodotracker` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/figma` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/figshare` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/finance-feeds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/findymail` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/finnhub` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/finra` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/fintech-intel` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/firecrawl` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/flickr-public` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/flights` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/flood` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/fmcsa` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/fmi` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/fmp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/folketinget-dk` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/food-feeds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/football-data` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/foursquare` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/france-boamp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/frankfurter` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/fred` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/freshdesk` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/frinkiac` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/fruityvice` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/funcheap` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/futuur` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/fyyd` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gamedeals` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gaming-feeds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gbif` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gdacs` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gdc` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gdelt` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gemini-crypto` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/genderize` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/genius` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/geo` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/geoapify` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/geoboundaries` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/geodistance` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/geohash` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/geonames` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/geonet-nz` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/germany-tenders` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gets-nz` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/giphy` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gistemp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/github` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/github_private` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gitignore` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gitlab` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gitlab-public` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gleif` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gmail` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gnews` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gnomad` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gong` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/google_ads` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/google_analytics` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/google_calendar` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/google_docs` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/google_drive` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/google_maps` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/google_search_console` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/google_sheets` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/google-books` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/goproxy` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gov-auctions` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gov-bids` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gov-uk-content` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/govcon-intel` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/govinfo` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/grantconnect-au` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/grants-gov` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/greenhouse` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/greynoise` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gsa-auctions` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gsa-perdiem` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gtex` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gtin` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/guidetopharmacology` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/guild-wars-2` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gunbroker` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gutendex` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/gwas-catalog` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/h1b` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/hackernews` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/hackertarget` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/hagstofa-is` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/hagstova-fo` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/hal-fr` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/harrypotter` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/harvard-art` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/hash` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/hathitrust` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/hdx` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/health-feeds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/healthdata` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/helsinki-events` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/here` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/hex-pm` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/hgnc` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/hi-dmv` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/hibp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/hilma` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/hkma-hk` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/hnb-hr` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/holidays` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/homebrew-formulae` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/hongkong-procurement` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/horizons-nasa` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/horoscope` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/housing-intel` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/hpo-api` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/htmlentities` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/htmltext` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/hts` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/httpbin` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/httpcat` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/httpstatus` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/hubspot` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/hud` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/huggingface` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/hunter` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/hurricanes` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ia-dmv` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ibge-br` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/iconify` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/idf-events` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/idigbio` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ieee-standards` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ietf-datatracker` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ifsc-in` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ilostat` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/imdb` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/imei` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/imf` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/imf-portwatch` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/imgflip` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/in-bmv` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/inaturalist` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ine-es` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ine-pt` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/inegi` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/insee` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/inspire-hep` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/intact` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/intercom` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/interpro` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ipaddress` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ipify` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ipinfo` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/iplookup` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ipma-pt` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ipqualityscore` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ipquery` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/irail` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/isbn` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/isc-sans` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/isin` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/iso` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/iso-codes` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/israel-tenders` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/istat-it` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/itis` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/itunes-search` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/japan-law` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/jersey-opendata` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/jikan` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/jina-reader` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/jira` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/jisho` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/jokes` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/jpl-ssd` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/jsdelivr` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/json` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/jsonplaceholder` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/jsonschema` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/jwt` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/kalshi` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/kegg` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/kitsu` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/klaviyo` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/kolada-se` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/kraken` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/kroger` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/l2beat` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/landprice` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/landregistry-uk` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/last-fm` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/latam-validate` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/launches` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/law-feeds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/leadconnector` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/leetcode` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/legiscan` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/legislation-uk` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/lemmy` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/lens-org` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/libretranslate` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/librivox` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/licenses` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/lichess` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/linear` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/linkedin_ads` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/listen-notes` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/listenbrainz` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/lobsters` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/lorem` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/luchtmeetnet` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/lyrics-ovh` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/macro-snapshot` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/macrostrat` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/macvendors` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/madrid-events` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/mailchimp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/makstat-mk` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/malwarebazaar` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/manifold` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/mapbox` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/maptiler` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/marine` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/markdown` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/market-recap` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/market-spread` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/mast-nasa` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/mastodon` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/materials` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/mathjs` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/maven-central` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/mbta` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/md-dmv` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/mdn-search` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/mediastack` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/medical-codes` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/medicare-coverage` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/medlineplus` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/mempool-space` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/merriam-webster` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/mesh` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/met-no` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/metabolights` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/metals-api` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/meteors` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/meteostat` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/metmuseum` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/mfapi-india` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/mhw` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/microlink` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/microsoft-onenote` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/microsoft-todo` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/mime` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/mitre-attck` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/mitre-cwe` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/mlb-stats` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/mo-dmv` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/mockdata` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/mojang` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/moldova-tenders` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/monarch-initiative` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/monday` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/montreal-events` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/movies` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/musicbrainz` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/mychem` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/mydisease` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/mygene-info` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/myhealthfinder` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/myvariant` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/n2yo` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/n8n` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nasa` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nasa-cmr` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nasa-eonet` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nasa-power` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nass` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nationalize` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nato` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nba` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nbp-pl` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nbu-ua` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nc-dmv` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ncbi-eutils` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/neso` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/netherlands-tenders` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/newsapi` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/newsdata` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/newton` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nhl` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nhtsa` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nih-reporter` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nihr` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nist-beacon` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nist-standards` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nj-mvc` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/noaa-spc` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/noaa-swpc` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/noaa-tides` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nobel` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nominatim` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/norges-bank` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nosdeputes-fr` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/notion_connect` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/npi-registry` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/npm` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nps` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nsf-awards` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nsi-bg` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nuget` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/numbers` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nvd` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nws` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ny-dmv` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nyc-parks` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nypl` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/nyt` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/obis` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ocrspace` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/octopus-energy` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/odds-api` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/odoo` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/oecd` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/oeis` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/okx` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/omdb` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/onedrive` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/onthisday` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ooni` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/open-contracting` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/open-corporates` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/open-elevation` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/open-fec` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/open-meteo` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/open-notify` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/open-sanctions` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/openagenda` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/openaire` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/openalex` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/openaq` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/openbeautyfacts` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/opencages` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/opencellid` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/openchargemap` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/opencitations` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/opencollective` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/opendata-canada` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/opendata-swiss` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/opendatasoft` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/opendosm-my` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/opendota` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/openf1` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/openfda` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/openfema` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/openfigi` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/openfoodfacts` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/openholidays` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/openiban` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/openligadb` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/openparliament-ca` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/openreview` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/openrouter` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/openrouteservice` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/opensea` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/opensensemap` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/opensky` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/openstates` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/opentargets` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/opentopodata` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/opentopography` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/opentreeoflife` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/openverse` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/openweather` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/oqmd` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/or-dmv` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/orcid` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/osf` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/osha` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/osrm` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/osv` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/outlook-calendar` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/outlook-contacts` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/outlook-mail` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/overheid-nl` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/overpass` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/owasp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/owid` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/oxylabs` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/oyez` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/pa-dmv` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/packagephobia` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/packagist` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/paleobiodb` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/pangaea` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/paperswithcode` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/paraguay-dncp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/paris-events` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/password` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/passwordgen` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/patents` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/paypal` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/pdbe` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/peeringdb` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/peopledatalabs` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/permid` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/pexels` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/pharma-intel` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/phishtank` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/phone` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/photon` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/pipedrive` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/pipeworx-catalog` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/pipeworx-faq` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/pirate-weather` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/pixabay` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/pkg-go-dev` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/plos` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/podatki-si` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/podcastindex` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/poetrydb` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/pokemon` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/politics-feeds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/polygon-io` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/polymarket` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/pombase` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/postcodes` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/postmark` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/postscript` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/powo` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/prayer-times` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/predicthq` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/predictit` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/prh-fi` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/pride` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/producthunt` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/property-records` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/propublica-nonprofit` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/protein-atlas` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/prozorro` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/pub-dev` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/pubchem` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/public-suffix-list` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/pubmed` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/pulsedive` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/pvgis` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/pypi` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/pypi-stats` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/qrcode` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/quickbooks` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/quickgo` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/quiver` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/quotable` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/quotes` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/quran` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/radio` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/randomuser` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/rawg` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/rba` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/rcsb-pdb` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/rdap` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/reactome` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/realestate` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/realestateapi` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/rebrickable` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/recipes` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/recreation-gov` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/reddit` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/regrid` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/regulations-gov` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/regulatory-catalysts` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/remoteok` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/remotive` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/rentcast` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/repology` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/retractions` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/revternal` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/rfc-editor` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/rhea` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/rick-and-morty` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/rijksmuseum` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/riksbank-se` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/riksdagen-se` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/riot-games` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ripe-stat` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/roblox` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ror` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/rss2json` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/rubygems` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/rxnorm` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/salesforce` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/samgov` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/sanctions-screening` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/sarb-za` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/sbir` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/scb-se` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/schemastore` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/science` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/science-feeds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/sciencebase` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/scrapingdog` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/scryfall` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/seatgeek` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/sec` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/sec-events` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/sec-form-d` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/sec-regulations` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/sec-xbrl` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/security-feeds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/securitytrails` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/sefaria` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/semanticscholar` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/semrush` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/semver` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/senate-lobbying` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/seo-ai-visibility` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/seo-backlinks` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/seo-competitors` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/seo-keywords` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/seo-keywords-ads` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/seo-serp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/septa` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/serpapi` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/serper` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/setlist-fm` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/sf-recpark` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/sgd` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/shodan` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/shodan-internetdb` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/shopify` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/simap` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/simbad` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/singapore-procurement` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/singstat-sg` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/sistat-si` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/skiddle` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/slack_connect` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/smithsonian` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/snb-ch` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/soilgrids` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/solscan` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/south-africa-tenders` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/space-feeds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/spaceflight-news` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/spacenews` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/spacex` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/spain-tenders` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/spdx-license` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/speedrun` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/spoonacular` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/sports-feeds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/sports-game-odds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/spotify` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/squiggle` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ssb-no` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/stackexchange` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/stat-ee` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/stat-gl` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/stat-lv` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/statbank-md` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/statbel-be` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/statcan` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/statec-lu` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/statfin-fi` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/steam` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/stocktwits` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/storting-no` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/stratz` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/string-db` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/stripe_connect` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/studio-ghibli` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/sunrisesunset` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/superhero` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/swapi` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/swisstransport` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/taginfo` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/taiwan-procurement` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/tankerkoenig` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/tarot` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/tatoeba` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/tavily` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/tax-regulations` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/tcgdex` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/tech-feeds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ted-eu` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/textcase` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/textstats` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/tfl` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/the-graph` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/the-guardian` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/theaudiodb` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/thegamesdb` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/themeparks` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/thesportsdb` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/threatfox` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ticketmaster` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/tiingo` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/timeapi-io` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/timestamp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/timezone` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/tldr-pages` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/tle` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/tmdb` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/tn-dmv` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/todoist` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/tomorrow-io` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/tomtom` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/trade-intel` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/trademarks` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/tradier` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/traject-ecommerce` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/transit-land` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/translate` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/transport-feeds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/travel-advisories` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/travel-feeds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/treasury-fiscal` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/trefle` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/trivia` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/trove` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/tvmaze` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/tweedekamer-nl` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/twelvedata` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/twilio` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/twitch` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/tx-dmv` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/udbud-dk` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/uk-contracts` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/uk-food-hygiene` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/uk-gazette` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/uk-ons` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/uk-parliament` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ukhsa` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ukpolice` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ukri-gtr` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ulid` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/un-sdg` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/unesco-uis` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/unhcr` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/unicef` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/unicode` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/uniprot` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/universities` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/unpaywall` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/unsplash` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/url` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/urlhaus` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/urlscan-io` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/us-gov-contracts` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/us-iso-grid` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/us-news-feeds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/usajobs` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/usaspending` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/usda-fdc` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/uselessfacts` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/useragent` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/usgs-earthquakes` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/usgs-volcano` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/usgs-water` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/usgswater` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/uuid` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/va-museum` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/valorant` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/vat` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/videogames` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/vies-eu` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/vimeo` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/virustotal` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/visa-requirements` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/visualcrossing` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/vizier` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/w3c` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/wa-dmv` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/wakatime` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/walkscore` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/waqi` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/warframe` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/watchmode` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/wayback` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/weather` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/weather-gc-ca` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/weatherapi` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/webflow` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/wger` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/what3words` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/whiskyhunter` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/who-gho` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/wi-dmv` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/wikidata` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/wikidata-sparql` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/wikifeed` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/wikimedia-rest` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/wikipathways` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/wikipedia` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/wikiquote` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/wikiviews` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/wiktionary` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/wmata` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/wolfram-alpha` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/woocommerce` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/wordnik` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/words` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/world-news-feeds` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/worldbank` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/worldbank-climate` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/worldbank-poverty` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/worldbank-procurement` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/worldbank-projects` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/worms` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/wynncraft` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/xero` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/xkcd` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/yelp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/ygoprodeck` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/youtube` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/zendesk` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/zenodo` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/zenquotes` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/zippopotam` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/zoho_crm` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.pipeworx-io/zoom` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.projecttron/numproof` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `io.github.PrometheusAgency/bluesky-brand-monitor` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.PrometheusAgency/bluesky-followers-export` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.PrometheusAgency/bluesky-scraper` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.PrometheusAgency/eu-industrial-emissions` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.PrometheusAgency/eudr-parcel-screener` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.PrometheusAgency/expired-domain-screener` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.PrometheusAgency/shopify-app-store-scraper` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.PrometheusAgency/us-building-permits` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.rnwy/mcp` | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| `io.github.sellrock-de/steamwebapi` | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| `io.github.shawndei/glimind` | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.snehdhruv/trillboards-dooh` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.sreichsbb-stack/reich-tools` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.Stackbilt-dev/img-forge` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.Steven3265/homechecker-guides` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.sunholo-data/parse` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `io.github.Timwal78/squeezeos` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.github.trip2g/trip2g` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `io.github.veyvey45-eng/travel-monitor-launch` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.vybenetwork/solana-mcp-vybe` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ |
| `io.github.Whitemarmot/copyright01` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `io.github.Wolfe-Jam/claude-faf-mcp` | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.Wolfe-Jam/grok-faf-mcp` | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.Wolfe-Jam/rust-faf-mcp` | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.workopia/workopia-mcp` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `io.github.wrbtc/wallet-intelligence` | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `io.github.yaotsakpo/inbin` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `io.ledgerproofhq/lain` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `io.usefulapi/ably` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| `io.usefulapi/acuity-scheduling` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.usefulapi/all-quiet` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| `io.usefulapi/amberflo` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| `io.usefulapi/anvil` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| `io.usefulapi/api2pdf` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `io.usefulapi/apivideo` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `live.max4/max4live` | ✅ | ❌ | ✅ | ❌ | ✅ | ✅ | ❌ |
| `llc.facet/ucp-shopping` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| `me.untype/aboard` | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| `net.crawlora/crawlora-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `net.honeylabs/mcp` | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ |
| `news.geotone/geotone` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| `org.448c/sentinel` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `org.machupicchu/wonders-mcp` | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `ro.avizo/avizo-mcp` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `rs.ferritin/rustdoc` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `ru.zavod-stanki/cnc-catalog` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `xyz.twzrd.intel/twzrd-agent-intel` | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |

## Most-failed rules, among servers that claim 2026

Ranked over the **1932** servers that implement `server/discover`, i.e. that
claim the new spec. Servers still on 2025 are counted as non-adopters, not as failures:
a 2025-era server cannot "fail to return `-32022`" when it never defined that code, and
mixing the two populations would turn non-adoption into a fake quality finding.

| Rule | Adopters failing | of 1932 |
| --- | ---: | ---: |
| MUST return -32022 UnsupportedProtocolVersion (minor-12) | 1410 | 73% |
| MUST return -32020 HeaderMismatch (minor-4/12) | 1388 | 72% |
| SHOULD echo serverInfo in result _meta (major-2) | 1313 | 68% |
| MUST answer cold tools/list without handshake (major-2) | 76 | 4% |
| MUST set resultType (major-8) | 41 | 2% |
| MUST return ttlMs + cacheScope on tools/list (minor-5) | 37 | 2% |
| MUST serve independent requests (major-1) | 7 | 0% |
| MUST NOT issue Mcp-Session-Id (major-1) | 3 | 0% |

## Add your server

Shipped 2026-07-28 support? Get it on the board. It takes one line.

1. Add your endpoint to [`servers.json`](servers.json):
   ```json
   { "name": "com.example/my-server", "url": "https://mcp.example.com/mcp", "type": "streamable-http" }
   ```
2. Open a PR. CI probes **only your endpoint** and posts the verdict on the PR within a minute.
3. Merge lands you in the table above on the next run.

**No gatekeeping and no vibes.** The probe decides, and it runs the same nine checks on
your server as on everyone else's. If it fails, the PR tells you exactly which rule and where
in the spec it lives, so you can fix it and push again. Failing the first time is normal;
1410 servers currently miss "return -32022 UnsupportedProtocolVersion (minor-12)".

Auth-gated servers are welcome too. They're recorded as **unverified**, never as passing.
if you want a green row, expose an unauthenticated `server/discover`, which the spec
requires anyway.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full checklist and how to dispute a verdict.

---

Corpus: the official MCP registry plus community submissions.

[r/webafterai](https://reddit.com/r/webafterai) · [newsletter](https://webafterai.substack.com/)

