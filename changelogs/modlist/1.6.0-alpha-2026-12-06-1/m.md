# Miladycraft · M

[Catalogue index](../1.6.0-alpha-2026-12-06-1.md) · [Captured metadata](../../snapshots/1.6.0-alpha-2026-12-06-1.json)

<a id="mod-d5d4757178dba84e"></a>
### Max Health Fix

**[21.1.4](https://www.curseforge.com/projects/492246/files/5824111)** · client and server · [Source](https://www.curseforge.com/projects/492246) · [Pack entry](../../../mods/max-health-fix.pw.toml)

Fixes the infamous MC-17876 bug. This bug would cause players with above 20 health to be reset when the restart the game.

Author links: [https://www.curseforge.com/minecraft/mc-mods/max-health-fix](https://www.curseforge.com/minecraft/mc-mods/max-health-fix)

Mod IDs and versions: maxhealthfix 21.1.4.

**Requires:** [Bookshelf](b.md#mod-d551feaa4ec9fb6a), [Prickle](p.md#mod-8dc2f085fe0f6520).

**Dependencies and integrations**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| maxhealthfix | bookshelf | required | \[21.1, 21.2) | client and server | [Bookshelf](b.md#mod-d551feaa4ec9fb6a) |
| maxhealthfix | prickle | required | \[21.1, 21.2) | client and server | [Prickle](p.md#mod-8dc2f085fe0f6520) |

**Runtime constraints**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| maxhealthfix | neoforge | required | \[21.1.61,) | client and server | runtime |
| maxhealthfix | minecraft | required | \[1.21.1, 1.22) | client and server | runtime |

Source: maxhealthfix-neoforge-1.21.1-21.1.4.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.

<a id="mod-353b7d9139270d1e"></a>
### McJtyLib

**[1.21-9.0.21](https://www.curseforge.com/projects/233105/files/8256201)** · client and server · [Source](https://www.curseforge.com/projects/233105) · [Pack entry](../../../mods/mcjtylib.pw.toml)

Base mod for all McJty mods

Author links: [http://github.com/McJtyMods/McJtyLib/](http://github.com/McJtyMods/McJtyLib/)

Mod IDs and versions: mcjtylib 1.21-9.0.21.

**Used by:** [RFTools Base](r.md#mod-5c46dab6ccf062cf), [RFTools Utility](r.md#mod-fef95e42efc19194), [XNet](x.md#mod-72f1cc5e1cef0dcc).

**Runtime constraints**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| mcjtylib | neoforge | required | \[21.0,) | client and server | runtime |

Source: mcjtylib-1.21-9.0.21.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.

<a id="mod-39c82f5c7ac86e1a"></a>
### ME Requester

**[1.21.1-1.5.0](https://www.curseforge.com/projects/688367/files/8787722)** · client and server · [Source](https://www.curseforge.com/projects/688367) · [Pack entry](../../../mods/merequester.pw.toml)

Keep resources in your ME-System in stock.

Mod IDs and versions: merequester 1.21.1-1.5.0.

**Requires:** [Applied Energistics 2](a.md#mod-86db8a3a805756c2).

**Optional integrations:** ae2wtlib (not in this catalogue).

**Dependencies and integrations**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| merequester | ae2 | required | \[19.2.13,) | client and server | [Applied Energistics 2](a.md#mod-86db8a3a805756c2) |
| merequester | ae2wtlib | optional | \[19.2.5,) | client and server | not indexed |

**Runtime constraints**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| merequester | neoforge | required | \[21.1.169,) | client and server | runtime |
| merequester | minecraft | required | \[1.21.1,) | client and server | runtime |

Source: merequester-neoforge-1.21.1-1.5.0.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.

<a id="mod-204c84ffea8ce47f"></a>
### Mekanism

**[10.7.19](https://www.curseforge.com/projects/268560/files/7904058)** · client and server · [Source](https://www.curseforge.com/projects/268560) · [Pack entry](../../../mods/mekanism.pw.toml)

Mekanism is a Minecraft add-on featuring high-tech machinery that can be used to create powerful tools, armor, and weapons.

Author links: [https://aidancbrady.com/mekanism/](https://aidancbrady.com/mekanism/)

Mod IDs and versions: mekanism 10.7.19.

**Optional integrations:** [Just Enough Items (JEI)](j.md#mod-1004006ccdc38261).

**Used by:** [Applied Mekanistics](a.md#mod-1c904959ec5d725a), [Mekanism Generators](m.md#mod-7e2844b42de91036), [XNet Gases](x.md#mod-cb0e5b7d8f320e07).

**Optional dependency of:** [Advanced Peripherals](a.md#mod-bddf581879a0a8dc), [Applied Flux](a.md#mod-e043048f2342be0f), [Super Factory Manager ( SFM )](s.md#mod-5ac41eed8396df38).

**Dependencies and integrations**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| mekanism | jei | optional | \[19.19.0.219,) | client and server | [Just Enough Items (JEI)](j.md#mod-1004006ccdc38261) |
| mekanism | appmek | incompatible | \[,1.6.0-alpha.2\] | client and server | [Applied Mekanistics](a.md#mod-1c904959ec5d725a) |
| mekanism | enderio\_conduits\_modded | incompatible | \[,6.0.24.351-nightly+d8261275\] | client and server | not indexed |
| mekanism | laserio | incompatible | \[,1.9.9\] | client and server | not indexed |
| mekanism | jaopca | incompatible | \[,5.0.1.2\] | client and server | not indexed |
| mekanism | fissionrecipe | incompatible | \[,3.0.7\] | client and server | not indexed |

**Runtime constraints**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| mekanism | minecraft | required | \[1.21.1\] | client and server | runtime |
| mekanism | neoforge | required | \[21.1.194,) | client and server | runtime |

Source: Mekanism-1.21.1-10.7.19.85.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.

<a id="mod-7e2844b42de91036"></a>
### Mekanism Generators

**[10.7.19](https://www.curseforge.com/projects/268566/files/7904061)** · client and server · [Source](https://www.curseforge.com/projects/268566) · [Pack entry](../../../mods/mekanism-generators.pw.toml)

Generators module for Mekanism

Author links: [https://aidancbrady.com/mekanism/](https://aidancbrady.com/mekanism/)

Mod IDs and versions: mekanismgenerators 10.7.19.

**Requires:** [Mekanism](m.md#mod-204c84ffea8ce47f).

**Dependencies and integrations**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| mekanismgenerators | mekanism | required | \[10.7.19\] | client and server | [Mekanism](m.md#mod-204c84ffea8ce47f) |

Source: MekanismGenerators-1.21.1-10.7.19.85.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.

<a id="mod-7138a5eba96ff51d"></a>
### Milady On-Air

**[0.1.0-alpha.17](https://github.com/virtualonno/miladycraft/releases/download/milady-on-air-0.1.0-alpha.17/milady_on_air-neoforge-1.21.1-0.1.0-alpha.17.jar)** · client and server · [Source](https://github.com/virtualonno/miladycraft/releases/download/milady-on-air-0.1.0-alpha.17/milady_on_air-neoforge-1.21.1-0.1.0-alpha.17.jar) · [Pack entry](../../../mods/milady-on-air.pw.toml)

Server-authoritative in-world theatre screens, invisible 3D Ballroom speakers, and composable protocol-level media streaming powered by minkcast.

Mod IDs and versions: milady\_on\_air 0.1.0-alpha.17.

**Runtime constraints**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| milady\_on\_air | neoforge | required | \[21.1.244,21.2) | client and server | runtime |
| milady\_on\_air | minecraft | required | \[1.21.1,1.21.2) | client and server | runtime |

Source: milady\_on\_air-neoforge-1.21.1-0.1.0-alpha.17.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.

<a id="mod-4190a795ed43efe6"></a>
### MiladyVoice

**[0.1.0-alpha.15](https://github.com/virtualonno/miladycraft/releases/download/miladyvoice-0.1.0-alpha.15/miladyvoice-neoforge-1.21.1-0.1.0-alpha.15.jar)** · client and server · [Source](https://github.com/virtualonno/miladycraft/releases/download/miladyvoice-0.1.0-alpha.15/miladyvoice-neoforge-1.21.1-0.1.0-alpha.15.jar) · [Pack entry](../../../mods/miladyvoice.pw.toml)

Scalable 500-player proximity voice chat mod with howl-derived 3D/FDN reverb DSP and psychoacoustic Top-K spatial SFU.

Mod IDs and versions: miladyvoice 0.1.0-alpha.15.

**Runtime constraints**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| miladyvoice | neoforge | required | \[21.1.244,21.2) | client and server | runtime |
| miladyvoice | minecraft | required | \[1.21.1,1.21.2) | client and server | runtime |

Source: miladyvoice-neoforge-1.21.1-0.1.0-alpha.15.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.

<a id="mod-169b4446445d3424"></a>
### Misc Tweaks

**[1.4.5](https://www.curseforge.com/projects/1227334/files/8962822)** · client and server · [Source](https://www.curseforge.com/projects/1227334) · [Pack entry](../../../mods/misc-tweaks.pw.toml)

QoL additions and tweaks

Author links: [https://modrinth.com/mod/misctweaks](https://modrinth.com/mod/misctweaks)

Mod IDs and versions: misctweaks 1.4.5.

**Requires:** [Fzzy Config](f.md#mod-22255d7f3d4964f7).

**Optional integrations:** sodium (not in this catalogue).

**Dependencies and integrations**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| misctweaks | fzzy\_config | required | \[0.7.6,) | client and server | [Fzzy Config](f.md#mod-22255d7f3d4964f7) |
| misctweaks | sodium | optional | \[0.8.12,) | client and server | not indexed |

**Runtime constraints**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| misctweaks | neoforge | required | \[21,) | client and server | runtime |
| misctweaks | minecraft | required | \[1.21, 1.21.1\] | client and server | runtime |
| mixson\_backport (bundled) | neoforge | required | \[21.1.249,) | client and server | runtime |
| mixson\_backport (bundled) | minecraft | required | \[1.21, 1.21.1\] | client and server | runtime |

**Bundled modules:** mixson\_backport 2.2.0.

Source: misctweaks-neoforge-1.4.5+1.21.1.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.

<a id="mod-ee8aab15d7f1e1a6"></a>
### MmmMmmMmmMmm (Target Dummy)

**[1.21-2.1.2](https://www.curseforge.com/projects/225738/files/8903254)** · client and server · [Source](https://www.curseforge.com/projects/225738) · [Pack entry](../../../mods/mmmmmmmmmmmm.pw.toml)

Don't hurt me pls :S

Author links: [https://www.curseforge.com/minecraft/mc-mods/mmmmmmmmmmmm](https://www.curseforge.com/minecraft/mc-mods/mmmmmmmmmmmm)

Mod IDs and versions: dummmmmmy 1.21-2.1.2.

**Requires:** [Moonlight Lib](m.md#mod-f3a3b87b30d6d78f).

**Dependencies and integrations**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| dummmmmmy | moonlight | required | \[1.21-3.2.3,) | client and server | [Moonlight Lib](m.md#mod-f3a3b87b30d6d78f) |

**Runtime constraints**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| dummmmmmy | neoforge | required | \* | client and server | runtime |
| dummmmmmy | minecraft | required | \[1.21.1\] | client and server | runtime |

Source: dummmmmmy-1.21-2.1.2-neoforge.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.

<a id="mod-710f0a171edb995c"></a>
### Model Gap Fix

**[1.21-1.10](https://www.curseforge.com/projects/676136/files/5591286)** · client only · [Source](https://www.curseforge.com/projects/676136) · [Pack entry](../../../mods/model-gap-fix.pw.toml)

Removes small gaps in item and block models

Author links: [https://www.curseforge.com/minecraft/mc-mods/model-gap-fix](https://www.curseforge.com/minecraft/mc-mods/model-gap-fix)

Mod IDs and versions: modelfix 1.21-1.10.

Source: modelfix-1.21-1.10.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.

<a id="mod-335300a471217627"></a>
### ModernFix

**[5.27.26+mc1.21.1](https://www.curseforge.com/projects/790626/files/9101836)** · client and server · [Source](https://www.curseforge.com/projects/790626) · [Pack entry](../../../mods/modernfix.pw.toml)

Egregious, yet effective performance improvements for modern Minecraft

Author links: [https://modrinth.com/mod/modernfix](https://modrinth.com/mod/modernfix)

Mod IDs and versions: modernfix 5.27.26+mc1.21.1.

**Optional integrations:** [Just Enough Items (JEI)](j.md#mod-1004006ccdc38261).

**Dependencies and integrations**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| modernfix | jei | optional | \[15.8.0.11,) | client only | [Just Enough Items (JEI)](j.md#mod-1004006ccdc38261) |

**Runtime constraints**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| modernfix | neoforge | required | \[21.0.111-beta,) | client and server | runtime |
| modernfix | minecraft | required | \[1.21, 1.22) | client and server | runtime |

Source: modernfix-neoforge-5.27.26+mc1.21.1.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.

<a id="mod-551dbf31e5df9d2d"></a>
### Monocle

**[0.2.1.ms](https://www.curseforge.com/projects/1007288/files/6558728)** · client only · [Source](https://www.curseforge.com/projects/1007288) · [Pack entry](../../../mods/monocle.pw.toml)

Locator for Monocle

Mod IDs and versions: monocle\_locator 0.2.1.ms.

**Dependencies and integrations**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| monocle (bundled) | embeddium | required | \[1.0.7,) | client only | [Embeddium](e.md#mod-57d44798e7570fd6) |
| monocle (bundled) | iris | required | \[1.8.8+mc1.21.1\] | client only | [Iris Shaders](i.md#mod-727014f52652dece) |

**Runtime constraints**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| monocle (bundled) | neoforge | required | \[21.0.139-beta,) | client and server | runtime |
| monocle (bundled) | minecraft | required | \[1.21,1.21.1) | client and server | runtime |

**Bundled modules:** monocle 0.2.1.ms.

Source: monocle-0.2.1.ms.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.

<a id="mod-268599eacbc0d97e"></a>
### moonedit

**[0.1.0-alpha.7](https://github.com/virtualonno/miladycraft/releases/download/moonedit-0.1.0-alpha.7/moonedit-neoforge-1.21.1-0.1.0-alpha.7.jar)** · client and server · [Source](https://github.com/virtualonno/miladycraft/releases/download/moonedit-0.1.0-alpha.7/moonedit-neoforge-1.21.1-0.1.0-alpha.7.jar) · [Pack entry](../../../mods/moonedit.pw.toml)

Fast building and terrain editing for server operators.

Mod IDs and versions: moonedit 0.1.0-alpha.7.

**Runtime constraints**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| moonedit | neoforge | required | \[21.1.244,21.2) | client and server | runtime |
| moonedit | minecraft | required | \[1.21.1,1.21.2) | client and server | runtime |

Source: moonedit-neoforge-1.21.1-0.1.0-alpha.7.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.

<a id="mod-f3a3b87b30d6d78f"></a>
### Moonlight Lib

**[1.21.1-3.7.2](https://www.curseforge.com/projects/499980/files/9122548)** · client and server · [Source](https://www.curseforge.com/projects/499980) · [Pack entry](../../../mods/selene.pw.toml)

A small library with many cool unique features, from dynamic asset generation to dynamic villager schedules, data driven trades and Map Markers, simple multi loader utilities and more

Author links: [https://github.com/MehVahdJukaar/codecui](https://github.com/MehVahdJukaar/codecui) · [https://www.curseforge.com/minecraft/mc-mods/selene](https://www.curseforge.com/minecraft/mc-mods/selene)

Mod IDs and versions: moonlight 1.21.1-3.7.2.

**Used by:** [Advancement Frames](a.md#mod-89747730f0f03a5e), [Amendments](a.md#mod-bd590d768da86c55), [Every Compat (Wood Good)](e.md#mod-aa32e57b6ca918d4), [Fast Paintings](f.md#mod-85b9efe6b5aab508), [You've Goat to be Kidding Me!](y.md#mod-3e5f514dc482658c), [Heartstone](h.md#mod-a4bc3fc09bb27faa), [Storage Labels](s.md#mod-d18d01c088623c95), [MmmMmmMmmMmm (Target Dummy)](m.md#mod-ee8aab15d7f1e1a6), [Moyai](m.md#mod-162081d5e752266a), [Sawmill](s.md#mod-ee759f0940950107), [Smarter Farmers (farmers replant)](s.md#mod-59506f2f04d42fbe), [Every Compat (Stone Zone)](e.md#mod-ae133e9354062141), [Supplementaries Squared](s.md#mod-2d25f4be8d51e631), [Supplementaries](s.md#mod-4b803a144f5548d5).

**Optional dependency of:** [Cultural Delights](c.md#mod-7e889ea7a670c3b6).

**Runtime constraints**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| moonlight | minecraft | required | \[1.21.1\] | client and server | runtime |
| codecui (bundled) | neoforge | required | \* | client and server | runtime |
| codecui (bundled) | minecraft | required | \[1.21.1, 1.21.2) | client and server | runtime |

**Bundled modules:** codecui 1.21.1-1.4.7.

Source: moonlight-1.21.1-3.7.2-neoforge.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.

<a id="mod-7f700241af45263b"></a>
### More Dragon Eggs

**[5.0](https://www.curseforge.com/projects/358700/files/5746086)** · client and server · [Source](https://www.curseforge.com/projects/358700) · [Pack entry](../../../mods/more-dragon-eggs.pw.toml)

This mod makes it so a dragon egg spawns every time the dragon dies.

Mod IDs and versions: moredragoneggs 5.0.

Source: moredragoneggs-5.0.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.

<a id="mod-0822ce542daf0127"></a>
### More Functional Storage

**[1.2.3](https://www.curseforge.com/projects/1166695/files/7090881)** · client and server · [Source](https://www.curseforge.com/projects/1166695) · [Pack entry](../../../mods/more-functional-storage.pw.toml)

Addon for Functional Storage that adds more upgrades

Mod IDs and versions: morefunctionalstorage 1.2.3.

**Requires:** [Functional Storage](f.md#mod-d340f36488053f79).

**Dependencies and integrations**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| morefunctionalstorage | functionalstorage | required | \[1.21.1-1.5.5,) | client and server | [Functional Storage](f.md#mod-d340f36488053f79) |

**Runtime constraints**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| morefunctionalstorage | neoforge | required | \[21.1.0,) | client and server | runtime |
| morefunctionalstorage | minecraft | required | \[1.21.1, 1.22) | client and server | runtime |

Source: morefunctionalstorage-1.2.3.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.

<a id="mod-f312c16e7503c573"></a>
### More Mouse Tweaks

**[1.1.1+1.21.1](https://www.curseforge.com/projects/1134081/files/6958493)** · client only · [Source](https://www.curseforge.com/projects/1134081) · [Pack entry](../../../mods/moremousetweaks.pw.toml)

Enhances Mouse Tweaks by adding extra mouse functions.

Author links: [https://modrinth.com/project/S8drsznD](https://modrinth.com/project/S8drsznD)

Mod IDs and versions: moremousetweaks 1.1.1+1.21.1.

**Requires:** [Mouse Tweaks](m.md#mod-81ad8480d4d4dc7c).

**Optional integrations:** cloth-config (not in this catalogue).

**Dependencies and integrations**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| moremousetweaks | mousetweaks | required | \[2.26,) | client only | [Mouse Tweaks](m.md#mod-81ad8480d4d4dc7c) |
| moremousetweaks | cloth-config | optional | \[15,) | client only | not indexed |

**Runtime constraints**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| moremousetweaks | minecraft | required | \[1.21.1,1.21.2) | client and server | runtime |
| moremousetweaks | neoforge | required | \[21.1.22,) | client and server | runtime |

Source: moremousetweaks-neoforge-1.1.1+1.21.1.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.

<a id="mod-7bf62bd2fb03bd2a"></a>
### More Red

**[6.0.0.3](https://www.curseforge.com/projects/387638/files/5763286)** · client and server · [Source](https://www.curseforge.com/projects/387638) · [Pack entry](../../../mods/more-red.pw.toml)

This mod adds a bunch of redstone logic gate plate blocks. Once you've crafted and placed the blocks, you can rotate them by poking them with a stick.

Author links: [https://www.curseforge.com/minecraft/mc-mods/more-red](https://www.curseforge.com/minecraft/mc-mods/more-red)

Mod IDs and versions: morered 6.0.0.3.

**Used by:** [More Red x CC:Tweaked Compat](m.md#mod-69d0ae8da62b31a4).

**Runtime constraints**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| morered | neoforge | required | \[21.0.40-beta,) | client and server | runtime |
| morered | minecraft | required | \[1.21, 1.22) | client and server | runtime |

Source: morered-1.21.1-6.0.0.3.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.

<a id="mod-69d0ae8da62b31a4"></a>
### More Red x CC:Tweaked Compat

**[1.21.1-1.3.0](https://www.curseforge.com/projects/867286/files/6165477)** · client and server · [Source](https://www.curseforge.com/projects/867286) · [Pack entry](../../../mods/more-red-x-cc-tweaked-compat.pw.toml)

Adds support for More Red colored and bundled cables to CC:Tweaked computers

Author links: [https://www.curseforge.com/minecraft/mc-mods/more-red-x-cc-tweaked-compat](https://www.curseforge.com/minecraft/mc-mods/more-red-x-cc-tweaked-compat)

Mod IDs and versions: moreredxcctcompat 1.21.1-1.3.0.

**Requires:** [CC: Tweaked](c.md#mod-3bb24c1ba6637e95), [More Red](m.md#mod-7bf62bd2fb03bd2a).

**Dependencies and integrations**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| moreredxcctcompat | computercraft | required | \[1.114.4,) | client and server | [CC: Tweaked](c.md#mod-3bb24c1ba6637e95) |
| moreredxcctcompat | morered | required | \[6.0.0.2,) | client and server | [More Red](m.md#mod-7bf62bd2fb03bd2a) |

**Runtime constraints**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| moreredxcctcompat | neoforge | required | \[21,) | client and server | runtime |
| moreredxcctcompat | minecraft | required | \[1.21.1,1.22) | client and server | runtime |

Source: MoreRed-CCT-Compat-1.21.1-1.3.0.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.

<a id="mod-81ad8480d4d4dc7c"></a>
### Mouse Tweaks

**[2.26.1](https://www.curseforge.com/projects/60089/files/5637846)** · client only · [Source](https://www.curseforge.com/projects/60089) · [Pack entry](../../../mods/mouse-tweaks.pw.toml)

A mod that enhances the inventory management by adding various additional functions to the usual mouse buttons.

Author links: [https://minecraft.curseforge.com/projects/mouse-tweaks](https://minecraft.curseforge.com/projects/mouse-tweaks)

Mod IDs and versions: mousetweaks 2.26.1.

**Used by:** [More Mouse Tweaks](m.md#mod-f312c16e7503c573).

Source: MouseTweaks-neoforge-mc1.21-2.26.1.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.

<a id="mod-162081d5e752266a"></a>
### Moyai

**[1.21-2.1.7](https://www.curseforge.com/projects/577252/files/8971491)** · client and server · [Source](https://www.curseforge.com/projects/577252) · [Pack entry](../../../mods/moyai.pw.toml)

\*vine boom\* ???

Author links: [https://www.curseforge.com/minecraft/mc-mods/moyai](https://www.curseforge.com/minecraft/mc-mods/moyai)

Mod IDs and versions: moyai 1.21-2.1.7.

**Requires:** [Moonlight Lib](m.md#mod-f3a3b87b30d6d78f).

**Dependencies and integrations**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| moyai | moonlight | required | \[1.21-3.4.0,) | client and server | [Moonlight Lib](m.md#mod-f3a3b87b30d6d78f) |

**Runtime constraints**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| moyai | neoforge | required | \* | client and server | runtime |
| moyai | minecraft | required | \[1.21.1\] | client and server | runtime |

Source: moyai-1.21-2.1.7-neoforge.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.

<a id="mod-fedf8176caf2ffa9"></a>
### MrCrayfish's Furniture Mod: Refurbished

**[1.0.22](https://www.curseforge.com/projects/897116/files/7473565)** · client and server · [Source](https://www.curseforge.com/projects/897116) · [Pack entry](../../../mods/refurbished-furniture.pw.toml)

The next generation of MrCrayfish's Furniture Mod, built from the ground up with brand-new blocks, models, original sounds, and gameplay mechanics. Experience the new yet familiar charm of the original mod, and furnish your house with the hundreds of new and original decorations and functional blocks. Jump into new gameplay mechanics with the introduction of the electricity system to power all your appliances and electronics.

Author links: [https://mrcrayfish.com/mods/furniture\_refurbished](https://mrcrayfish.com/mods/furniture_refurbished)

Mod IDs and versions: refurbished\_furniture 1.0.22.

**Requires:** [Framework](f.md#mod-c4b2f6fcc346a545).

**Used by:** [CFM Refurbished: Watt About Power?](c.md#mod-775235dfa1aa4a12).

**Dependencies and integrations**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| refurbished\_furniture | framework | required | \[0.13.10,) | client and server | [Framework](f.md#mod-c4b2f6fcc346a545) |

**Runtime constraints**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| refurbished\_furniture | neoforge | required | \[21.1,) | client and server | runtime |
| refurbished\_furniture | minecraft | required | \[1.21.1,) | client and server | runtime |

Source: refurbished\_furniture-neoforge-1.21.1-1.0.22.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.

<a id="mod-72ac5f0007168fdd"></a>
### Music Box

**[0.5.3](https://www.curseforge.com/projects/936499/files/6546489)** · client and server · [Source](https://www.curseforge.com/projects/936499) · [Pack entry](../../../mods/cc-mb.pw.toml)

Punch your song on the note grid and play it with the music box. Found more: https://github.com/C20C01/MusicBox

Mod IDs and versions: cc\_mb 0.5.3.

**Runtime constraints**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| cc\_mb | neoforge | required | \[21,) | client and server | runtime |
| cc\_mb | minecraft | required | \[1.21.0,1.22) | client and server | runtime |

Source: cc\_mb-neoforge-1.21.0-0.5.3.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.

<a id="mod-497edc9d10c9ee94"></a>
### Mysterious Mountain Lib

**[1.2.15-1.21.1](https://www.curseforge.com/projects/368098/files/7878548)** · client and server · [Source](https://www.curseforge.com/projects/368098) · [Pack entry](../../../mods/mysterious-mountain-lib.pw.toml)

This is the library for Syameimaru Zheng's most of mods.

Mod IDs and versions: mysterious\_mountain\_lib 1.2.15-1.21.1.

**Runtime constraints**

| From | Dependency | Kind | Version range | Side | Found in pack |
| :--- | :--- | :--- | :--- | :--- | :--- |
| mysterious\_mountain\_lib | neoforge | required | \[21.1.0,) | client and server | runtime |
| mysterious\_mountain\_lib | minecraft | required | \[1.21.1,1.22) | client and server | runtime |

Source: mysterious\_mountain\_lib-1.2.15-1.21.1.jar · META-INF/neoforge.mods.toml. Exact descriptor bodies and SHA-256 identities are retained in the structured snapshot.
