Getting Your Hands Dirty with Drupal
====================================

> This is a rough outline of issues that came up working on a couple of modules, it needs a lot of work to be useful.  The plan is to turn it into a quickstart guide to working with D7 and Planetary. 

Introduction
------------

This report aims to capture the specific Drupal knowledge that was
needed (and gained) during the process of re-building the PlanetMath
website in Drupal 7.  It adds considerable detail to the “work in
progress” paper I previously presented at the 2012 Conference on
Intelligent Computer Mathematics.

The report is not a replacement for a good technical book – which is
itself no replacement for the slow learning process that happens via
support requests and bug reports submitted through <http://drupal.org>
and IRC.  One can also learn a lot in person, at Drupal meetups.
Mostly, however, one learns by doing – and so I’m aiming to capture
what I’ve learned that way, here. The key themes become sections,
below.

The basics of working with Drupal
---------------------------------

Backups, `drush ard all,default –destination=../Backups/...` : scp
that to disk from time to time.

Load the latest code onto Github.

`find . -mtime -10` or `N` instead of `10`. Copy files over.

Merging everything else into D7.12

Clicking through the main links, what happens?

Which version of `latex_field` is current?

Schema: add the metadata field? Drupal 7.12 was needed.

Check out Drupal’s “cron” setup.

Updated to D7.12, uninstalled, truncate cache, delete from
`field_config`, reinstall... map `latex_field` to article type.

files, filter, drutexml, latex: We need a way to rebuild all of the
XHTML and metadata upon re-importing.

Workflow: problem, add solution.

Rewrite, engine update, how to apply patches?

Get URL aliasing (e.g. for images and other uploads) sorted out...

We will want a new dump from PM. Do I know how to make these, or where
to find them? Yeah, I can find them. However I’m not sure if what we
have there gives me all the info we need for a Git conversion. (It does,
but we still haven’t hooked Git up into the systeme.)

#### Finishing up the alpha

This was the kind of tasklist that confronted me:

-   Complete the different functionality around problem solving
-   Check into github those things which need to be there
-   Import content, using a recent database dump
-   Check that all the needed interactions are there
-   Look at the list and refine the list of things that happen
-   Collections (browsing the list of all problems for example is too
    much).

Feature overview
----------------

#### Topics

Questions, requests, profile, private message, tags/sections, scoring,
notices, “ads”, orphanage, formatting, speed, backlinks. Fix groups,
editing UI. Integrate everything.

#### Motivation

> “A student’s use of the resource helps her learn and improves the resource in the process”. 

(Look at the USE CASE I wrote up, consider extensions, like uploading
a problem or cross-referencing a problem to find similar problems.)
The idea of improving course materials via crowdsourcing can be used
by other parties at various levels. Enhancing content and platforms to
enable enhanced usage tracking... visualizing use... providing
dashboards to manage analytics data. (Here I wonder if some of the
Khan stuff can be used directly?)

Note that this grant wasn’t funded, with the stated reason: it looks
more like a continuation of an existing project than a “new” project.
Maybe it was also just vague, or concerned with building something
that’s not modular enough. But it is, nevertheless, an interesting sort
of approach.

Business model?

#### Comparison with the legacy system

It was a relatively quick change to Noosphere 1.5 to add problems and
solutions. However, it’s not as flexible about manipulations thereof.

#### Specific dependencies

`notify_user` : create a “system message” node? Notify when:

- (watch) an article is edited, a forum is updated
- (correction) correction accepted/rejected
- (article) a solution is checked, a request is filled, orphaning is pending

`_watcher_user_set_watching_mode`

The installation profile
------------------------

This is likely to be slightly annoying with lots of point and click, but
a good chance to try and compare and debug my ‘profile’ too.

Features need to be loaded later. Where is info about the installed
modules stored in Drupal’s database?

Note also: selectively disabling some of the modules should help make
the profile work better for dev work, i.e. faster.

The profile needs testing.

Blocks: done Config for pathautho: done

Figure out what the problem is with OG configuration in the profile.

What not to do
--------------

Patching core: what does it take to get a given patch into D7?

Anatomy of a module
-------------------

#### Something simple: setting up fields

Do we know which collaborations are “public” and which are “private”?

#### `planetmath_edit_article` might be a good example

Canonical name shouldn’t be made editable to the user. There shouldn’t
be spaces at the beginning or end of a title.

We needed to make some things disappear from the editing UI.

Commit: code for dealing with preambles (check)

#### Interaction block might be another nice one

Do we need things like “unattach problem from this article”? How about
“unattach correction”? The workflows are slightly different, that’s for
sure. Corrections need an “accept” logic, whereas “reviews” do not.
Note, this is similar to the question about reviewing articles on their
way into the encyclopedia (see above).

SPARQL and metadata
-------------------

#### Why this is interesting

Things link like: 

```latex
$A\rightarrow \{C,P\} S R$.
```

Add certification field to reviews: done

Show connections appropriately Get list of problems without solutions

Move the links at the bottom of the page into an “interact” box at the
right.

“Revisions” to problems need to show up

#### Why Drupal seemed like a good idea

Add back: `sparql` and `sparql_registry`

PyRDFa module should clean up after itself!

Maybe we should ship the code with ARC2 lib installed? Actually that
doesn’t seem to work.

A virtuoso API. Maybe emphasize adding RDFa more?

```latex
\msc{47A32}
\author{jac}
\title{Happy Theorem}
```

Get metadata like this into the XHTML, extract it, put it into the store
(all done: still need to check the deletion case however!).

We needed to install and populate the triple store with classification
data. We didn’t find the famous `sparql_views` module to be particularly
useful for our needs, maybe we just didn’t understand it?

With new articles: `hook_node_insert` (populate them with a suitable
preamble) when updating: `hook_node_presave`.

What happens if the user has deleted some metadata fields or put in
illegal values? (Well, we don’t let the user edit the TeX directly, we
just take what they put into the form... but nevertheless, we might need
to do some checking for `}`, for example, since that could screw up the
tex processor).

Later: `svn commit myarticle.tex -m "Bla"` (and extract metadata as part
of the post-commit).

We should also be updating the triple store information when the user
**transfers ownership**.

Rather than storing the metadata field “within” the user-editable
preamble field, we just decided to go ahead and create an extra textarea
as part of the `latex_field`.

If we want to store triples like “16puzzle is related to 17 puzzle”
then we will have some work to do.

Triple or other way to find things:

```
MSC Categories $\rightarrow$ Articles$ \rightarrow$ Problems
```

Problems could also connect to other problems (hasAssociatedProblem).

We could do some kind of “fuzzy annotations” but that might be
expensive.

We’d like to be able to do: “Give me problems about games that have
solutions”. (This might be a place for SPARQL views?)

Deyan: design an RDFa binding for something like
`\addproblem{SquarePuzzleProblem}`.

We need a way to get the sparql store location set. (Actually we can
just stick this in `msc_browser`).

Hook so that RDFa extractor runs on “save” event. Replace the old data
with new data. Tricky, because we need to get it at the right point in
time.

Extra bonus: nice displays of query results.

(Note: caching the MSC information would provide a nice speed up...)

`\pmproposedsoln{SquarePuzzleSoln1}`

Add a solution. `\pmsolves{SquarePuzzle}`.

Press save.

Instead of using a triple-based solution, we ended up just maintaining a
table of article nids and associated problem nids.

Problem 1: use a flag and `node_load` to do the metadata processing?

#### Why Drupal may actually have been a good idea

Views! We need a feed of problems without solutions, solutions without
reviews, etc., and these are extremely easy to make.

#### Why virtuoso was also a good idea

What links here? (Ask Virtuoso.)

Tracking user behavior
----------------------

This is basically an example of the “metadata” topic discussed in the
previous section – though the term “paradata” has been advanced to
describe data about use (as opposed to data about content), and I tend
to prefer this term.

In particular: if you’re not logged in, you don’t get any personal
metadata!

Considering using Virtuoso or Drupal for activity data...

Export current config for userpoints. `userpoints_nc`?

We need a “scoresheet” extracted from the user score information.

#### Collections (or “playlists”)

“Add to playlist” link (like on Youtube).

Suitable link to (my) playlists

Re-order items in a playlist, get the metadata/paradata display working:
collections can show tasks, and “my progress”.

Users and workflow
------------------

Description logics. Users. Can we say “What a user knows about”? Can we
say who is an “expert”?

Is there a “review” step on the way to publishing something in the
encyclopedia?

Cylinder sets... can show us if two people are working on “similar
topics” at a given point in time. Then we might want to put them
together to form a little ad hoc study group.

Groups and permissions
----------------------

Every article is a group? Not any more.

Coauthor groups

Groups and permissions - Note: for the most part, groups have been our
method for handling permissions (describe this)

They are: site-wide, user-specific, generated partly on the fly.

Apply to become a co-author?

Designate an existing team as a buddy list?

Workflow related to teams: Can Lucas have a list of algebra articles by
Joe in his team (that he can’t edit, until he invites Joe, who can then
transfer some subset of the articles, etc)?

(Is my workplan article publicly editable? Maybe I need to share it with
specific co-authors. Note that there is still that “group loophole” to
deal with.)

Information about buddy lists had to be recorded in a couple of places
(the user object, and the group system)...

Joining a group: Request, confirm, add? Request, Add?

Different places where we may want to have different levels of
permissions, questioning, triple handshakes, etc

Button/block to transfer articles: done

Text on nodes should say “owner” not “submitted by” or whatever.

The “groups audience” should be shown on the article.’

Need: group permissions to be squared away

Groups policy: 
1. Coauthor group of article A – all coauthors of A can edit A.
2. Team – all members of a team can edit all articles shared by the team
3. Buddy list of U – all members can edit all items created by U

Groups: who’s in them? Search across them? Search within them? Associate
with content.

Group stuff: information needs to show up on user pages, group pages,
articles, the group list...

Adding content should be easy...

“Forums intersect group” - to show all postings from people in e.g. a
course

How will people coordinate work?

Can we catch up with what people (e.g. in a group) are doing by using a
shared activity stream?

Migration
---------

Migration-related TODO items: migrate requests, thinking of them as a
type of question

Comments: Node, OP, reply to etc. all had to be sorted out

Errors mid-migration: where do these come from?

Does Correction import work?

There should be a fairly simple way to overwrite the Drupal-generated
score with the old score. And maybe some way to replay the “activities”
that went into making that score (though that seems a bit doubtful).

Conclusion
----------

- Time, presence, money, emotions, taking care, healthy boundaries...
- Feeling like it’s a chore vs feeling like it’s a creative process...
- “fractal knowledge”...
