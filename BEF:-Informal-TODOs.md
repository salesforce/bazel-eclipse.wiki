I don't like to clutter our Issues list with lots of speculative work and far-out ideas.
This is especially true of internal housekeeping and tech debt items.
End users will find it difficult to parse the list of Issues if we put them all there.
 
Instead, I prefer to keep an informal list and promote items to Issues when it is time to implement them.
For tech debt items that take less than a couple of hours, I don't even promote them to Issues I just work them.

## In Progress 1.5.0 Work

### Final Release Testing and Rollout
- test with Bazel 4.x
- update conforming doc just before release

### Bugs to File (maybe some for 1.5)
- Run Configurations; Junit; class search is broken
- if build fails during import, e.g. BUILD syntax error, we should throw up an error dialog
- basicrestservice/SimpleFuncTest cannot be run by itself

### Small Tech Debt (1.5)

- remove json-simple.jar dep in build
- link to CI job from Windows.md
- regenerate screen shots with proper icon, dark mode
- figure out why DanglingTest runs when you run all junit tests in the project
- figure out the resource file issue in the multivariate project (not BEF specific)
- pref for disabling the checkstyle error dialog


## Post 1.5 

Improve Project Structure (not for 1.5)
- hint file for structure
- stop using the 'test' dirname hack

Improve 1:1:1 (not for 1.5)
- reduce import offers in tree control if children are detected to be 1:1:1
- if tests are in subBuild, need to include as a project, fix the name, remove test source folder from parent

Language Server move-in (not for 1.5)
- identify overlapping Eclipse aware classes
- create a shared bazel-eclipse-common plugin for those classes
- rename repo to _bazel-ide_?


### Small Tech Debt

- InputStreams -> Readers
- review all log error messages, which ones should be presented to user?
- rework Structure to not use raw strings for path, need a FSPath class
- remove Targets member from ProjectStructure
- do another sweep of code that can be composted to SDK
- major code coverage outages (wiki page explains how to see it)
  - Global Search Index feature
  - BEP
- create GitHub Issue templates for bugs/enhancements/questions/BEF vs BJLS
- see multiple "Build file cache miss" messages for same package during import, small perf hit for that

### Bigger Tech Debt 
- Move more comprehensive functional tests from Core -> SDK
- Headless Eclipse for running integration tests
- Add matrix CI for bazel versions


### Enhancements

- Clean => clear aspect cache
- test if SDK build invalidates cache from command line build, and is IJ solving this
   - https://bazelbuild.slack.com/archives/CHSV3RSR0/p1628762969008100
- Global Search Classpath
  - popup dialog if Global Search finds too many libs, continue or abort; pref for setting that limit
  - Global Classpath on a background thread?
  - Parallel streaming scan for glbal classpath search and gather
  - Trigger indexing of Command-T after global classpath is bound
- Create workspace level prefs file .bazeleclipse as an alternative to the annotation approach
  - source folder relative names to avoid queries
  - global search settings
- Emit a Build warning if implicit deps are being used
- Reorg Bazel prefs
  - create subcategories
  - checkboxes to disable particular hygiene warnings
- Re-implement Import wizard
  - replace Aspect with Bazel Query for dep analysis during import
  - First screen: ask for WORKSPACE
  - Second screen: three workflows 1) existing tree picker 2) File chooser to pick subtree, then #1 tree picker 3) projectview
  - Third screen: import options (optimizations, test folder names, rules to look for (java, kotlin)), job count
  - Import into an existing workspace, the existing WORKSPACE file should be pre-chosen
  - Fourth screen: List caveats. Suppress warning popups?
  - More fine grained status messages during import
- Large workspace support
  - better incremental logging
- Run -> External tools - we should populate it with Bazel commands

### Bigger/Long Term Ideas

- Implement a classpath container that is centered on java_library
  - would allow us to create a one Eclipse project for each java_library in a package
- Implement extension mechanism in SDK
- remote cache for Aspects
- BSP server on top of SDK
  - contribute to BSP directly (would need Scala, Kotlin support in SDK)
  - pull BSP protocol bits into our repo
- Bazel IDE preflight
  - build rule that is a bit like an aspect but is a rule in a BUILD file
  - outputs an enhanced projectivew that has all the dep/source structure/test classpath info

### Low Priority

- Scone abstractions SingleClasspathResourceTest.loadSingleResource fails from Eclipse
  java.lang.IllegalStateException: The classpath has more than one resource at path [settings-path.properties]
     at com.salesforce.sconems.abstractions.io.SingleClasspathResource.failIfMultipleMatchingResources(SingleClasspathResource.java:49)
