## New process on 3rd Party process effective from Oct 2019

Effective from October 2019, Eclipse IP process on 3rd part content has
been updated. More details can be found from the
[blog](https://waynebeaton.wordpress.com/2019/11/13/reviewing-third-party-content/)
from Wayne Beaton. I have summarised what meant for us as follows.

### Dev stage

During the development, we are push commits that reference thir party
content without first checking with the IP Team. For any new third party
dependencies, check their license against the [approved
licencses](https://www.eclipse.org/legal/licenses.php#approved) from
Eclipse Foundation. If it is on the list, the library is likely safe to
use.

### Release stage

1\. No need to engage with Eclipse IP team via
[CQ](https://www.eclipse.org/projects/handbook/#ip-cq). No need to
create any [piggyback
CQs](https://www.eclipse.org/projects/handbook/#ip-piggyback).

2\. Check the third party dependency against the [ClearlyDefined
database](https://clearlydefined.io/).

3\. If exists, no op. Otherwise, create CQs for the third party
libararies not already avaiable on ClearlyDefined.

## Helpful command for determining dependencies

Use Maven to help determine the list of your dependencies. You can then
compare these to what's already been vetted by Eclipse and/or previous
MicroProfile releases. The following is an example of comparing the list
of dependencies for a given Component at the previous 1.0 release
(assuming it's clean) and the latest 2.0 release... If you are
performing a 1.0 release, then you'll have to evaluate each of your
top-level dependencies as potential Contribution Questionnaires.

**Note:** We are only concerned with the top-level dependencies used by
each Component (the dependencies that start with "+-" or the final "\\-"
in the maven dependency tree). The sub-branches of the dependency tree
do not have to be processed, since they are assumed to be okay due to
the top-level dependency clearance.

<code>

`git clone `<MP Component>
`cd `<MP Component>
`git checkout 1.0`
`mvn dependency:tree -Prelease | egrep -oh '^`
*I**N**F**O*
` (\+|\\)\-.*(:compile|:provided)$' > dep.1.0`
`git checkout 2.0`
`mvn dependency:tree -Prelease | egrep -oh '^`
*I**N**F**O*
` (\+|\\)\-.*(:compile|:provided)$' > dep.2.0`
`diff dep.1.0 dep.2.0`

</code>

## Old Process: Contribution Questionnaires (CQ)

All software contributed to or used by an Eclipse project needs to be
properly [vetted by the Eclipse Intellectual Property Office
(IPO)](https://www.google.com/url?q=https%3A%2F%2Feclipse.org%2Forg%2Fdocuments%2FEclipse_IP_Policy.pdf&sa=D&sntz=1&usg=AFQjCNFpDmP13ild3s9cIcL9d7jgVDyx1Q).
This vetting is initiated by a [Contribution
Questionnaire](https://www.eclipse.org/projects/handbook/#ip-cq). Once a
[Contribution Questionnaire is
created](https://projects.eclipse.org/projects/technology.microprofile/cq/create),
it is turned into an [IPZilla bug
tracker](https://dev.eclipse.org/ipzilla/). All interaction with the IPO
is then done via the associated bug tracker.

As an example, our Initial Contribution to Eclipse was [tracked via this
CQ](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=12628).

### Source Originality

Whenever a [Release is
created](https://www.eclipse.org/projects/handbook/#release) for the
overall MicroProfile project, an IP review is required. This process
should cover any updates required for our Initial Contribution vetting.
That is, as a component is developed, all of us need to keep an eye on
the source that is being integrated into our product to ensure we
understand it's origin and license.

### 3rd Party Open Source

Many of the open-source packages that MicroProfile utilizes are already
vetted and approved by Eclipse (ie. JSR APIs, Apache Commons libraries,
etc). In this case, we can
[piggy-back](https://www.eclipse.org/projects/handbook/#ip-ipzilla) on
top of the work that has already been done. But, a CQ is still required.
When creating a CQ for 3rd Party content, you enter the name and version
of the software in use. Most times, the software is registered under the
Maven artifactId (ie. commons-io or commons-lang3). Once you start
typing, Eclipse will be searching for a match. Be creative. If you can't
find a match, then you'll have to go through the full CQ process. A
piggy-back CQ is very easy to process.

### Build and Test Dependencies

All of the build and test dependencies that we use is a special case for
the 3rd Party open source. Instead of creating individual CQs for every
piece of build and test software (ie. arquillian, maven, hamcrest, etc),
we can group the request into a single CQ. This link has a [good
description of this
process](https://wiki.eclipse.org/Development_Resources/IP/Test_and_Build_Dependencies).

Since the MicroProfile project is developing individual components
(config, fault tolerance, metrics, etc), the initial set of Build and
Test CQs were created on a per-component basis. Here is an [example
Build and Test
CQ](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=13755).

### Type A vs Type B Due Diligence

This CQ Section of our process is a synopsis of a [much longer
discussion](https://groups.google.com/forum/#!topic/microprofile/CSP0rPutSGw)
that happened in our Google group and the associated CQs. We learned a
great deal during this initial IP vetting process. One of the key items
is the use of [Type A vs Type B Due
Diligence](https://groups.google.com/d/msg/microprofile/CSP0rPutSGw/nTYLz-Z1AgAJ).
For our initial efforts, Type A (licensing review) is much easier to
process, especially for our preliminary component releases. Type B is a
much more thorough review of the material. Once we get through these
initial reviews with Type A, we may change to Type B. But, for now, Type
A reviews are sufficient.

### Spreadsheet

To help with keeping track of our 3rd Party Dependency clearances, I
have created this [Google Sheet
(spreadsheet)](https://docs.google.com/spreadsheets/d/170UzbBpMK-K50maXVpwcyQ481x1fSo4u2d6gDlKoPts/edit#gid=0).
Please reference this spreadsheet as you are creating or updating your
pom.xml files with your component's dependencies. It is currently sorted
on the name of the 3rd Party Dependency, which is normally based on the
Maven artifactId. We will need to keep this up-to-date for the overall
MicroProfile project. (Let [Kevin](mailto:kwsutter@gmail.com) know if
you don't have access to this spreadsheet.)

### A flowchart, if you are interested...

Eclipse also provides [this
flowchart](https://www.eclipse.org/legal/EclipseLegalProcessPoster.pdf)
as a guide to help find your way through their IP process... It's not
for the faint of heart, but it did help with deciphering some of the ins
and outs of the process.

[Category:MicroProfile](Category:MicroProfile "wikilink")