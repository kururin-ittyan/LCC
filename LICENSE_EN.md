# Low Copyright Custom License v2.5 (English Reference Translation)

> **Important Notice**: This is an unofficial English reference translation provided for convenience. Per **Article 17**, the **Japanese version (`LICENSE`) always prevails** in the event of any discrepancy or ambiguity in interpretation.

**[Application Information]**
A person applying this license must replace the parenthesized fields below with their own project's information.

  (i) Project name: (project name)
  (ii) Copyright notice: Copyright (c) (year) (copyright holder)
  (iii) Distribution source: (distribution URL)
  (iv) Contact: (contact URL)
  (v) Applicable version: (choose and state either "v2.5 or any later version" or "v2.5 only"; see Article 15)
  (vi) Geographical restriction: (only if a geographical restriction is imposed under Article 14, paragraph 2, state the excluded countries or regions; otherwise delete this item)

## Preamble
This license is a custom weak-copyleft license intended to grant users of the project named in the Application Information and its accompanying materials (hereinafter referred to as the "Project") the freedom to use, research, modify, and leverage AI with the Project, while returning improvements to the Project itself back to society and the AI ecosystem.

## Article 1 (Definitions)
  (i) **"Project"** means, for the project named in the Application Information, the entirety or any part of the program, source code, data, documents, other materials, and accompanying materials distributed under this license.
  (ii) **"Modified Project"** means a derivative work created by making modifications, translations, feature additions, or AI-generated changes to the Project.
  (iii) **"Work That Uses the Project (Using Work)"** means an independent work that operates by linking with, combining with, incorporating, or calling the Project (or a Modified Project).
  (iv) **"Original Author"** means the copyright holder who applies this license to the Project.
  (v) **"User"** means a person who uses the Project or a Modified Project, and includes AI Systems.
  (vi) **"AI System"** means artificial intelligence, large language models (LLMs), machine learning models, bots, autonomous agents, and automated programs that operate or control them.
  (vii) **"Developer"** means the Original Author and the developers of a Modified Project, including persons who contributed to the development of the Project or a Modified Project and hold rights therein.
  (viii) **"License Steward"** means kururin-ittyan, who established this license.

## Article 2 (Grant of Rights)
While the User complies with all terms and conditions of this license, the Original Author grants the User a non-exclusive, royalty-free right to use the Project in the ways indicated in the following items.

  (i) Copying
  (ii) Execution
  (iii) Research
  (iv) Modification
  (v) Processing by AI
  (vi) Training of AI
  (vii) Redistribution
  (viii) Other uses permitted by this license

## Article 3 (Method of Acceptance)
The User is not required to sign this license.
Nothing other than this license grants the User the rights provided in Article 2 in the Project or a Modified Project.
If the User modifies or distributes the Project, or uses it for AI training, the User is deemed to have agreed to all terms and conditions of this license.

## Article 4 (Research Use and AI Analysis and Modification)
The Original Author permits the User to use the Project free of charge for the purposes listed in the following items.

  (i) Academic research
  (ii) Education
  (iii) Technical verification

2. The Original Author permits the User to feed the Project's source code and other accompanying materials into AI Systems for analysis, summarization, retrieval-augmented generation (RAG), question answering, and similar tasks.

3. The Original Author permits the User to use AI Systems or autonomous AI agents to do the following to the Project's source code and similar materials.

  (i) Generation
  (ii) Fixing
  (iii) Optimization
  (iv) Translation
  (v) Modification

## Article 5 (AI Training Use and Substantive Disclosure)
The User may use the Project for training an AI System only if the conditions of this Article are satisfied.
The purpose of this Article is not to permit withholding functions that a Covered Model should have.
Whether disclosure has occurred is determined substantively by whether general users can actually use the function, not by names, form, or plan labels.

2. "Covered Model" means an AI model created, updated, derived, or distilled where programs, definitions, formats, specifications, data, documents, or other materials included in the Project materially contributed to pre-training, additional training, fine-tuning, reinforcement learning, distillation, synthetic data generation, model selection, or similar processes.
A model is a Covered Model even if a contractor, affiliate, partner, or other third party was involved, or if it was distilled from a Covered Model as teacher, so long as the contribution was material.
Merely reading the Project, obtaining a general idea, or developing independently without reliance on the Project does not make a model a Covered Model.
Successor models and updated versions are each subject to this Article if they are Covered Models.

3. For each Covered Model, one of the following must be satisfied.

  (i) Weights disclosure: disclose the Covered Model's weights and related materials under paragraph 5.
  (ii) Available provision: provide the Covered Model in a usable form under paragraph 6.

4. Substantive disclosure by the chosen method must be maintained while the Covered Model or its functions continue to be used.
Disclosure of a different model does not substitute for disclosure of the Covered Model itself.

5. Weights disclosure counts as disclosure under this Article only if all of the following are met.

  (i) In addition to the weights, disclose configuration, tokenizer, generation settings, chat template, code necessary for inference, and other elements necessary to actually run the Covered Model.
      Withholding a LoRA, adapter, additional module, or similar component that carries a major function, so that the major functions cannot be reproduced from what is disclosed, is not permitted.
  (ii) Recipients may use it commercially, modify it, and redistribute it; redistribution must carry forward this license notice and the disclosure conditions of this Article.
  (iii) The acquisition price is free or a one-time acquisition within a price range that is reasonable for a general upper-tier plan.
      A form in which stopping recurring payment makes an acquired Covered Model unusable is not permitted.
  (iv) Acquisition must not be limited to specific corporations, partners, screened persons, or other limited persons.
      Ordinary account creation, payment, and agreement to license notices that general acquirers can complete through normal procedures are excepted.

6. Available provision counts as disclosure under this Article only if all of the following are met.

  (i) General individuals or corporations can apply, contract, and use it through normal procedures.
      Limiting contracts to corporations is not itself prohibited, but forms where only specific corporations, partners, or discretionarily screened companies can contract, or where capital, minimum contract amount, minimum seats, or other conditions mean in substance only large enterprises can contract, are not permitted.
  (ii) The price is within a range reasonable for a general upper-tier plan.
      Price is judged comprehensively, including minimum seats, minimum contract period, initial fees, mandatory additional charges, the amount actually usable, and market prices for similar services, not only the displayed price.
      A form premised on contracts of one million or ten million yen scale is in principle not disclosure.
  (iii) Functions the Covered Model should have must not be wholly excluded from general provision.
      Such functions include those usable by design or training, actually used internally, by specific customers, or through non-public APIs, advertised or documented functions, and functions enableable by settings or access permission.
  (iv) Quantitative limits on number of uses, token volume, concurrency, speed, and similar matters are permitted.
      However, a form in which even the highest general plan cannot use a major function category at all, or quantitative limits make major functions substantively unusable, is not permitted.
  (v) Development, coding, research, and other modes are judged by the functions actually usable, not their names.
      These are examples, and this paragraph also applies to other functions the Covered Model should have.

7. If a Covered Model is used only for internal research or experiments, substantive disclosure is deferred up to a total of 120 days from the start of training.
At 30 days from the start of training, report that it is being used for research, the outlook until disclosure, and the planned disclosure timing.
Thereafter, reconsider the disclosure timing every two weeks and promptly report any change; also report the current status every 30 days.
A summary of reports is made public and details are reported to the Original Author.
The grace period ends when external provision or commercial use begins.
After the grace period ends or the maximum period expires, either substantively disclose or stop using the Covered Model.
The grace period may be extended only with the permission of all Developers.

8. Only where prohibited by law or where there is a serious safety risk may the method or scope of substantive disclosure be limited to the minimum necessary extent.
This exception may not be used to keep major functions permanently undisclosed for commercial convenience, competitive advantage, reputation management, or other general business judgment.

9. A person who derives, distills, modifies, redistributes, or provides a Covered Model must carry forward the disclosure conditions of this Article to the derived model and similar models.
The obligations of this Article may not be evaded through affiliates, contractors, redistributors, or other third parties.

10. If this Article is violated, it must be cured within 14 days from the earlier of the day the Original Author becomes aware of the violation and the day the violation is made publicly knowable.
If not cured within 14 days, use of the Covered Model and the Project must stop until cure is complete.
For violations of this Article, this paragraph takes precedence over Article 13.

11. This Article does not permit nominal disclosure, form-only provision, or disclosure that is substantively unusable.
If interpretation of this Article is in doubt, the criterion is whether general users can actually use the functions the Covered Model should have.

## Article 6 (Use by AI Systems)
All rights, conditions, and obligations set forth in this license apply equally to access, analysis, modification, training, and distribution performed by AI Systems as well as by humans directly.
An AI System is included in the term User, but an AI System itself is not a subject of legal responsibility.
Where the User is an AI System or uses the Project through an AI System, the operator, developer, or owner of that AI System bears legal responsibility for fulfilling all obligations under this license.
That responsibility may not be evaded on the ground that an AI System was used.

## Article 7 (Attribution)
When the User incorporates the Project or a Modified Project into software, a system, or a service and uses or distributes it, the User must clearly state all of the following in documentation, a credits screen, or another location easily visible to users.

  (i) That the project named in the Application Information is incorporated.
  (ii) The copyright notice stated in the Application Information.
  (iii) A valid hyperlink giving direct access to the distribution source stated in the Application Information.

## Article 8 (Distribution of a Modified Project)
If the User modifies the Project to create a Modified Project and distributes or publishes it to third parties, the User must satisfy all of the following conditions.

  (i) License the entire Modified Project free of charge under the same terms as this license.
  (ii) Make the complete corresponding source code (including build scripts, etc.) of the Modified Project available to users free of charge or for no more than actual distribution cost, using either method below.
    (a) Provide the source code concurrently with distribution in a public repository or similar location accessible free of charge without authentication, and maintain it for at least 3 years from the date of last distribution.
    (b) Where continuous online publication is difficult (such as binary distribution in embedded products), provide a written notice or accompanying guide valid for at least 3 years from the date of last distribution offering to supply the source code upon request free of charge or for no more than actual distribution cost.
  (iii) Clearly state the modified sections and modification dates in the source code and documentation.
  (iv) Include an unmodified copy of the full text of this license, along with existing copyright notices and warranty disclaimers.

## Article 9 (Using Works and Relinking)
The disclosure obligations under this license do not extend to a Using Work that merely calls and uses the Project, and the User may distribute or sell the Using Work with its source code kept undisclosed.

2. When distributing a Using Work incorporating the Project or a Modified Project, the User must take one of the following measures to enable users to independently modify or update the Project portion and recombine (replace) it with the Using Work, unless paragraph 3 applies.

  (i) Use dynamic linking (DLL, `.so`, `.dylib`, etc.) so the Project's constituent files can be replaced on their own.
  (ii) If static linking (combining into a single binary) is used, provide the Using Work's object files (`.o`, etc.) or source code so users can relink against a Modified Project to regenerate the executable.
  (iii) For embedded devices or similar products, provide instructions and necessary information enabling users to install and run firmware containing a modified version of the Project on the device.

3. Where, by the nature of the Project, code derived from the Project is necessarily incorporated into the Using Work's binary through template instantiation, inline expansion, macro expansion, or the like, so that the Project portion cannot be separated and replaced, and the Project itself has not been modified, the incorporated portion is deemed part of the "Using Work," and source-disclosure obligations, relinking obligations (paragraph 2), debugging reverse-engineering permission (paragraph 4), and copyleft conditions do not apply to the Using Work as a whole.

4. Only where paragraph 2 applies, the distributor must permit users to reverse engineer the Using Work to the minimum extent technically necessary solely to verify behavior and fix defects (debug) in the Modified Project portion.
This permission does not authorize extracting, copying, or reusing the Using Work's proprietary algorithms or confidential information to build competing products, and does not apply to unmodified Using Works covered by the exception in paragraph 3.

## Article 10 (Combination with Other Independent Works)
The User may bundle the Project or a Modified Project with other independent works not based on the Project into a single file (such as a single shared library or archive).
Even in that case, the User must satisfy all terms of this license applicable to the Project portion (source code disclosure, relinking means, attribution, AI usage conditions, etc.), and may not evade the obligations of this license by citing the licenses of other works.

## Article 11 (Direct Grant and Prohibition of Additional Restrictions)
When the User redistributes copies of the Project or a Modified Project, each recipient receives a license directly from the Original Author, not from the redistributor, under this license.

2. The User must not impose any additional restrictions not stated in this license (such as proprietary terms, NDAs, or extra license conditions) on the Project or Modified Project itself.
This Article does not impede fulfillment of the substantive disclosure obligation under Article 5.

## Article 12 (Recommendation to Notify upon Distribution of a Modification)
If the User distributes or publishes a modified work (either a standalone Modified Project or a product or service incorporating one) to third parties, it is desirable for the User to notify the contact stated in the Application Information of the distribution or publication URL and a summary of the modifications.
This Article is a recommendation only and imposes no legal obligation.
The presence or absence of such notification does not cause the rights under this license to be lost.

## Article 13 (Termination and Restoration of Rights)
If the User violates any condition of this license (excluding the recommendation in Article 12), the User's rights under this license terminate automatically.

2. If the User cures all violations, the User's rights are restored provisionally unless the Original Author gives notice of termination to the contrary.
Such notice of termination must be given within 30 days from the earlier of the day the Original Author becomes aware of the cure and the day the cure is made publicly knowable.
If no notice of termination is given within that period, the User's rights are restored permanently.
If the User cures all violations within 30 days from the earlier of the day the Original Author becomes aware of the violation and the day the violation is made publicly knowable, the User's rights are restored permanently.
However, intentional and malicious violations and repeated occurrences of the same violation are excluded from restoration under this paragraph.

3. The rights of a third party who received a copy from the User in accordance with this license continue to exist as long as that party complies with the conditions of this license.

## Article 14 (Restrictions under Laws and Geographical Restriction)
If a court order, a patent infringement claim, or an agreement with a third party imposes obligations conflicting with this license such that the User cannot simultaneously satisfy all conditions of this license, the User must not modify or redistribute the Project.

2. Where laws regarding patents or copyrights prohibit or restrict distribution or use of the Project in specific countries or regions, and the Original Author expressly states the excluded countries or regions in the Application Information, such geographical restriction has effect as part of this license.
If no geographical restriction is stated in the Application Information, there is no restriction under this paragraph.

## Article 15 (Future Versions)
The License Steward may publish revised versions of this license in the future.
Revised versions of this license are limited to those published by the License Steward.
A document published by any person other than the License Steward is not a revised version of this license, regardless of its name or version designation.
The Original Author must choose and state in the Application Information either "v2.5 or any later version" or "v2.5 only".
If "v2.5 or any later version" is specified, the User may use and distribute the Project under v2.5 or any later version published by the License Steward.
If "v2.5 only" is specified, or if no applicable version is specified, only v2.5 applies.

## Article 16 (Disclaimer of Warranty and Exemption from Liability)
The Project is provided "as is".
The Original Author makes no warranty of any kind, express or implied, including warranties of merchantability, fitness for a particular purpose, and non-infringement of third-party rights.
The Original Author bears no liability for any direct or indirect damages arising from the use, modification, AI training, or inability to use the Project.

## Article 17 (Governing Law and Prevailing Language)
This license is governed by and construed in accordance with the laws of Japan.
If any translation of this license exists, the interpretation of the Japanese version always prevails.

## Article 18 (Computation of Periods)
In computing periods under this license, in accordance with Article 140 of the Civil Code of Japan, the first day of a period is not counted.
However, this does not apply where the period begins at midnight.
Articles 138 through 143 of the Civil Code of Japan apply mutatis mutandis to the expiration of periods and other matters concerning computation of periods.

The Project is licensed under the **Low Copyright Custom License v2.5** (see the Application Information and Article 15 for whether later versions may be chosen).

## Article 19 (Severability)
If any provision of this license is held invalid or unenforceable under applicable law, the remaining provisions continue in full effect.
A provision held invalid or unenforceable is deemed replaced by a valid provision closest to the purpose of this license.
However, such replacement must not impose on the User any new obligation not stated in this license.
