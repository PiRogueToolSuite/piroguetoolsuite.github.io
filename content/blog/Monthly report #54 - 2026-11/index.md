---
title: Monthly report n⁰54 - 2026-11
description: "Monthly report of the activities on the PiRogue Tool Suite project"
lead: "PiRogue tool suite (PTS) is an open-source tool suite that provides a comprehensive mobile forensics and digital investigations platform."
summary: "The new PTS documentation is live, the workshop materials and the Debian 13 upgrade are complete, and the final version of the PiRogue Grafana dashboard has been delivered."
date: 2026-11-29
lastmod: 2026-11-29
draft: false
weight: 50
type: blog
outputs:
   - 'html'
   - 'email'
contributors: ["Esther Onfroy"]
categories: ['activity reports']
toc_enabled: true
toc_start_level: 2
toc_end_level: 2
toc_ordered: false
---

# Project overview
PiRogue Tool Suite (PTS) provides a platform combining analysis tools, knowledge management, incident response management and artifact management, which allows civil society organizations with limited resources to equip themselves at a low cost. The project consists of an open source tool suite that provides a comprehensive mobile device forensics and digital investigations platform.
* Website: [pts-project.org](https://pts-project.org)
* Email: `hello [at] pts-project.org`
* GitHub: [Source code](https://github.com/PiRogueToolSuite) - [Roadmap](https://github.com/orgs/PiRogueToolSuite/projects/3/views/4)
* Get support: [Discord](https://discord.gg/qGX73GYNdp)
* Support us: [OpenCollective](https://opencollective.com/pts)

---

# 📢 Announcements
* **The new PTS documentation is live** at [doc.pts-project.org](https://doc.pts-project.org). It is organized around use cases and practitioner workflows, follows the [Diátaxis](https://diataxis.fr/) framework, and includes the feedback we received from the community on the draft.
* **PiRogue 3.0.0 now runs on Debian 13.** [New images for Raspberry Pi](https://github.com/PiRogueToolSuite/pirogue-images/releases/tag/arm64_v3.0.0) are available for the Pi 4 (official) and the Pi 5 (experimental), and the installation instructions were tested on other setups, including a VPS in VPN mode. More details in DEBAMAX's [blog post](https://debamax.com/blog/2026/11/05/pirogue-tool-suite-the-debian-13-edition/).
* **The final version of the PiRogue Grafana dashboard** has been delivered by [Vaibhav Bhawsar](https://recombine.net/) from the [Impact & Engagement Lab](https://www.opentech.fund/labs/impact-engagement-lab/). It will be part of the next PiRogue release.
* **The updated workshop materials** for PiRogue, Colander and Octopus are available on [GitHub](https://github.com/PiRogueToolSuite/pts-workshops).
* **No community meeting in December**, since the last Friday of the month is Christmas Day. Our next community meeting is on Friday, January 8th, 2027 at 2pm CET, [join us on Google Meet](https://meet.google.com/arx-tpra-euz).

# 🎉 Impacts and results
With the new documentation, we addressed the main gap identified by The Engine Room in their UX research, the previous documentation was written for expert users and was hard to adopt for non-technical practitioners. It now offers step-by-step guides in plain language for each major use case. This month we also closed both activities of the extension, the documentation restructure and the workshops preparation.

Organizations that self-host Colander now get a safer deployment by default. The quick deploy enables authentication on Elasticsearch and Redis, the backup and restore scripts take into account the findings of the security audit, and images can be pulled from other registries, including caches or locally built images.

The Debian 13 upgrade keeps PiRogue on a supported base system, and the experimental Pi 5 image no longer depends on Raspberry Pi OS packages. Along the way, we reported a fix for the broken Frida build system [upstream](https://github.com/frida/frida-tools/pull/207).

The new Grafana dashboard makes it easier for analysts to investigate a single device or a single network flow.

Interest in PTS keeps growing outside our usual circles. A community reached out to us for a Colander and PiRogue training, and a university forensics lab contacted us about an advisory role on a forensic process adapted to civil society needs.

# 📒 Activity report

You can find more details about the different activities in the [project roadmap](https://github.com/orgs/PiRogueToolSuite/projects/3/views/4).



## 📦 USX2 - Documentation restructure


#### This month
This was the final month of the extension. We finished updating the documentation, and it is now live on our website: doc.pts-project.org

We integrated the community feedback we received on the draft and restructured the content following [Diátaxis](https://diataxis.fr/)
The documentation work planned under this extension is complete, so we are closing this user story. From now on, documentation updates will be part of our recurring  tasks.





## 📦 USX3 - Workshops preparation


#### This month

We finished updating the workshop materials for PiRogue, Colander and Octopus, including the slides and practical cases. You can see the changes at [github.com/PiRogueToolSuite/pts-workshops](https://github.com/PiRogueToolSuite/pts-workshops). This completes the activity, so we are closing it.

An anonymous  community we are not disclosing their information on their request, also reached out to us for a training on Colander and PiRogue.

#### Next month

We will follow up with them to plan the training using the new workshop materials, and continue with our recurring activities.












## 📦 US12 - System engineering and administration
The continuous infrastructure management keeps production systems stable and available through routine operational tasks, monitoring, and environment integrity checks, improving service reliability for hosted users and enhancing deployment packages for organizations that self-host their PTS stack.

### Overview of the different activities
* 🔁 D4-1 recurring system administration activities
* 🔁 D4-2 Kubernetes deployment support
* 🔁 D4-3 PiRogue isolation



### D4-1 recurring system administration activities
#### This month

##### Ansible

We fixed backup/restore script to both handle the feedbacks of the security audit and adapt to the new quick deploy architecture.
Users are now allowed to pull docker images from other registries than the default ones opening the possibility to use caches or locally built docker images.
Ansible playbooks have been updated to provision elasticsearch and redis with authentication enabled.

##### Colander quick deploy

We enabled the authentication on both elasticsearch and redis instances to harden the colander deployment making more difficult to access those systems in the case where an actor would gain access to the network stack of colander.
We provided a way to deploy an image from another registry if needed so we can have a colander deployment using a custom image or use another (cache) registry. We changed how colander docker image is built so we use the exact same recipe to build the image regardless we are doing it on a local environment or from the CI pipelines.
We also enabled the build of colander docker image for pull requests so we can test/review a proposed changed more easily by just pulling the image from the github registry.

#### Next month
We will continue with our recurring activities.




## 📦 US100 - Documentation
Documenting the project is key in its usability. We are continuously documenting the different tools and features we develop and build new learning materials to facilitate skills development.

#### This month

The new PTS documentation is now live on [link](https://doc.pts-project.org). Before publishing, we reorganized it following the [Diátaxis](https://diataxis.fr/) framework and integrated community feedback. The source is  available on GitHub at [github.com/PiRogueToolSuite/documentation](https://github.com/PiRogueToolSuite/documentation)

#### Next month

We will keep the documentation up to date as features change, and continue with our recurring activities.



## 📦 US101 - Software maintenance
Outdated dependencies carry unpatched vulnerabilities; unmaintained images eventually stop working. This work package encompasses support of core PTS components through timely updates, bug resolution, and dependency management, with particular emphasis on security updates.

### Overview of the different activities
* 🔁 D1-1 maintenance
* 🔁 D1-2 support Debian 13
* 🔁 D1-3 support Debian 14
* 🔁 D1-4 testing and qualification setup
* 🔁 D1-5 support Web extension Manifest v3



### D1-1 maintenance
#### This month
##### Security
The security hardening campaign for **Colander**'s codebase is progressing as planned. A new phase has been initiated, introducing patches to both the REST API and its corresponding client components to align with the best practices recommended by **SRLabs**.

#### Next month
We will continue to resolve remaining opened security issues.
We will continue the maintenance of the tools, Debian packages we maintain and Colander ecosystem.

### D1-2 support Debian 13
#### This month

The upgrade to Debian 13 basically meant preparing a new PPA with updated PiRogue packages (versioned as 3.x for clarity), fixing a few incompatibilities with the new Python version (upgraded from 3.11 to 3.13), and also taking some time to catch up with newer upstream releases of [Frida](https://frida.re/) and [NFStream](https://www.nfstream.org/). The experimental Pi 5 image was modified to no longer depend on any packages from the Raspberry OS project, and to use Debian-provided Linux packages instead.

More details can be found in DEBAMAX's [PiRogue Tool Suite's Debian 13 edition](https://debamax.com/blog/2026/11/05/pirogue-tool-suite-the-debian-13-edition/) blog post.

The [brand new PiRogue images for Raspberry Pi](https://github.com/PiRogueToolSuite/pirogue-images/releases/tag/arm64_v3.0.0) and installation instructions for all other setups were confirmed to result in a fully-functional PiRogue 3.0.0 environment with various setups: Pi 4 (official image), Pi 5 (experimental image), and Scaleway-hosted VPS (in the VPN operating mode).

#### Next month
Nothing as this task is now complete.

#### Challenges
Frida integration was challenging as the upstream build system has been broken for a while but we managed to deploy a fix locally (also [reporting the issue/fix upstream](https://github.com/frida/frida-tools/pull/207)). Also, since the DEBAMAX/Defensive Lab Agency sprint in April that validated the new approach for the experimental Pi 5 image, some regression actually broke Pi 5 support. Until [a full investigation](https://github.com/PiRogueToolSuite/pirogue-images/issues/9) is concluded, a temporary solution has been implemented and confimed to work transparently.

### D1-4 testing and qualification setup
#### This month
Evaluations of various virtualization solutions are ongoing to simulate the most heterogeneous **PiRogue** ecosystem possible, reflecting the wide diversity of potential deployment configurations. A final decision has not yet been reached, as each evaluated platform presents distinct trade-offs.

#### Next month
Once a virtualization solution is selected, the final implementation of the build, deployment, and testing automation workflows will be published and documented.

## 📦 US102 - Community and outreach
Given the success of events, webinars and demos with members of the civil society, NGOs and security researchers, we continue with our outreach plan. We organize trainings and demonstration sessions as well as creating spaces for the community to share feedback and request new features via our mailing list, GitHub issues or Discord server.
We analyze one Android app that has received the community's interest (ex COP28 app) per month. The application to be analyzed is chosen by the community. The analysis report is first privately shared with the community and one month later it is publicly released.

We organize monthly calls open to all members of the community to share project updates and get the community’s feedback.

#### This month
We held our monthly community meeting on Friday, November 27th.
Researchers from the Digital and Cyber Forensics Science program at Sam Houston State University (Texas) also got in touch with us. They are working on a forensic process adapted to civil society needs. For phones, it would rely on collection methods the community already uses, such as bug reports and sysdiagnose, and any data exchanged with partner tools would be JSON, compatible with MVT and Colander. We had a first call to talk about an advisory role for PTS and Defensive Lab Agency. That would mean technical advice and helping implement and test the process, without sharing any data. It is still early, and we are doing due diligence before we commit to anything.

#### Next month

The Engine Room will start meeting our users and the partners we identified, to better understand their needs. We will support them through this phase, follow up with the Sam Houston State University team, and continue with our recurring activities. We will not conduct a community meeting during December, apart from the one scheduled by TER at the beginning of December, as our monthly community meeting are on the last Friday of each month and it coincides with Christmas even
Our next community meeting is scheduled for Friday, January 8th, 2026 at 2pm CET, [join us on Google Meet](https://meet.google.com/arx-tpra-euz)




## 📦 US104 - Product management


#### This month

[Vaibhav Bhawsar](https://recombine.net/) from the [Impact & Engagement Lab](https://www.opentech.fund/labs/impact-engagement-lab/) delivered his final work on the PiRogue Grafana dashboard. This last round of changes makes it much easier to investigate a single device or a single network flow.

A new Community ID filter narrows every chart and table to a single network flow, and clicking the time of a row in the Flows or Alerts tables does the same. All filters (device, country, application, risk) now apply the same way across the whole dashboard. New charts show application categories, contacted countries, the most active devices, traffic direction, upload vs download, server organizations (ASN owners) and destination hostnames. A new detailed Suricata alerts table sits next to the existing signatures summary, and the Flows table shows much more detail for each flow. Several panels were also renamed to make them clearer.
This wraps up Vaibhav's engagement with us. Thanks again to him and to the Impact & Engagement Lab for their support.

#### Next month

We will go over the final changes with Vaibhav, include the updated dashboard in the next PiRogue release,and continue with our recurring activities.



