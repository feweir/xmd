# XMD End-User Licence Agreement

Version 1.0, 29 December 2026. Copyright © 2026 Matteo Garzelli. All rights
reserved.

The Software is licensed by Matteo Garzelli, Livorno, Italy ("we", "us"),
contact factor.gpus@gmail.com. XMD (XLab Manufacturing Design) is the product
name.

XMD ("the Software") is the XMD desktop application, the `xmd-cli` engine, the
`xmd` Python package (installed with `pip install xlab-xmd`), and their updates. It is licensed, not sold. By installing
or using it you agree to this Agreement. If you do not agree, do not install or
use it.

## 1. Which licence you have

XMD is free for personal use (section 1.1). Commercial licences (Startup and
Enterprise) are coming soon and are not sold yet (sections 1.2 and 1.3). Every
feature is available under every licence; they differ only in who may use the
Software and for what.

| | Who | Cost | Licence key |
|---|---|---|---|
| **Personal** | An individual, for non-commercial purposes; students and teaching staff (1.1) | Free | None |
| **Startup** | A company admitted to the XMD Startup Programme | Coming soon | Signed licence file |
| **Enterprise** | Any other company or organisation | Coming soon | Signed licence file |

### 1.1 Personal use

You may install and use the Software free of charge, on any number of your own
devices, for **personal, non-commercial purposes**: learning, hobby projects,
personal research, and building things for yourself.

Personal use does **not** include use on behalf of, or for the benefit of, a
company or other organisation, or work you are paid for (including freelance
and consulting work), or designing products that are sold. Those need a
commercial licence (sections 1.2 and 1.3).

**Education.** Students and staff of schools and universities may also use the
Software under these personal terms for teaching, coursework and
non-commercial academic research.

### 1.2 Enterprise use

**Enterprise licences are not sold yet.** If you want to use the Software
commercially before they are, write to factor.gpus@gmail.com; any such use
needs a written agreement with us. When Enterprise licences are available, an
organisation may use the Software commercially under one.
The fee is set by the organisation's annual revenue in the band agreed when the
licence is bought, and the licence states:

- the organisation it is issued to;
- the number of seats (named people who may use the Software; one person may
  use their seat on several devices);
- the date it expires.

The organisation is responsible for its staff and contractors staying within
the number of seats. The Software does not count seats; we may ask once a year
for a written confirmation of the number of users.

### 1.3 Startup Programme

**The Startup Programme is not open yet (coming soon).** To be told when it
opens, write to factor.gpus@gmail.com. When it opens, a company admitted to the XMD Startup Programme receives a Startup licence that
allows commercial use free of charge until the **programme end date** stated in
the licence. After that date the company may buy an Enterprise licence at the
lifetime discount offered on admission, and receives the credits on Factor (the
GPU rental service operated by the same owner) that the programme offers. The
eligibility criteria, the length of the programme, the discount and the credits
will be set out in the programme's admission terms, published when the
programme opens, which will form part of this Agreement for programme members.

### 1.4 Licence files

Startup and Enterprise licences are delivered as signed licence files. A
licence file is personal to the organisation named in it. You must not share it
outside that organisation, alter it, or create licence files yourself.

If a licence expires, the Software keeps working and reminds you to renew; the
right to use it commercially ends with the licence (see section 6).

## 2. What you may not do

Except as expressly allowed by this Agreement or by law that cannot be excluded,
you may not:

- copy the Software except to install it and keep reasonable backups;
- sell, rent, lend, sublicense or distribute the Software, or offer it as a
  hosted service to third parties;
- reverse engineer, decompile or disassemble the Software, except to the extent
  the law expressly permits this despite this restriction (for example, for
  interoperability in the European Union);
- remove or change copyright notices or this Agreement;
- circumvent, disable or tamper with the licence checks, or use a licence file
  that was not issued to you.

## 3. What stays yours

- **Your work.** Models, designs, simulation results, scripts, notebooks and
  any other files you create with the Software belong to you. We claim no rights
  in them.
- **Your code.** Programs you write that use the `xmd` Python API, or that call
  `xmd-cli`, are yours, and you may distribute them. Anyone running them needs
  their own right to use the Software.
- **Skills and documentation.** Agent skill files (`SKILL.md` and the files
  beside them), examples and documentation installed into your projects may be
  kept, edited and shared as part of your projects.

## 4. Updates and data

- **Update checks.** At most once a day, and whenever you ask, the Software
  asks labs.getfactor.dev whether a newer version exists. The request contains
  only the platform, the processor type and the installed XMD version. We count
  these checks per version, platform and country (taken from the request's
  network location and not stored with it); we do not store your IP address and
  set no cookies. You can turn the automatic check off in the app (**XMD →
  License… → Check automatically**) or, for the Python package and `xmd-cli`,
  with the environment variable `XMD_NO_UPDATE_CHECK=1`. Details are in the
  privacy policy at https://labs.getfactor.dev/legal/privacy.
- **Your work stays on your computer.** The Software sends nothing about your
  models, projects, files or results, unless you choose to use an online
  service (for example running a job on Factor), which has its own terms.
- Licence files are verified on your own computer. The Software does not
  contact any server to check a licence.
- The Software contains no telemetry, analytics or crash reporting. If any is
  ever added, it will be off unless you turn it on, and it will be described
  here and in the privacy policy before it is released.

## 5. Third-party software

The Software includes open-source components under their own licences (for
example MIT and Apache-2.0). Their notices are shipped with the Software in
`THIRD-PARTY-NOTICES.html`. Nothing in this Agreement limits your rights under
those licences for those components.

## 6. Term and termination

This Agreement lasts until terminated. It terminates automatically if you
breach it and do not cure the breach within 30 days of notice. A Startup or
Enterprise licence also ends on its expiry date unless renewed. When the
Agreement ends you must stop using the Software, except that you may continue
under the Personal terms if you are eligible for them.

## 7. No warranty

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS
FOR A PARTICULAR PURPOSE AND NON-INFRINGEMENT.

Engineering software produces approximations. Simulation, optimisation and
geometry results must be checked by a qualified person before they are used to
make or certify anything. You are responsible for decisions you make based on
the Software's output.

## 8. Limitation of liability

TO THE MAXIMUM EXTENT PERMITTED BY LAW, IN NO EVENT SHALL THE COPYRIGHT HOLDER
BE LIABLE FOR ANY INDIRECT, INCIDENTAL, SPECIAL OR CONSEQUENTIAL DAMAGES, OR
LOSS OF PROFITS, DATA OR BUSINESS, ARISING FROM OR RELATED TO THE SOFTWARE.
FOR PERSONAL USE, TOTAL LIABILITY IS LIMITED TO EUR 50. FOR COMMERCIAL USE,
LIABILITY IS AS SET OUT IN THE WRITTEN AGREEMENT FOR THAT USE. Nothing
in this Agreement limits liability that cannot be limited by law, or the
statutory rights of consumers.

## 9. Export

You must comply with the export-control and sanctions laws that apply to the
Software and to your use of it.

## 10. General

- **Governing law and courts.** This Agreement is governed by Italian law. The
  courts of Livorno, Italy, have jurisdiction. If you are a consumer, you keep
  the protection of the mandatory laws of the country where you live, and you
  may also bring proceedings in the courts there.
- A signed agreement between us and an organisation (for example an Enterprise
  order form) takes precedence over this Agreement where they conflict.
- We may change this Agreement for future versions of the Software; the
  version that came with your copy applies to it.
- If a provision is unenforceable, the rest of the Agreement remains in effect.
- Contact: factor.gpus@gmail.com (Matteo Garzelli, Livorno, Italy).
