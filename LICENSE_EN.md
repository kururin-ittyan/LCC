# Low Copyright Custom License v2.5 (English Reference Translation)

> **Important Notice**: This is an unofficial English reference translation provided for convenience. Per **Article 17**, the **Japanese version (`LICENSE`) always prevails** in the event of any discrepancy or ambiguity in interpretation.

**[Application information]** A person applying this license must replace the parenthesized fields below with their own project's information. (In the event of any discrepancy, the Japanese version prevails.)

"The Project" means "(project name)".
Copyright (c) (year) (copyright holder)
Distribution source: (distribution URL)
Contact: (contact URL)
Applicable version: (choose and state either "v2.5 or any later version" or "v2.5 only". See Article 15.)
Geographical restriction: (only if a geographical restriction is imposed under Article 14, paragraph 2, state the excluded countries or regions here; otherwise delete this line.)

---

## Preamble

This license is a custom weak-copyleft license intended to grant users of the project named at the head of this license and its accompanying materials (hereinafter referred to as the "Project") the freedom to use, research, modify, and leverage AI with the Project, while returning improvements to the Project itself back to society and the AI ecosystem.

---

## Article 1 (Definitions)
1. **"Project"** means, for the project named at the head of this license, the entirety or any part of the program, source code, data, documents, other materials, and accompanying materials distributed under this license.
2. **"Modified Project"** means a derivative work created by making modifications, translations, feature additions, or AI-generated changes to the Project.
3. **"Work That Uses the Project (Using Work)"** means an independent work that operates by linking with, combining with, incorporating, or calling the Project (or a Modified Project).
4. **"Original Author"** means the copyright holder who applies this license to the Project.
5. **"AI System"** means artificial intelligence, large language models (LLMs), machine learning models, bots, autonomous agents, and automated programs that operate or control them.

## Article 2 (Grant of Rights and Scope)
Subject to compliance with all terms and conditions of this license, the original author grants you a non-exclusive, royalty-free right to copy, execute, research, modify, process and train AI with, and redistribute the Project.

## Article 3 (Acceptance of License: No Forced Acceptance)
You are not required to sign this license and are therefore not forced to accept it. However, nothing other than this license grants you permission to modify, distribute, or use the Project or a Modified Project for AI training. Accordingly, if you modify, distribute, or use the Project for AI training, you are deemed to have agreed to all terms and conditions of this license.

## Article 4 (Permission for Research Use and AI Analysis/Modification)
1. Free use of the Project for academic research, education, and technical verification is permitted.
2. Feeding the Project's source code and accompanying materials into AI Systems for analysis, summarization, retrieval-augmented generation (RAG), question answering, and similar tasks is explicitly permitted.
3. Using AI Systems or autonomous AI agents to generate, fix, optimize, translate, and modify the Project's source code is permitted.

## Article 5 (Permission for AI Training and Substantive Disclosure Clause)
1. **[Principle]** Use of the Project for training an AI System is permitted only if the conditions of this Article are satisfied. The purpose of this Article is not to permit withholding functions that a Covered Model should have. Whether disclosure has occurred is determined substantively by whether general users can actually use the function, not by names, form, or plan labels.
2. **[Covered Model]** "Covered Model" means an AI model created, updated, derived, or distilled where programs, definitions, formats, specifications, data, documents, or other materials included in the Project materially contributed to pre-training, additional training, fine-tuning, reinforcement learning, distillation, synthetic data generation, model selection, or similar processes. A model is a Covered Model even if a contractor, affiliate, partner, or other third party was involved, or if it was distilled from a Covered Model as teacher, so long as the contribution was material. Merely reading the Project, obtaining a general idea, or developing independently without reliance on the Project does not make a model a Covered Model. Successor models and updated versions are each subject to this Article if they are Covered Models.
3. **[Substantive disclosure obligation]** For each Covered Model, one of the following must be satisfied: (a) **Weights disclosure**: disclose the Covered Model's weights and related materials under paragraph 4; or (b) **Available provision**: provide the Covered Model in a usable form under paragraph 5. Disclosure of a different model does not substitute for disclosure of the Covered Model itself. Substantive disclosure by the chosen method must be maintained while the Covered Model or its functions continue to be used.
4. **[Weights disclosure]** Weights disclosure counts as disclosure under this Article only if all of the following are met: (a) In addition to the weights, disclose configuration, tokenizer, generation settings, chat template, code necessary for inference, and other elements necessary to actually run the Covered Model. Withholding a LoRA, adapter, additional module, or similar component that carries a major function, so that the major functions cannot be reproduced from what is disclosed, is not permitted. (b) Recipients may use it commercially, modify it, and redistribute it; redistribution must carry forward this license notice and the disclosure conditions of this Article. (c) The acquisition price is free or a one-time acquisition within a price range that is reasonable for a general upper-tier plan. A form in which stopping recurring payment makes an acquired Covered Model unusable is not permitted. (d) Acquisition must not be limited to specific corporations, partners, screened persons, or other limited persons. Ordinary account creation, payment, and agreement to license notices that general acquirers can complete through normal procedures are excepted.
5. **[Available provision]** Available provision counts as disclosure under this Article only if all of the following are met: (a) General individuals or corporations can apply, contract, and use it through normal procedures. Limiting contracts to corporations is not itself prohibited, but forms where only specific corporations, partners, or discretionarily screened companies can contract, or where capital, minimum contract amount, minimum seats, or other conditions mean in substance only large enterprises can contract, are not permitted. (b) The price is within a range reasonable for a general upper-tier plan. Price is judged comprehensively, including minimum seats, minimum contract period, initial fees, mandatory additional charges, the amount actually usable, and market prices for similar services, not only the displayed price. A form premised on contracts of one million or ten million yen scale is in principle not disclosure. (c) Functions the Covered Model should have must not be wholly excluded from general provision. Such functions include those usable by design or training, actually used internally, by specific customers, or through non-public APIs, advertised or documented functions, and functions enableable by settings or access permission. (d) Quantitative limits on number of uses, token volume, concurrency, speed, and similar matters are permitted. However, a form in which even the highest general plan cannot use a major function category at all, or quantitative limits make major functions substantively unusable, is not permitted. (e) Development, coding, research, and other modes are judged by the functions actually usable, not their names. These are examples, and this paragraph also applies to other functions the Covered Model should have.
6. **[Internal research and experiment grace period]** If a Covered Model is used only for internal research or experiments, substantive disclosure is deferred up to a total of 120 days from the start of training. At 30 days from the start of training, report that it is being used for research, the outlook until disclosure, and the planned disclosure timing. Thereafter, reconsider the disclosure timing every two weeks and promptly report any change; also report the current status every 30 days. A summary of reports is made public and details are reported to the original author. The grace period ends when external provision or commercial use begins. After the grace period ends or the maximum period expires, either substantively disclose or stop using the Covered Model. The grace period may be extended only with the permission of all developers.
7. **[Safety and legal exception]** Only where prohibited by law or where there is a serious safety risk may the method or scope of substantive disclosure be limited to the minimum necessary extent. This exception may not be used to keep major functions permanently undisclosed for commercial convenience, competitive advantage, reputation management, or other general business judgment.
8. **[Flow-down]** A person who derives, distills, modifies, redistributes, or provides a Covered Model must carry forward the disclosure conditions of this Article to the derived model and similar models. The obligations of this Article may not be evaded through affiliates, contractors, redistributors, or other third parties.
9. **[Violation and cure]** If this Article is violated, it must be cured within 14 days from receipt of notice of the violation. If not cured within 14 days, use of the Covered Model and the Project must stop until cure is complete. For violations of this Article, this paragraph takes precedence over Article 13.
10. **[Interpretation]** This Article does not permit nominal disclosure, form-only provision, or disclosure that is substantively unusable. If interpretation of this Article is in doubt, the criterion is whether general users can actually use the functions the Covered Model should have.
## Article 6 (Applicability to AI and Automated Systems)
All rights, conditions, and obligations set forth in this license apply equally to access, analysis, modification, training, and distribution performed by AI Systems as well as by humans directly. When using the Project through an AI System, the operator, developer, or owner of that AI System bears legal responsibility for fulfilling all obligations under this license.

## Article 7 (Attribution and Link to Original Author)
When incorporating and using or distributing the Project or a Modified Project within software, a system, or a service, you must clearly state all of the following in documentation, a credits screen, or another location easily visible to users:
- (a) That "the Project" (the project name stated at the head of this license) is incorporated.
- (b) The original author's copyright notice (as stated at the head of this license).
- (c) A valid direct hyperlink to the original author's distribution source (the distribution URL stated at the head of this license).

## Article 8 (Distribution of Modified Projects and Source Disclosure: Weak Copyleft)
If you modify the Project to create a "Modified Project" and distribute or publish it to third parties, you must fulfill all of the following conditions:
- (a) License the entire Modified Project free of charge under the same terms as this license.
- (b) Make the complete corresponding source code (including build scripts, etc.) of the Modified Project available to users free of charge or for no more than actual distribution cost, using either method below:
  - Provide the source code concurrently with distribution in a public repository or similar location accessible free of charge without authentication, and maintain it for at least **3 years** from the date of last distribution.
  - Where continuous online publication is difficult (such as binary distribution in embedded products), provide a written notice or accompanying guide valid for at least **3 years** from the date of last distribution offering to supply the source code upon request free of charge or for no more than actual distribution cost.
- (c) Clearly state the modified sections and modification dates in the source code and documentation.
- (d) Include an unmodified copy of the full text of this license, along with existing copyright notices and warranty disclaimers.

## Article 9 (Using Works, Relinking Guarantee, and Exception for Inseparable Incorporation)
1. For a "Using Work" that merely calls and uses the Project, this license's source-disclosure obligation does not extend to it, and the Using Work may be distributed or sold with closed (proprietary) source code.
2. **[Relinking Guarantee]** When distributing a Using Work incorporating the Project (or a Modified Project), you must in principle take one of the following measures to enable users to independently modify/update the Project portion and recombine (replace) it with the Using Work, unless the exception in paragraph 3 applies:
   - Use dynamic linking (DLL, `.so`, `.dylib`, etc.) so the Project's constituent files can be replaced on their own.
   - If static linking (combining into a single binary) is used, provide the Using Work's object files (`.o`, etc.) or source code so users can relink against a Modified Project to regenerate the executable.
   - For embedded devices or similar products, provide instructions and necessary information enabling users to install and run firmware containing a modified version of the Project on the device.
3. **[Exception for Incorporation Inseparable by Nature]** Where, by the nature of the Project, code derived from the Project is necessarily incorporated into the Using Work's binary through template instantiation, inline expansion, macro expansion, or the like, so that the Project portion cannot be separated and replaced, and the Project itself has **not** been modified, the incorporated portion is deemed part of the "Using Work," and source-disclosure obligations, relinking obligations (paragraph 2), debugging reverse-engineering permission (paragraph 4), and copyleft conditions do **not** apply to the Using Work as a whole.
4. **[Minimal Reverse Engineering for Debugging]** Only where paragraph 2 applies, the distributor must permit users to reverse engineer the Using Work to the minimum extent technically necessary solely to verify behavior and fix defects (debug) in the Modified Project portion. This permission does not authorize extracting, copying, or reusing the Using Work's proprietary algorithms or confidential information to build competing products, and does **not** apply to unmodified Using Works covered by the exception in paragraph 3.

## Article 10 (Combination with Independent Works)
You may bundle the Project (or a Modified Project) with other independent works not based on the Project into a single file (such as a single shared library or archive). Even in that case, you must satisfy all terms of this license applicable to the Project portion (source code disclosure, relinking means, attribution, AI usage conditions, etc.), and may not evade the obligations of this license by citing the licenses of other works.

## Article 11 (Direct Licensing and Prohibition of Additional Restrictions)
1. When redistributing copies of the Project or a Modified Project, each recipient receives a license directly from the original author—not from the redistributor—under this license.
2. You must not impose any additional restrictions not stated in this license (such as proprietary terms, NDAs, or extra license conditions) on the Project or Modified Project itself. This article does not impede fulfillment of the substantive disclosure obligation under Article 5.

## Article 12 (Request to Notify the Original Author upon Modified Distribution)
If you distribute or publish a modified work (either a standalone Modified Project or a product/service incorporating one) to third parties, the original author—who also uses the Project and wishes to follow its improvements and evolution—would greatly appreciate it if you shared the distribution URL and a brief summary of your modifications via the contact URL stated at the head of this license. (This clause is a voluntary community request; failing to notify does not terminate or affect your rights under this license.)

## Article 13 (Automatic Termination and Cure Provision)
1. If you violate any condition of this license (excluding the voluntary request in Article 12), your rights under this license terminate automatically.
2. However, if you cease and cure all violations, your rights are reinstated provisionally unless the original author notifies you otherwise. Furthermore, if you cure all violations within **30 days** of receiving the first written or electronic notice of violation (email, GitHub Issue, etc.) from the original author, your rights are reinstated permanently. Intentional/bad-faith violations or repeated occurrences of the same violation are excluded from reinstatement under this paragraph.
3. Third parties who received copies from you in compliance with this license retain their rights as long as they continue to comply.

## Article 14 (No Legal/Patent/Contractual Restrictions and Geographical Exception)
1. If court orders, patent infringement claims, or agreements with third parties impose obligations conflicting with this license such that you cannot simultaneously satisfy all conditions of this license, you must not modify or redistribute the Project.
2. **[Optional Geographical Restriction]** Where laws regarding patents or copyrights prohibit or restrict distribution or use of the Project in specific countries or regions, the original author may impose a geographical restriction by expressly stating the excluded countries or regions in the application information at the head of this license. In that case, such restriction forms a valid part of this license. If no geographical restriction is stated at the head of this license, there is no restriction under this paragraph.

## Article 15 (Option for Future License Versions)
The author of this license may publish revised versions of this license in the future. The original author applying this license to the Project must choose and state, in the application information at the head of this license, either "v2.5 or any later version" or "v2.5 only." If "v2.5 or any later version" is specified, you may use or distribute the Project under either v2.5 or any later version published by the author of this license. If "v2.5 only" is specified, or if no applicable version is specified, only v2.5 applies.

## Article 16 (Disclaimer of Warranty and Limitation of Liability)
The Project is provided "AS IS," without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, and non-infringement. The original author shall not be liable for any direct or indirect damages arising from the use, modification, AI training, or inability to use the Project.

## Article 17 (Governing Law and Prevailing Language)
This license is governed by and construed in accordance with the laws of Japan. If any translation of this license exists, the interpretation of the **Japanese version always prevails**.

---
The Project is licensed under the **Low Copyright Custom License v2.5** (see the application information at the head of this license and Article 15 for whether later versions may be chosen).
