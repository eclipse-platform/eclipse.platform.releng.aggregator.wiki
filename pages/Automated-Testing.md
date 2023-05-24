# Automated Unit and Integration Testing

## Description

This document describes how to run Eclipse JUnit plugin tests from the
command line using Eclipse SDK JUnit test plug-ins and a testing
framework. This method of running tests is intended for anyone who
wishes to automate their testing process or reproduce the testing
mechanism used in Eclipse builds by the Eclipse Platform Release
Engineering team.

See [the Eclipse Test
Framework](Eclipse-Test-Framework) wiki page
for a description of the testing framework in general, and how it can be
used outside of the setup described here.

If you simply wish to write and run JUnit tests interactively from an
Eclipse workbench, try one of the links below:

[JUnit Support in
Eclipse](http://help.eclipse.org/juno/index.jsp?topic=/org.eclipse.jdt.doc.user/gettingStarted/qs-junit.htm)

[Testing Eclipse Plug-ins with
JUnit](http://help.eclipse.org/juno/index.jsp?topic=/org.eclipse.pde.doc.user/guide/tools/launchers/junit_launcher.htm)

## Requirements

1.  All test machines will require 1.5 and 1.6 java runtime environments
    installed to run all tests. See
    [\#testtargets](#testtargets) for details on which tests
    require a 1.5 level jre. All other tests can be executed with either
    jre levels.
2.  A properties file containing the following key-value pair:
    J2SE-5.0=\<path to 1.5 java executable\>. On Windows, the path must
    be enclosed with double quotes if it contains any space characters,
    e.g. *J2SE-5.0="c:/program files/jdk1.5.0/jre/bin/java"*.
3.  [Info-ZIP UnZip](http://www.info-zip.org/pub/infozip/UnZip.html)
    version 5.41 or later (or equivalent zip/unzip programs) installed
    and added to the path.
4.  The JUnit Plugin Tests `eclipse-Automated-Tests-`<buildId>`.zip`
    from an [Eclipse
    build](http://download.eclipse.org/eclipse/downloads). This ZIP
    contains the scripts to run the tests, the test framework plug-ins
    and the JUnit test plug-ins.
5.  An [Eclipse SDK
    distribution](http://download.eclipse.org/eclipse/downloads/) to
    test. Usually you will want to test a particular Eclipse build using
    a matching Automated Tests feature.
6.  To run the pde build tests you will need the
    eclipse-<buildId>delta-pack.zip from the [Eclipse
    build](http://download.eclipse.org/eclipse/downloads).
7.  To run the Team CVS tests you will need extssh access to a test CVS
    repository. The tests create a lot of junk modules and tags so you
    will want to keep the test repository separate from your development
    repository. While it is not necessary to clean up the repository
    between each Team test run you will probably want to clean it up
    periodically.
8.  Some of the p2 tests require a copy of the Eclipse Platform Runtime
    Binary archive for the platform you are testing. More information is
    available from the [Equinox Testing Wiki
    page](https://wiki.eclipse.org/Equinox/p2/Testing).

## Setup

1.  Extract the eclipse-Automated-Tests-<buildId>.zip or tar.gz. On
    Window, extract this file close to the root of the drive to prevent
    some path names from exceeding the 255 character limit. This will
    create a top-level directory `eclipse-testing`.
2.  Place the Eclipse SDK distribution to test (and the Eclipse Platform
    Runtime Binary) in the eclipse-testing directory. Do not extract
    these files as the test scripts will take care of this.
3.  To Run the PDE build scripts, save the
    eclipse-<buildId>delta-pack.zip to the eclipse-testing directory.

## Running Tests

From a command prompt or terminal:

1.  `cd` to the `eclipse-testing` directory
2.  \[Until  is fixed ...\] Pick a platform specific
    `testing.properties` file from
    [production/testScripts/configuration/sdk.tests/testConfigs](http://git.eclipse.org/c/platform/eclipse.platform.releng.aggregator.git/tree/production/testScripts/configuration/sdk.tests/testConfigs)
    and copy it here.
3.  Execute the following command:

*runtests -properties <path to properties file> \[-os
<operating system>\] \[-ws <windowing system>\] \[-arch <architecture>\]
\[-noclean\] \[-vm
<path to java executable>\]\[-Dtest.target=performance\]\[*targetname1
targetname2 targetname3 etc...''\] ''

All parameters and targets are optional on win32 systems with the
exception of "-properties". On \*nix systems, the os, ws and arch
parameters must be specified in addition to the -properties parameter.

To remote-debug test runs, add this line to the properties files, run
the tests, and then use Debug \> Remote Java Application to attach the
debugger to port 51234:

`extraVMargs=-agentlib:jdwp=transport=dt_socket,suspend=y,server=y,address=localhost:51234`

The JUnit test results are produced in individual xml files for each
test plug-in with a test.xml. These results are copied to the
eclipse-testing\\results\\xml directory. These results can be converted
into html by running the "genHtml" target (if they are not automatically
converted).

Please be aware that "Build Successful" printed to the console is NOT
indicative of tests passing.

## Parameters

<table>
<thead>
<tr class="header">
<th></th>
<th><p>Parameter</p></th>
<th><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>-os <operating system></p></td>
<td><p>The OS the tests are being run on. Such as, aix, hpux, linux, macosx, solaris, win32. <em>Default win32</em></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>-ws <windowing system></p></td>
<td><p>The windowing system the tests are being run on. Such as, cocoa, gtk, win32. <em>Default win32</em></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>-arch <architecture></p></td>
<td><p>The architecture the tests are being run on. Such as, x86, x86_64, ppc, sparc. <em>Default x86</em></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>-noclean</p></td>
<td><p>Run tests without installing a clean Eclipse (in "test-eclipse") between test targets. Default is to delete an existing test-eclipse directory and re-extract the Eclipse distribution between test targets.</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>-properties</p></td>
<td><p>As per requirements noted above, this is used to reference a properties file containing additional Ant properties used in running tests.Can be used to pass additional vm arguments to the Java virtual machine running the tests by adding the entry "extraVMargs=<the args to pass to the vm>" to the specified properties file.</p>
<p>At a minimum, the property file must include a "J2SE-5.0" property which specifies a path to a 1.5 java executable, for example:</p>
<p><em>J2SE-5.0="c:/program files/jdk1.5.0_06/jre/bin/java"</em></p>
<p>The path must be enclosed in double quotes if it contains spaces. This key-value pair is required to run JUnit plug-in tests that require a 1.5 level jvm.</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>-vm</p></td>
<td><p>When runtests is executed, two instances of eclipse are started: one to invoke the org.eclipse.ant.core.antRunner application to run a test.xml script in a test plug-in (outer instance) and another in which the JUnit tests are being executed (inner). By default, both will use the java executable on the system path. The -vm property is used to specify an alternate java executable. For example, "-vm c:\jdk1.7\jre\bin\java".</p>
<p>However, the -vm value is ignored by the inner vm for JUnit plug-in tests requiring a 1.5 JRE to execute (see <a href="#testtargets" title="wikilink">#testtargets</a>). This property must be used in conjunction with the -properties parameter described above at all times.</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>-Dtest.target=performance</p></td>
<td><p>Runs the performance target only in each test plug-in's test.xml. When running tests on Windows, enclose this parameter in double quotes, such as,</p>
<p>runtests "-Dtest.target=performance".</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>targetname1 targetname2 targetname3 etc..</p></td>
<td><p>Replace with a list of <a href="#testtargets" title="wikilink">#testtargets</a> to execute (space delineated). Each corresponds to an Ant target in the eclipse-testing/test.xml script.</p>
<p>For example,</p>
<p><em>runtests -os linux -ws gtk -arch x86 ant antui -properties vm.properties</em></p>
<p>This will execute the "ant" and "antui" test targets only. If not specified, the default "all" target will be executed.</p></td>
<td></td>
</tr>
</tbody>
</table>

## Appendix

<span id="testtargets">

### Appendix A: Test Targets

Ant targets in the [overall, main
test.xml](http://git.eclipse.org/c/platform/eclipse.platform.releng.aggregator.git/tree/eclipse.platform.releng.tychoeclipsebuilder/eclipse-junit-tests/src/main/scripts/test.xml)
which execute specific test suites. Typically each corresponds to the
execution of a test plug-in's test.xml. In addition to specific test
suites, there are some targets that define a group of tests, for example
*quickTests* is a set that runs relatively quickly whereas
*longRunningTests* defines a set of tests that can take many hours to
run.

All of these, groups and specific test suites, should be viewed as
examples at a point in time, as the exact list changes over time, and
the [overall, main
test.xml](http://git.eclipse.org/c/platform/eclipse.platform.releng.aggregator.git/tree/eclipse.platform.releng.tychoeclipsebuilder/eclipse-junit-tests/src/main/scripts/test.xml)
file has the definitive list.

<table>
<thead>
<tr class="header">
<th></th>
<th><p>Target name (special jvm requirements)</p></th>
<th><p>Description / test plug-in</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>all (<em>1.5 and 1.6 JREs required</em>)</p></td>
<td><p>Runs all the targets below. Default.</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>ant</p></td>
<td><p>org.eclipse.ant.tests.core</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>antui</p></td>
<td><p>org.eclipse.ant.tests.ui</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>compare</p></td>
<td><p>org.eclipse.compare.tests</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>coreexpressions</p></td>
<td><p>org.eclipse.core.expressions.tests</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>coreresources</p></td>
<td><p>org.eclipse.core.tests.resources</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>coreruntime</p></td>
<td><p>org.eclipse.core.tests.runtime</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>coretestsnet</p></td>
<td><p>org.eclipse.core.tests.net</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>equinoxsecurity</p></td>
<td><p>org.eclipse.equinox.security.tests</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>filebuffers</p></td>
<td><p>org.eclipse.core.filebuffers.tests</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>jdtapt <em>(JRE 1.5 required)</em></p></td>
<td><p>org.eclipse.jdt.apt.tests</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>jdtaptpluggable <em>(JRE 1.6 required)</em></p></td>
<td><p>org.eclipse.jdt.apt.pluggable.tests</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>jdtcompilerapt <em>(JRE 1.6 required)</em></p></td>
<td><p>org.eclipse.jdt.compiler.apt.tests</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>jdtcompilertool <em>(JRE 1.6 required)</em></p></td>
<td><p>org.eclipse.jdt.compiler.tool.tests</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>jdtcorebuilder <em>(JRE 1.5 required)</em></p></td>
<td><p>org.eclipse.jdt.core.tests.builder</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>jdtcorecompiler <em>(JRE 1.5 required)</em></p></td>
<td><p>org.eclipse.jdt.core.tests.compiler</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>jdtcoremodel <em>(JRE 1.5 required)</em></p></td>
<td><p>org.eclipse.jdt.core.tests.model</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>jdtcoreperf</p></td>
<td><p>org.eclipse.jdt.core.tests.performance</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>jdtdebug</p></td>
<td><p>org.eclipse.jdt.debug.tests</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>jdttext</p></td>
<td><p>org.eclipse.jdt.text.tests</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>jdtui</p></td>
<td><p>org.eclipse.jdt.ui.tests</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>jdtuirefactoring</p></td>
<td><p>org.eclipse.jdt.ui.tests.refactoring</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>jface</p></td>
<td><p>org.eclipse.jface.text.tests</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>jfacedatabinding</p></td>
<td><p>org.eclipse.jface.tests.databinding</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>ltkcorerefactoringtests</p></td>
<td><p>org.eclipse.ltk.core.refactoring.tests</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>ltkuirefactoringtests</p></td>
<td><p>org.eclipse.ltk.ui.refactoring.tests</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>osgi</p></td>
<td><p>org.eclipse.osgi.tests</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>pdeapitooling <em>(JRE 1.5 required)</em></p></td>
<td><p>org.eclipse.pde.api.tools.tests</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>pdebuild</p></td>
<td><p>org.eclipse.pde.build.tests</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>pdeui</p></td>
<td><p>org.eclipse.pde.ui.tests</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>relEng</p></td>
<td><p>org.eclipse.releng.tests</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>swt</p></td>
<td><p>org.eclipse.swt.tests</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>teamcore</p></td>
<td><p>org.eclipse.team.tests.core</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>teamcvs</p></td>
<td><p>org.eclipse.team.tests.cvs.core</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>text</p></td>
<td><p>org.eclipse.text.tests</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>ua</p></td>
<td><p>org.eclipse.ua.tests</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>ui</p></td>
<td><p>org.eclipse.ui.tests</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>uieditors</p></td>
<td><p>org.eclipse.ui.editors.tests</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>uiforms</p></td>
<td><p>org.eclipse.ui.tests.forms</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>uinavigator</p></td>
<td><p>org.eclipse.ui.tests.navigator</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>uiperformance</p></td>
<td><p>org.eclipse.ui.tests.performance</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>uircp</p></td>
<td><p>org.eclipse.ui.tests.rcp</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>uiviews</p></td>
<td><p>org.eclipse.ui.tests.views.properties.tabbed</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>uiworkbenchtexteditor</p></td>
<td><p>org.eclipse.ui.workbench.texteditor.tests</p></td>
<td></td>
</tr>
</tbody>
</table>

### Appendix B: Supported os, ws, and arch value combinations

Technically, any supported platform can be tested, but some are
supported "out of the box" and others would require a change to the
[overall, main
test.xml](http://git.eclipse.org/c/platform/eclipse.platform.releng.aggregator.git/tree/eclipse.platform.releng.tychoeclipsebuilder/eclipse-junit-tests/src/main/scripts/test.xml)
file. The following table contains the more common values that can be
used with the -os, -ws, and -arch switches, but the [overall, main
test.xml](http://git.eclipse.org/c/platform/eclipse.platform.releng.aggregator.git/tree/eclipse.platform.releng.tychoeclipsebuilder/eclipse-junit-tests/src/main/scripts/test.xml)
file has the most comprehensive list for any point in time.

<table>
<thead>
<tr class="header">
<th></th>
<th><p>Operating System (os)</p></th>
<th><p>Windowing System (ws)</p></th>
<th><p>Architecture (arch)</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>linux</p></td>
<td><p>gtk</p></td>
<td><p>x86</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>linux</p></td>
<td><p>gtk</p></td>
<td><p>x86_64</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>macosx</p></td>
<td><p>cocoa</p></td>
<td><p>x86_64</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>solaris</p></td>
<td><p>gtk</p></td>
<td><p>sparc</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>win32</p></td>
<td><p>win32</p></td>
<td><p>x86</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>win32</p></td>
<td><p>win32</p></td>
<td><p>x86_64</p></td>
<td></td>
</tr>
</tbody>
</table>
