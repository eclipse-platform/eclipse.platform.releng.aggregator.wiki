Upcoming and past meetings are listed in the [`Eclipse IDE Community` calendar](https://calendar.google.com/calendar/u/0/embed?src=c_cpu7j4g65ejc9q5uiq641f9k5c@group.calendar.google.com) (also contains the Meeting links).


### Objective
Everyone that participates or is interested in participating in the development of the Eclipse core itself is invited to join, newcomers are explicitly encouraged to join too. It is planned as an open meeting without a fixed agenda, where everyone can suggest to discuss general or specific topics, changes or issues or can ask questions.
This call is dedicated to the development of the core of Eclipse itself, mainly the top-level projects [Eclipse-Platform](https://github.com/eclipse-platform/), [Equinox](https://github.com/eclipse-equinox/), [Eclipse Java development tools (JDT)](https://github.com/eclipse-jdt/) and [Eclipse Plug-in Development Environment (PDE)](https://github.com/eclipse-pde/). It is not intended to provide support for users or consumers of Eclipse, for that other channels exists.
If specific issues or changes are discussed, the exchanged arguments should be summarized in the corresponding issues or Pull-Requests and if decisions are made they should be justified. Of course others not participating in the call should still have the same chance to influence a decision.

### Meeting minutes

While the recording of meeting minutes has been suspended until further notice, the Developers Community Call continues as usual.
Check the calendar for scheduled meetings or the mailing lists for reminders.


- #### 13th June 2024
  The following topics were discussed
    - General discussion about 'Corporate Capture' of Eclipse and how it affects the innovation at Eclipse in general 
    and about how to improve the founding situation of smaller, yet essential projects.
    - IDE UI "is very chaotic. For example, the context menus are very disorganized. How could they get cleaned up in a meaningful way?"
        - Caused by many different contributing projects
        - Style guide:
            https://eclipse-platform.github.io/ui-best-practices
            https://github.com/eclipse-platform/ui-best-practices
        - Reducing duplication and improving the organization requires cross-project coordination.
        - Suggestion for more placeholders that can be re-used by different projects in order to reduce duplication in the UI.
    - "The documentation is overwhelming for beginners and good resources are hard to find."
        - "It's all there but especially the official resources/docs are hard to find"
        - "Many unrelated things on the main page"<br>
        Suggestions to consider a clean-up of or to make the documentation leaner

    Because of overwhelming doc and UI the suggestion was made to discuss if the the position of EPPs Packages should be strengthens with a product-owner for each package that
    makes sure the default content of these packages looks good and the documentation is cleaned up.

    - Where to report issues if the exact project is unknown?<br>
    Currently https://github.com/eclipse-platform/.github/issues
        In the future hopefully in the 'eclipse-ide' GitHub organization

- #### 27th June 2024
  The following topics were discussed
    - Discussion about the requirement of the Eclipse-IDE respectively the requiring Java-21
        - It would be nice to inform the user better during the update-process, for example show a corresponding dialog in the IDE.
        - Discussion about if/when Eclipse SDK/top-levle projects should require Java-21
            - Set up rules for Eclipse SDK/top-level projects (PMC TODO)
            - Suggestion to add code that uses 
            - Code that uses Java-22 _Foreign Function and Memory Access_ API could be placed in dedicated fragment to be usable before Java-25 is used in general.
    - Appeal to re-use existing images or shared images to not replicate e.g. a close icon in 20 bundles (which is currently the case).
    It unnecessarily increases the size of an installation, the required memory at runtime and the time to load all images.
    Problem: Icons are resources and not 'API'.
        - Images in platform plugins are quite stable.
        - Suggestion: Generate constants (e.g. by PDE) that represent contained resources and provide coordinates to access them.
        The class and its constants are API and therefore the resources implicitly become part of the API, which can be checked with existing tools. Issue created: https://github.com/eclipse-pde/eclipse.pde/discussions/1315
        - It should be discussed and stated if the path of the referenced resources within the bundle may change and if the content of the resources may change, while preserving the purpose. E.g. may a close-icon be redesigned while still being a close-icon.
    - Short discussion about API-check failures in CI builds due to 'Component was disposed' errors, but no immediate solution is known.
        - https://github.com/eclipse-pde/eclipse.pde/issues/553
        - https://github.com/eclipse-pde/eclipse.pde/issues/1310
- #### 18th July 2024
  The following topics were discussed
    - How to simplify the contribution process or what are the current pain-points during contributions, for experienced and new committers?
        - Unexpected build failures
            - Due to necessary service/micro version bumps, especially in the beginning of a development cycle
              - A concept about a work-flow that automatically creates the necessary version bump commits, based on existing Tycho capabilities, has been discussed.
            - Intermittent failure of API tooling
             Already mentioned last time, see https://github.com/eclipse-pde/eclipse.pde/issues/553 and https://github.com/eclipse-pde/eclipse.pde/issues/1310
            - JGit Error in the end of a Tycho-build: `java.lang.NoClassDefFoundError: org/eclipse/jgit/internal/JGitText`
              - Actually harmless but confusing for those that don't know it
              - Edit: This is already fixed and only has to be released:
                https://github.com/eclipse-tycho/tycho/issues/3489
            - Flaky tests in platform.ui
			
        - Provide and document a clear way to set up a developer IDE for contributions to Eclipse
        There should be a "gold standard for how to setup as a new contributor". Of course different ways are possible but one only 'ideal' way should be recommended and described (describing all can be confusing).
          - One suggestion was to replace the Eclipse Committer Package by a corresponding Oomph configuration based on the Eclipse-SDK?
			
        - There is no `Report a bug button` in the IDE that leads to a place where one can start to report a bug or gets instructions how to contribute.
- #### 1st August 2024
  The following topics were discussed
    - We now own the `https://github.com/eclipse-ide` Github organization
      - Content is work in progress
      - Is intended to become in the future the main starting point for contributors of code, reporters of issues, developers 
        - Should become the target of the Contributing menu entry in the IDE in future
      - Suggestion to add a guide to find the right repository to report an issue or to start contributing
        - It is to be decided if the `eclipse-ide` organization should also provide a general purpose issue tracker for IDE related issues, that are then redirected (with the help of EF-infra team tooling, Otterdog based?) to the right target
      - TBD: How to assemble/maintain a list of projects/repositories related to the Eclipse-IDE there
        - All from SimRel? Or let projects opt-in and let them provide a short description
        - Generate it automatically from the list of Eclipse projects?
        - Explain that an Eclipse installation can also contain third-party Plug-ins (e.g. from Marketplace)
      - Guide to extract the corresponding issue from a error-message/stack-trace e.g. from error-log
        - Remind that error-log can be source of valuable information
      - Suggestion to use Mylyn to help identifying the desired repository to report an issue/start contributing and to e.g. see issues.
      - Provide a Codespace/Gitpod/web-container like environment for Eclipse development
        - Suggestion to contact Gitpot, since people who used to be at Eclipse are involved
        - Could be a bigger task

- #### 15th August 2024
  The following topics were discussed
    - How to handle the current state of the [modernized theming](https://github.com/eclipse-platform/eclipse.platform.ui/issues/2114)?

      Create an opinion poll, to gather feedback from the community (open till Tuesday 20th of August 23:59 UTC).
      Poll is non-binding, final decision is made by Committers. Send it to cross-platform.
      Options:
        - Only keep the modernized light-theme as default
        - Keep old light-theme as another/second `Light Classic/Legacy` separate theme (allows opt-out of the modernized theme)
            How long it's kept it is another question, but it will not be maintained by the providers of the new theme
        - Provide the new light-theme as a new `Modern Light` theme (opt-in)
        - Revert the new light-theme for the release and reapply it in the beginning of next development cycle (effectively option 1, but delayed)
      
      Keeping the old theming could act as a save guard in case severely broken elements were not discovered before the release and gives more time to those that need to adapt to it. However that is only possible for the light-theme. Because the dark-theme as a lot of extensions it would be too much work to provide more than one dark-theme.

    - SWT Edge Browser
        https://github.com/eclipse-platform/eclipse.platform.swt/discussions/1406
        - Raised the general question how to introduce new features that ar only available for one OS/platform and can therefore not be made a cross-platform API:
          Suggestion for a work-around to handle it:
          https://akurtakov.blogspot.com/2016/09/runtime-css-styling-for-swt.html
- #### 29th August 2024
  The following topics were discussed
    - Input for work on supporting SVG image in SWT
        - On Linux/Mac SVG support is nativly available for rendering SVG as a raster-image
        - On Windows a third-party library has to be used to render an SVG
            - Multiple libraries should be compared regarding rendering performance and capabilities
            - Existing pipeline for static rendering of SVG to PNG in platform.releng using batik SVG
                - https://github.com/eclipse-platform/eclipse.platform.images/blob/master/org.eclipse.images.renderer/src/main/java/org/eclipse/images/renderer/RenderMojo.java
                - https://xmlgraphics.apache.org/batik/
            - Searching the Internet for 'Java render SVG' provides links to multiple rendering libries
        - 'API' for SVG support has to be completed but for Linux much work has already been done under the hood
        - https://bugs.eclipse.org/bugs/show_bug.cgi?id=545800
        - Advantages of SVG are not only sharper images and more flexible resolution, but also less disk-space use because an icon is only provided once instead of multiple for each resolution and SVG often has better fonts
        - Possible alternative is using emojis
            - Managed by the OS, high resolution, zero disk-space required
            - but difficult to decorate and e.g. no way to show it in a disable state
    -  Heads up about the Security team suggestion of the EF-secutiry stuff
    - Discussion about the revised mission statement of the Eclipse IDE Working Group
        - https://github.com/eclipse-platform/eclipse.platform.releng.aggregator/discussions/2237
    - Request for feedback on the Communit issues:
        - https://gitlab.eclipse.org/groups/eclipse-wg/ide-wg/-/epics?state=opened&page=1&sort=start_date_desc
        - https://gitlab.eclipse.org/eclipse-wg/ide-wg/community
Meeting minutes

- #### 12th September 2024
  The following topics were discussed
    - State of Linux/Wayland support in SWT
        - At the moment only latest LTS of Ubunutu/Suse/REHL is fully supported, but Wayland will become important in the future
        - Suggestion to clarify in the API documentation of known limitations on some platforms that cannot be resolved (e.g. due to design decision of that platform)
        - Win32 API might change soon too that need adaption for SWT on Windows
    - Discussion about Marketplace client issues in the new release integration
        - Some background information
    - A summary of the PMC's decision about rules when new java versions are permitted to be used as required execution environment of a bundle were given
        - The details will be published in written form soon

- #### 26th September 2024
  The following topics were discussed
   - Current state of UI-refresh and how to proceed (https://github.com/eclipse-platform/eclipse.platform.ui/issues/2114)
     - Should the theme be tailored for IDEs (with an Editor as 'main actor') or should it be designed for general RCP applications focused
     - Suggestion to keep the old theme for now in a separated file in the git-tree (but not deliver it) as a public archive so that those interested can easily fetch it and maintain it if desired.
   - State of AI support in Eclipse
     - Prerequisites are getting in shape
       - Edge Integration
       - Code-Mining (for 'ghost text')
       - Extraction of the IDE context to feed it back to a LLM
   - Call for actions to flag more issues as 'Good first issue'
   - Report about resolution of identified contribution obstacles (discussed in #18th-july-2024):
     - Workflow for automatic version bumps is being rolled out
     - Tycho 4.0.9 does not display a JGit error in the end anymore
   - How to keep the number of attendees to this call up? Without prior notification this attendee count significantly declines)
     - Link the dev-call in the Contributing section of the TLP repos and spread the word in issues/PRs.
     - Keep the notification mails (those that are not interested will eventually filter them).
     - Have potential topics pre-selected and listed in the reminder mail
       - Open discussion remains possible and input is more than welcome

- #### 10th October 2024
  The following topics were discussed
   - Report about the progress in SVG support for SWT.
   - Question if there are existing users of the `linux.ppc64le` port of SWT and Eclipse/Equinox
     - If it is not used and nobody is interested in the maintenance, we consider dropping it to reduce future maintenance effort.
   - Raised the question if it's possible to systematically fade-out support for older OS versions, mainly in SWT
     - Idea was to add OSGi requirements and capabilities, but it's hardly feasible to correctly determine the capabilities at runtime correctly.
       - Some APIs are added only with specific updates
       - E.g. Under Linux different distributions deliver different versions of libraries or even patch them.
   - Heads up that PHP on `eclipse.dev` project websites will not be supported anymore by the EF after December
     - Relevance of current content should be checked first and irrelevant or outdated content should be removed before anything is migrated
     - Instead of migrating the page the relevant content could also either be moved into the GitHub repository, e.g. into the README or could be added to the PMI entry of the project
       - The project's dev website could then simply point to the PMI entry or the Github page.
       - Example for PDE:
         - https://eclipse.dev/pde/
         - PMI entry: https://projects.eclipse.org/projects/eclipse.pde
         - Github page: https://github.com/eclipse-pde/eclipse.pde
   - No call in two weeks because of _EclipseCon/OCX 2024_
     - Meeting will be removed from calendar, but no reminder/announcement will be send (drops the number of participants any ways).

- #### 7th November 2024
  The following topics were discussed
   - Possibilities to depend on or include a library for SVG rendering in SWT.
   - Usage of the latest JDK-23 early access build in I-Build tests for Linux-java23, which currently have failures due to a bug in JDT 23.0.1.

- #### 21th November 2024
  The following topics were discussed
   - Progress report in built-in support in SWT for rendering SVG-images
     - No API changes will be necessary, users can just pass SVG-files like now other formats can be passed
     - Current plan is to use the [JSVG](https://github.com/weisJ/jsvg)
       - Performance is probably sufficient, but caching results is probably desired -> Good occasion to clean-up duplicated images
       - License is compatible: MIT License
       - Integration of JSVG as a dependency
         - Suggestion to make SVG-rendering support optional in the beginning and to pull in JSVG as runtime dependency using a fragment.
         - Alternatives are adding a runtime dependency for JSVG to SWT or to embedded the jar or 'shade' it's content into SWT.
   - Some discussion about tool support to ensure embedded resource exist at a specified path.
     - https://github.com/eclipse-pde/eclipse.pde/discussions/1315
   
- #### 05th December 2024
  The following topics were discussed
   - Continue on: https://github.com/eclipse-pde/eclipse.pde/discussions/1315
     - PR with demonstration: https://github.com/eclipse-equinox/equinox/pull/714
   - Heads up and discussion about: https://github.com/eclipse-platform/eclipse.platform.ui/discussions/2588 
   - Discussion about icon theming (students of Vector are about to started to work on it)
   - Discussions about https://github.com/eclipse-platform/eclipse.platform.swt/pull/1632
     - No moving tabs are nice, but the exact 'dirty' symbol might be a (personal) preference.
   - Discussion about making Smoke test results more visible.
     - The could be displayed next to the full I-build test results, but it requires more care, which hopefully come with more attention.

- #### 19th December 2024
  The following topics were discussed
  - Discussion about https://github.com/eclipse-equinox/equinox/discussions/719
    - We asked the creator of the discussion to give an introduction and/or demo on the topic at next dev-call to improve the understanding of the general problem domain
  - State of sticky scrolling respectively possible enhancements for Java and improvements for CDT:
    - https://github.com/eclipse-jdt/eclipse.jdt.ui/pull/1851
  - Discussion about and demo of: https://github.com/eclipse-jdt/eclipse.jdt.ui/pull/1825
  - Heads-up and short discussion about: https://github.com/eclipse-platform/eclipse.platform/pull/1669
  - State of SVG support in SWT:
    - https://github.com/eclipse-platform/eclipse.platform.swt/pull/1638
    - https://github.com/eclipse-platform/eclipse.platform.swt/discussions/1651
    - Raised the following questions:
      - How to deal with replacing existing PNG files by SVGs: Replace or just add?
      - How to deal with scaling of icons which is usually not fine-grained by default:
        - https://github.com/eclipse-platform/eclipse.platform.swt/blob/b35fc01c7e8523a98348e1133bdcaf34710144a5/bundles/org.eclipse.swt/Eclipse%20SWT/common/org/eclipse/swt/internal/DPIUtil.java#L53-L75

- #### 16th January 2025
  The following topics were discussed:
   - Progress on support for rendering SVG graphics in SWT
     - Report about and analysis of rendering performance and discussion about possible optimizations
       - Performance seems slightly worse than displaying png icons:
        https://github.com/eclipse-platform/eclipse.platform.swt/pull/1638#issuecomment-2589502800
     - Discussion about when to submit the corresponding PRs and to use it for Eclipse:
       - Plan is to use SVG icon from the beginning of the next release-cycle (June 2025) on to have enough time for testing of functionality and performance
       - OSGi metadata generation for JSVG is submitted: https://github.com/weisJ/jsvg/pull/107
   - Failing ant.ui tests on Windows:
     - https://github.com/eclipse-platform/eclipse.platform/issues/1684
   - Effect of the European Union Cyber Receilient Act (CRA)
     - call to participate in the discussion at the 'open-regulatory-compliance' working group:
       https://accounts.eclipse.org/mailing-list/open-regulatory-compliance
- #### 30th January 2025
  The following topics were discussed: 
  - Discussion about the requirement of a newer GLIBC version due to work on GTK4:
    - Starting point is: https://github.com/eclipse-platform/eclipse.platform.swt/pull/1422
    - Discussion about the impact and possibilities respectivly failed attempts to consider system-capabilities for updates (problem is that especially on Linux, the ECO-system is too diverese to handle).
    - Suggestion to use a special compiler-flag to instruct the compiler to link against an older version of GLIBC.
      - Should be a small change but needs extensive testing
  - Discussion about addition of new bundles to support a PKI Infrastructure
    - https://github.com/eclipse-platform/eclipse.platform/discussions/680
    - https://github.com/eclipse-platform/eclipse.platform/pull/1716
    - Chat about the contributions this change makes:
      - At it's very bottom it's about adding a customized SSLContext
      - The customized SSLContext could consider other ca-cert stores than the default one of the JVM and could be combined with the 'trust-store' of the OS that provides even more certificats.
    - Discussion about if the proposed bundles are better placed in a external bundle published at the Eclipse Market-Place and about the reasons why this is currently difficult
    - Offer to help subscribing to the required early application start-up events and suggestion to check for missing required extension-points in the Eclipse platform.
    - General recommednation to split the change up in multiple small additions that can be reviewed and decided separatly.
  - Discussion about how to evolve interface based APIs
    - Addition a method to an interface implemented by consumers is a breaking-change.
    - See also OSGi's provider and consumer type:
      - https://docs.osgi.org/specification/osgi.core/8.0.0/framework.module.html#framework.module-semantic.versioning
      - https://docs.osgi.org/specification/osgi.core/8.0.0/framework.module.html#framework.module-semantic.versioning.type.roles
      - https://docs.osgi.org/javadoc/osgi.annotation/8.0.0/org/osgi/annotation/versioning/ConsumerType.html
      - https://docs.osgi.org/javadoc/osgi.annotation/8.0.0/org/osgi/annotation/versioning/ProviderType.html
      -> Only `Consumer-types` are difficult to extend, Provider types can have methods added like in regular classes as only providers implement them
    - Recommendation to use PDE-APItools `@noextend` and `@noimplement` annotations to clearify this.
    - For `Consumer-types` the only perfectly clean way is to add new extension interfaces that extend the existing interface and add new methods so that it's an active choice to switch for implementing users.
      This is already done by Eclipse-Platform/JDT/...
      An alternative is adding methods as default methods, but this has the risk to break clients as implementors could have already a conflicting method defined.
      But risks could be accepted and even JDK recently added new methods to Collection API with the addition of Sequenced Collections via [JEP 431](https://openjdk.org/jeps/431)
      Another alternative is to introduce a whole new interface/infrastructure.
    - See also
      - https://github.com/eclipse-platform/eclipse.platform.releng.aggregator/wiki/Version-Numbering
      - https://wiki.eclipse.org/Evolving_Java-based_APIs

- #### 13th February 2025
  The following topics were discussed: 
  - Discussion about the demo of 'Devlelocity' and if it would be useful for Eclipse platform
    - Currently the target-platform is not considered when checking if a pom-less project has changed
    - Major runtime is spend on tests and it's not clear how the reduced test-selection works and if that's a risk we want to take
    - Maybe some dependency based logic could even be implemented in Tycho directly, but even then the risk of missing test-failures would increase.
  - Mentioned improved test stability (first I-build since years with zero test-failures).
  - Announcement that: Reworked High-DPI support on Windows is intended to become the default from the next release-cycle on (targeting 2025-06)
  - Question about how to add 'information'-bar at the top of a 'generic'/LSP Editor like the Bread-crumb in the Java-Editor (in the context of CDT's new LSP-based Editor that's using `ExtensionBasedTextEditor`)
  - Discussion about how to setup the environment to develop Eclipse and it's stability
  - Discussion about automated fork configuration on git-repos
  - Discussion about integration of bundles for advanced `SSLContext` configuration

- #### 27th February 2025
  The following topics were discussed: 
  - Discussion about https://github.com/eclipse-platform/eclipse.platform.ui/pull/2812
  - Demo by Ed about his work on notifications about newly released early support of ECJ for new/latest Java version (the P-build published as Marketplace entry when a new version of Java is released).

- #### 13th March 2025
  The following topics were discussed: 
  - Potential freezes because of deferred initialization tasks that speed up startup but may lead to waiting times later on
  - Edge now being default browser on Windows
    - https://github.com/eclipse-platform/eclipse.platform.swt/issues/1466
    - Some links to migration guide not working
  - Empty completion proposals in Java code when, e.g., using StringBuilder and separating multiple appends into multiple lines via "//"
    - Proposal: create issue in jdt.ui
  - Duplicate outline view by copying it from other perspective via shared area
    - Proposal: create issue in platform.ui

- #### 27th March 2025
  The following topics were discussed: 
  - Procedure for the new style-guide currently developed and new icon-theming:
    - https://github.com/eclipse-platform/eclipse.platform.images/issues/117
    - Where to store a new Style-Guide for icons? https://github.com/eclipse-platform/ui-best-practices
    - Where to place new icons developed after this guide?<br>
      Depends on the technical details of how the new icons are made available. Intention is to make it an optional addition for now.
  - How a future icon theming could be implemented and how it should be developed
  - Procedure to replace existing (raster graphic) icons with SVG?<br>
    Consensus was to add SVG and 'deprecate' existing PNG/GIF/... icons for removal (and remove it after the usual two years).
  - Intention to enable montor-specific scaling for Windows by default soon.

- #### 10th April 2025
  The following topics were discussed: 
  - Short discussion about the new folding Features
  - Heads about serious problems after updating WebKit-GTK 2.48 on Linux
    - https://github.com/eclipse-platform/eclipse.platform.swt/pull/1980
  - New notifications about available Milestones for yours
    - https://www.eclipse.org/setups/notification/milestone/
    - Should also include guidance for bug-reports
  - Discussion about how the work that was done with donations could be advertised better to increase donations
    - Show features that were implemented
    - Show the people supported (new contributors onboarded)
    - Show new pages that were created
  - Discussion about the recognition of contributors could be improved
    - At https://eclipseide.org/
      - Possibility to publish articles/blog-posts about new features (from their creators)
        - https://gitlab.eclipse.org/eclipse-wg/ide-wg/community/-/issues/78
      - Mention new contributors in the release notes with a link to their GH-profile
        - https://gitlab.eclipse.org/eclipse-wg/ide-wg/community/-/issues/77
      - Show more that there is a dev-community
    - Suggestion to show the graph of contributors in the release notes like on JDK does it: https://blogs.oracle.com/java/post/the-arrival-of-java-24

- #### 24th April 2025
  The following topics were discussed:
  - Discussion about how to handle the current infrastructure outage
    - Rely on only GH-workflows, if we are confident about the change
    - ECA: Accept for committers and known contributors (where we an be sure that they have a valid ECA)
    - Better communication by the IT-team would have been appreciated 
  - SVG support is integrated and migration of icons to svg is in progress
    - Question is if 'source' SVG-images (and their PNG rendering result) should be kept in the https://github.com/eclipse-platform/eclipse.platform.images/ repository?
    - Keeping requires sync/leads to duplication
    - Removing would make it more difficult to keep images in sync that are used in multiple bundles (which is actually not the case, because they are already duplicated to reflect the project structure in the images repository)
    - --> Agreement was to remove SVG-images (and rendered PNGS) from images-repo when they are added to their using project/bundle: Effectively moving the SVG-files from the images repository to the actual user.
  - SWT: `DPIUtil-autoscale` usage is reduced for Linux fragment
    - Request to test I-builds on Linux regularly
  - Discussion about how to handle FreeBSD support request
    - Agreement was to accept patches that help build, but don't provide binaries for it. In FreeBSD ecosystem it's common to build from scratch and providing binaries would be a lot of overhead.
  - Show of ongoing experiments about client-side rendering of markdown website
    - for N&N and project websites
    - search-indexing maybe does not work as expected, but a quick search doesn't look too bad.
  - Follow-up on discussion from last time to improve the recognition of contributors
    - https://gitlab.eclipse.org/eclipse-wg/ide-wg/community/-/issues/77
    - https://gitlab.eclipse.org/eclipse-wg/ide-wg/community/-/issues/78

- #### 8th May 2025
  The following topics were discussed:
  - Use of Github projects
  - Question if the classic theme is still of interest?
    - GEF wants to implement `CTabFolders` at more boarders(left/right)
    - `CTabFolder` renderer is complex because of the Classic-Theme especially the round tabs
    - Suggestion to rename the label classic-theme to indicate it's 'deprecated' and see interested parties step up to maintain it.
    - Suggestion to also send mail to mailing-lists to raise awareness
  - Question if there is a good reasons to publish examples to Maven Central? No -> won't be published in the future
    - Remark that we currently also have one p2-repo for production and tests bundles
  - More work on GTK4 support is intended with multiple developers being founded
    - Intention to use GH projects to coordinate the work on GTK4 support
    - Demo what it is capable of
  - Suggestion to generate a weekly/monthly newsletter of noteworthy PRs to show that the community is active
    - Similar to https://thisweek.gnome.org/
  - M2 is on track now after the infrastructure outage
  - Currently `eclipse-platform/parent/pom.xml` is lost for a few past releases
    - Discussion about how to make it available in a more robust way

- #### 22th May 2025
  The following topics were discussed:
  - Discussion about how to handle: https://github.com/eclipse-packaging/packages/issues/310
    - Resolved by adding a negative requirement on the problematic version of the `Darkest Dark Theme` feature so that it cannot be installed with the upcoming Eclipse release. The provider says they are working on a fix for their next version.
    - Discussion if such problems could be avoided in the future? Conclusion was that there is not much room to restrict certain possibility as it would hinder the openness of the Eclipse platform.
  - Question about experience and exact migration-steps for the upcoming OSSRH sunset
    - So far no proven experience and exact steps to migrate.
    - Migration steps depend on the exact way to publish, i.e. if `gpg:sign-and-deploy-file` or the `nexus-staging-maven-plugin`
      - The former hopefully just needs some URLs to be updated and the latter requires to migrate to the new `central-publishing-maven-plugin`
  - Report that Eclipse is sometimes using the legacy theme
  - Discussion about rounded `CTabs` rendering
    - Recommendation to not use `CTabs` or any other 'C'-Control at all. Currently too much used to deprecate them.
  - Discussion about the possibility to mention contributors in N&N entries
    - https://github.com/eclipse-platform/www.eclipse.org-eclipse/pull/349
    - Currently we usually have too few entries, so everything that encourages people to write more is good
    - Everyone that contributed code should be considered for being mentioned as contributor.
    If the list becomes too long it can be collapsed or no contributor could be mentioned at all for that item.
    - Question: Links to which kind of profiles are allowed?
    - Suggestion to show also the (GH-) profile image?
    - Suggestion to add an option in the EF-PMI account to opt out on being mentioned in acknowledgements?

- #### 05th June 2025
  The following topics were discussed:
  - Update/Summary about the recent work to further automate the preparation work for a new development stream after a release.
  - Update about the [severe problem with the `Darkest Dark theme`](https://github.com/eclipse-packaging/packages/issues/310) 
    - The issue is finally fixed for the upcoming 2025-06 release
  - Update about the work on extending `CTabFolder` capabilities
  - Report about the delivered and now used the possibility to mention contributors in N&N entries
    - Report about the ongoing work to improve the acknowledgements:<br>
      https://github.com/eclipse-platform/www.eclipse.org-eclipse/pull/361
  - Mentioning that there is a proposal for a new icon style guide:<br>
    https://github.com/eclipse-platform/ui-best-practices/pull/131
  - Miscellaneous minor discussions about past and recent topics

- #### 19th June 2025
  The following topics were discussed:
  - Request to test the terminal support migrated from CDT to Eclipse-Platform
  - Chat about what can be replaced by Java-22's FFM API
    - Branding of the Launcher will be difficult without own executables, but is very important for RCPs 
  - Discussion about difference between I-build tests and verification tests executed with Maven
    - Mainly the project 'shape' (in I-build test bundles are packed/zipped into jars, while in verification builds they are usually in a (not-zipped) directory structure directly on the file-system)
  - Suggestion to get in touch with Dev-Rel team of Oracle and be more present at Java conference or the Java-release live-stream
    - Eclipse IDE or Jakarata EE topics could be presented or ECJ as an alternative to JavaC
    - Usage of JavaC in Eclipse-IDE could be presented too
  - Discussion about if an overview/ a registry of commercial service providers around the IDE (training, bug-fixes or implementation of new features) would be useful for enterprises?
    - https://marketplace.eclipse.org/category/markets/long-term-support
  - Discussion about showing release-notes/New&Noteworthy entries more prominently on eclipseide.org
    - Show random PRs on website: https://gitlab.eclipse.org/eclipse-wg/ide-wg/community/-/issues/78#note_3988070
      - Discussion about how to select the PRs to be displayed (some are not interesting), but it should not only include new features but also bug-fixes etc.

- #### 03rd July 2025
  The following topics were discussed:
  - Infrequent responses to issues and PRs in some projects
  - Discussion about new API types to simplify work with launch configuration attributes
    - https://github.com/eclipse-platform/eclipse.platform/pull/1669
  - General discussion about compatibility of APIs and the JDK

- #### 17th July 2025
  The following topics were discussed:
  - For rendering tabs at the side in CTab folder
    - discussion about the behavior of the tab horizontal tab-size if the editor shrinks horizontally
    - discussion about the code architecture when implementing support for the two side-rendering cases (left and right) to avoid combinatory explosion. 
  - Discussion about API rework of migrated 'Terminal view'
  - Discussion about the idea of a basic AI Support Framework for Eclipse-Platform where AI/LLM vendors can easily (and with unified user experience) integrate with Eclipse.


- #### 31th July 2025
  The following topics were discussed:
  - Status of the Terminal implementation migrated from CDT to Platform
    - from Platform POV its done, CDT and Linux Tools are migrated
    - PDT isn't migrated yet and not responsive about the migration
      - for now workaround the problem that PDT still expects the old Terminal from CDT by providing the old Terminal impl too
  - Discussion about a potential basic AI Framework for Eclipse
    - Is probably best done in a separate project as cooperation with the providers of already existing integrations
    - New Copilot integration will become part of the SimRel
    - Question about pre-installation
      - Instead Make it simple to install something new and advertise it (in a better Marketplace?)
      - Discussion about who decides about the content/select and who maintenance the content over a long time of a new news framework

- #### 14th August 2025
  The following topics were discussed:
  - Request to test with Java-25 EA
  - Question if there is interest in supporting loading modular jars from jar (on the module-path)
    - https://github.com/eclipse-jdt/eclipse.jdt.ui/issues/2424
  - Question if potentially duplicated categories in the I-build composite are an issue for anybody:
    - https://github.com/eclipse-platform/eclipse.platform.releng.aggregator/pull/3216
  - Question about the state of Maven-4 support
    - There is a strategy, but it needs founding to be worked out
    - Running Maven-4 builds is already possible
  - Discussion about a strategy to replace PHP at the Eclipse download page
    - Need of every page should be questioned before it's migrated.

- #### 28th August 2025
  The following topics were discussed:
  - Discussion about https://github.com/eclipse-platform/eclipse.platform.ui/issues/2624
    - Suggestion to create a draft PR to trigger more feedback 
  - Discussion about RC2 state: Looks good so far
  - Question about aligning the Eclipse release with Java release
    - As discussed the last time:
    - Too little time to test short before the release (as no access to the TCK before the release and the user-base is small)
    - There might also some difficult legal issues.
    - The current solution is actually not too difficult and not too much overhead and gives enough time to test sufficiently.
  - Discussion about current Releng state
    - Suggestion to drop RC-schedule and continue with the regular schedule of one build a day.

- #### 11th September 2025
  The following topics were discussed:
  - State of Releng work
    - Very late Respin for a RC2a showed that the RelEng infrastructure is in a good state  
  - SBOM generation for the SimRel, P2 repositories and Eclipse products
    - Report visualizer
  - Reduce load on macosx-x86_64 build/test-machine
    - https://github.com/eclipse-platform/eclipse.platform.releng.aggregator/issues/3315
    - Suggestion to attempt to update both Mac machines to the latest MacOS version

- #### 25th September 2025
  The following topics were discussed:
  - Announcement of the plan to work on a Skija based Canvas, which is also intended to be used with GEF.
  - Discussion about SWT build pipeline and that the Doc should be improved to mention that binaries should not be pushed manually
  - Discussion about moving the user-documentation bundles and possible general restructuring of git repositories
    - Agreement was that it doesn't make much sense at the moment
  - Short discussion about the use of Hugo for the Eclipse download page
  - Question about how to add an tool-bar contribution left of search-bar item in an Eclipse RCP?

- #### 09th October 2025
  The following topics were discussed:
  - Discussion about an upgrade path for the two mac machines to built SWT and Equinox binaries and to run I/Y-build integration tests
    - Conclusion was to stay on Mac 14 on the x86_64 machine as lower reference and update the ARM machine to the latest macOS version to test that too
    - In combination with a suitable value of `MACOSX_DEPLOYMENT_TARGET` this should allow us targeting older mac releases and making sure no APIs are used, that are not available in Mac 14.
  - Discussion about the handling of available of Junit-6
    - Missing version bounds for junit-5 imports/requirements are a problem, that should be fixed.

- #### 23th October 2025
  The following topics were discussed:
  - A potential future GC based on Skia:
  https://github.com/eclipse-platform/eclipse.platform.swt/issues/2616
    - General introduction
    - Discussion about the bindings predefined vs. FFM
    - How to configure Skia? System-properties vs. java method calls
    - Broswer-Integration should be an example/template
    - Discussion about the activation/integration
    - Discussion about the general extensibility of GC/Canvas
  - General questions:
    - Where to ask questions about specific issues
    - How to compare images that look similar but are built from different sources and therefore have different internal representations 
  - Call for testing GTK4 changes
  - Evolution of m2e in the context of the upcoming Maven-4 release:
  https://github.com/eclipse-m2e/m2e-core/discussions/2065

- #### 06th November 2025
  The following topics were discussed:
  - State of the migration of the macOS test/build-machines in the RelEng Jenkins
    - Preparation in progress, but final migration should happen after the release
  - Discussion about the state of the support and handling of JUnit-6 and the encountered problems
  - Discussion about the state of the RelEng Jenkins instance and its resource consumption respectively missing possible to debug it.

- #### 20th November 2025
  The following topics were discussed:
  - Organizational questions about the Eclipse-IDE community meetup next week
  - Discussion about the curretn state of JavaC support for JDT in the scope of JDT-LS and the proposal to move it into a separate JDT sub-project:
   - https://github.com/eclipse-jdtls/eclipse-jdt-core-incubator/discussions/1881
  - Discussion about introducing annotations for SWT style bits
    - Allows processing by tools that otherwise would have to re-implement the support matrix on their own
  - Report about the progress and detailed plan for migrating the build drops websites off PHP
- #### 03rd December 2025
  The following topics were discussed:
  - Question about UI issues of Eclipse on latest Debian-testing with Wayland
  - Questions about how to clean-up garbage jars in a PDE-TP bundle-pool?
    - `Plug-in Development` preference page has a `Clean` bundle pool button.
  - Question if anybody knows how the accessibility tools work under Linux should work and could be activated? Nobody did.
  - Discussion about instability/unavailability of native builder machine
  - Heads-up about missing JDKs from Temurin for Java-25 on Windows on ARM.
  - Current state of activity for a new `Dual-Tone` Icon Pack and an dynamic exchange mechanism
    - https://github.com/eclipse-platform/ui-best-practices/issues?q=is%3Aissue%20state%3Aopen%20Dual-Tone-Icon-Pack
  - Discussion about ideas for reworking the splashscreen handling and it's possible difficulties with the intention to reduce native code
  - Demo of current state of 'Eclipse builds' website migration off PHP and the new 'Eclipse Knowledge Base' website with migrated existing articles
	