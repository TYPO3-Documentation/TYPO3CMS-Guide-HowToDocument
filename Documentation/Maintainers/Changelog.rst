:navigation-title: Changelog

..  include:: /Includes.rst.txt
..  index::
    Documentation; Update
    Documentation; New releases
..  _howto-update-docs:
..  _update-docs:

===================================
Apply Changelog entries to the docs
===================================

When a change in the TYPO3 Core potentially affects users, the Core team
creates or edits a
`changelog entry <https://docs.typo3.org/permalink/changelog:start>`_. The
documentation must then be updated to match, often by adding a version directive
that links back to the original changelog entry. For example, the following
directive tells readers that a hook is deprecated in version 12.3 and what to
use instead:

..  deprecated:: 12.3
    :changelog: deprecation-100307-1679924603

    The hook :php:`$GLOBALS['TYPO3_CONF_VARS']['SC_OPTIONS']['t3lib/class.t3lib_userauth.php']['logoff_pre_processing']`
    is deprecated since TYPO3 12.3, use the event
    :php-short:`\TYPO3\CMS\Core\Authentication\Event\BeforeUserLogoutEvent` instead.

..  seealso::
    Version directives are removed after one or two versions, so only put
    temporary information in them, such as how to migrate. See
    :ref:`What belongs in a version directive <rest-versions-what-belongs-in-directive>`.

Each Core change that also changes the changelog automatically creates an
`issue in the Changelog-To-Doc repository <https://github.com/TYPO3-Documentation/Changelog-To-Doc/issues>`_.
New issues should be treated with priority.

..  contents:: Table of contents

..  index:: pair: Changelog; Triage
..  _changelog-triage:

Triage new issues
=================

New issues in Changelog-To-Doc have a single version label, such as
:guilabel:`15.0` or :guilabel:`14.3.x`. Triage is the process of deciding if and
where the documentation needs to change to reflect the change in the Core.
Each issue is dealt with in one of three ways:

*   **No docs needed:** add the :guilabel:`No docs needed` label, comment on the
    reason, and close the issue.
*   **Needs documenting:** add a label for the relevant manual and the type of change, and
    add a comment about which pages need to change and how. The issue remains open.
*   **Already documented:** comment on where the change has already been
    documented, and close the issue. Do not add a :guilabel:`No docs needed` label.

..  _changelog-triage-read:

Read about the change
---------------------

The issue will contain the commit message and the changelog entry. Check the code
changes (the diff) in the linked Core commit too, not only the commit message.
The commit message may use a different name for an option than the code does. In
your comment, always use the name from the Core code. Check every class, option,
and default value that you mention against the Core source of each affected
version.

Check whether the commit also updated the documentation of a system extension,
in :file:`typo3/sysext/<extension>/Documentation/`. If so, the change has
already been documented.

..  _changelog-triage-search:

Search the manuals
------------------

Search all of the manuals for classes, methods, options, and labels that are
affected by the change, not only the manual that seems to fit. Also check the
TSconfig Reference, the Exceptions Reference, the tutorials, and system extension
manuals.

The change does not need documenting if:

*   It only fixes or adds to the changelog itself.
*   No manual covers what changed, and the changelog entry tells readers
    everything they need to know to migrate. This is often the case for internal
    methods and for database schema changes in single extensions.
*   The manuals already describe the new behavior correctly.
*   It only changes how something looks in the backend and does not add an
    option. If the changed part of the backend already has an option, do not
    add a :rst:`versionadded` to it, because the option itself is not new.

If you are not sure, label the manual and say so in the comment. Ask in
the `#typo3-documentation <https://typo3.slack.com/app_redirect?channel=C028JEPJL>`__
channel on Slack.

..  _changelog-triage-labels:

Labels
------

Add a label for each manual that needs to be changed, for example
:guilabel:`TYPO3 Explained`, :guilabel:`TCA reference`,
:guilabel:`TSconfig Reference`, or :guilabel:`Editors Tutorial`. Add
a single label for the type of change: :guilabel:`Feature`,
:guilabel:`Breaking`, :guilabel:`Deprecation`, or :guilabel:`Important`.
You can also add topic labels, such as :guilabel:`PSR-14 Event` or
:guilabel:`Extbase`, to make related issues easier to find.

The manuals of system extensions such as
EXT:scheduler, EXT:redirects, or EXT:reactions are part of the Core.
Changes to them go through Gerrit rather than GitHub. Label them with
:guilabel:`EXT:<extension>` if the label exists, and with
:guilabel:`Gerrit`.

..  _changelog-triage-comment:

The comment
-----------

Write the comment for the person who will document the change. Assume that
this is the first time that they have looked at the issue.

*   Start with the outcome: "No docs needed:" with the reason, or "Needs
    documenting in <manual>".
*   Say which page and section need to change, and what to add, change, or
    remove. Be specific about the reST markup, write for example:

    *   Add a :rst:`versionadded` directive for 15.0.
    *   Move the confval to :file:`404.rst` and add the field :rst:`:removed:`.

*   Put permalinks to pages such as
    :samp:`https://docs.typo3.org/permalink/{interlink}:{anchor}` on their own line,
    see
    `Permalinks <https://docs.typo3.org/permalink/h2document:permalinks>`_.
    Open every permalink to check that it works before you post the comment.
    Copy the anchor from the published page, not from the reST source. Anchors
    that contain underscores in the source have hyphens on docs.typo3.org, for
    example `my_anchor` becomes `my-anchor`.
*   Link to related issues with their full URL.
*   If you notice outdated text in a manual while searching, mention it in a
    separate paragraph of your comment, even if it has nothing to do with the
    Core change. Do this even if your outcome is "No docs needed".

The comment follows the same writing rules as the documentation, see
`rules for sentences <https://docs.typo3.org/permalink/h2document:content-styleguide-sentences>`_.

Post the comment before you close the issue. If you close the issue first and
the comment then fails to post, the issue is left closed without an explanation.

..  index:: pair: Updates; Commit messages

..  _howto-update-docs-commit-messages:

Commit messages
===============

Once you have finished making your changes and the documentation now reflects the
Changelog-To-Doc issue, add the full URL of the issue to your commit message so that
others can easily see why you made the change, for example:

..  literalinclude:: /_CodeSnippets/_ChangelogCommitMessageExample.txt
    :caption: Example commit message
    :language: text
    :emphasize-lines: 3

See also :ref:`commit message conventions <commit-messages>`.

..  index:: pair: Updates; Pull requests
..  _howto-update-docs-one-pr-per-issue:

One pull request per issue
==========================

Create a separate pull request for each `Changelog-To-Doc issue
<https://github.com/TYPO3-Documentation/Changelog-To-Doc/issues>`__, and give it
the same title as the issue. Do not combine several issues in one pull request,
even if they affect the same page.

Sometimes a new feature is dropped from the Core before release, and its
documentation has to be removed again. This is easy if the documentation has its
own pull request: you can undo that pull request, and the documentation of other
features stays as it is.

..  index:: pair: Changelog; TYPO3 versions
..  _changelog-affected-versions:

Which TYPO3 versions are affected?
==================================

Before you start writing, find out which TYPO3 versions include the Core change.
This will tell you:

*   which branches of the documentation to work on
*   which versions to list in the `Releases:` line of the commit message
*   which backport labels to add to the pull request. See
    :ref:`Backport changes <backport-changes>`.

For a quick check, look at the version label on the Changelog-To-Doc issue, such
as :guilabel:`14.2`. The label is added automatically and comes from the
changelog folder name. If the label and the folder name are different, use the
folder name.

To be certain about which versions include a change, locate the folder that contains the
changelog entry in the
`TYPO3 Core repository <https://github.com/TYPO3/typo3>`__. Changelog entries
are stored in :file:`typo3/sysext/core/Documentation/Changelog/<version>/`. The
folder name is the first version that includes the change, for example, folder
:file:`14.3.x` contains all patch releases after version 14.3.0 has already been
released. Later versions include the same change. For example:

*   :file:`14.3.x/Important-110591-CustomColumnsInTheWorkspacesModule.rst`:
    the change was made after the initial 14.3 LTS release so it first appears
    in a 14.3 patch release (14.3.7) and is also in 15.0.
*   :file:`14.2/Feature-108975-AddConfigurationProviderForExtbaseClassConfiguration.rst`:
    the change was first included in 14.2.0 and is therefore also in 14.3 and 15.0.
*   :file:`13.3/Feature-104878-IntroduceDashboardWidgetForPagesWithLatestChanges.rst`:
    the change was first included in 13.3.0. It is also in 13.4.0 and all 14.x
    and 15.x releases since.

To find the exact release, for example for a change in the folder
:file:`14.3.x`, use `Gerrit <https://review.typo3.org>`__:

#.  Open the link to Gerrit in the commit message, after `Reviewed-on:`.
#.  Check the branch under :guilabel:`Repo | Branch`. If the change was
    backported, open the change for the branch you need, such as `14.3`, under
    :guilabel:`Cherry picks`.
#.  Open the :guilabel:`⋮` menu in the upper right corner and select
    :guilabel:`Included In`.

The lowest version number in the list is the first release with the change. The
list may not be in order, so check all of the numbers. If the list only shows a
branch, such as `main`, no release from that branch includes the change yet. It
may already be released from another branch, so check the :guilabel:`Cherry
picks` as well.

Do not rely on the `Releases:` line in the commit message of the Core
change. It often only says `main`, which is the branch for the next TYPO3
version and does not tell you the version number. For example, a change made on
`main` before the 14.2 release is part of 14.2, but its commit message still
says `main`.

..  _changelog-unreleased-features:

Features that are not released yet
----------------------------------

You can document a feature before it is released. Use the version it is planned
for, such as 15.0, even if the version has not yet been released. Documentation should
ideally be in place before a version is released, not afterwards.

If a feature is dropped before release, its changelog entry is deleted, creating
a new Changelog-To-Doc issue. Add the URL of the new issue to
your commit message when you revert the corresponding documentation change.

..  _changelog-affected-versions-directive:

Which version to put in a version directive
-------------------------------------------

The changelog entry folder will help you decide which version number to use. This
applies to version directives, such as :rst:`..  versionadded::`, and to the
confval fields :rst:`:added:`, :rst:`:changed:`, :rst:`:deprecated:`, and
:rst:`:removed:`:

*   **Minor release folders**, for example :file:`14.2` or :file:`15.0`: use the
    folder name as the version number.
*   **Patch release folders**, for example :file:`14.3.x`: use the exact patch
    release that first included the change, for example `14.3.8`. If it has not
    been released yet, use the next patch release. To find the exact release, see
    :ref:`Which TYPO3 versions are affected? <changelog-affected-versions>`.

For example, the changelog entry
:file:`14.3.x/Important-106077-NoLiveEditingOfWorkspaceAwareTablesInWorkspaces.rst`
was first released in 14.3.8:

..  code-block:: rst

    ..  confval:: versioningWS_alwaysAllowLiveEdit
        :changed: 14.3.8 important-106077-1789503919

..  index::
    Documentation; Deprecations
    reST directives; deprecated
..  _changelog-deprecations:

Deprecations in the Changelog
=============================

Mark every deprecation with the :rst:`..  deprecated::` directive. Include the
version in which it was deprecated, and say what to use instead:

..  deprecated:: 12.3
    :changelog: deprecation-100307-1679924603

    The hook :php:`$GLOBALS['TYPO3_CONF_VARS']['SC_OPTIONS']['t3lib/class.t3lib_userauth.php']['logoff_pre_processing']`
    is deprecated since TYPO3 12.3, use the event
    :php-short:`\TYPO3\CMS\Core\Authentication\Event\BeforeUserLogoutEvent` instead.

..  code-block:: rst

    ..  deprecated:: 12.3
        :changelog: deprecation-100307-1679924603

        The hook :php:`$GLOBALS['TYPO3_CONF_VARS']['SC_OPTIONS']['t3lib/class.t3lib_userauth.php']['logoff_pre_processing']`
        is deprecated since TYPO3 12.3, use the event
        :php-short:`\TYPO3\CMS\Core\Authentication\Event\BeforeUserLogoutEvent` instead.

A deprecated feature is usually removed in the next major version. When that
happens, remove its documentation, including the directive, from the branch for
that version. Using the correct directive makes these places easy to find.

..  index::
    Documentation; Breaking changes
    reST directives; versionchanged
..  _changelog-breaking-changes:

Breaking changes in the Changelog
=================================

A breaking change is usually announced by a
:ref:`deprecation <changelog-deprecations>` in an earlier version. In that case,
remove the documentation of the deprecated feature.

If readers are likely to look for the old feature, leave a
:rst:`..  versionchanged::` directive that says what to use instead:

..  versionchanged:: 12.0
    :changelog: deprecation-96972

    The widely used :php:`->execute()` method has been split into
    :php:`->executeQuery()` and :php:`->executeStatement()`.

..  code-block:: rst

    ..  versionchanged:: 12.0
        :changelog: deprecation-96972

        The widely used :php:`->execute()` method has been split into
        :php:`->executeQuery()` and :php:`->executeStatement()`.

To make the change stand out more, put the directive inside a warning or info
box:

..  warning::
    ..  versionchanged:: 12.0
        :changelog: deprecation-96972

        The widely used :php:`->execute()` method has been split into
        :php:`->executeQuery()` and :php:`->executeStatement()`.

..  code-block:: rst

    ..  warning::
        ..  versionchanged:: 12.0
            :changelog: deprecation-96972

            The widely used :php:`->execute()` method has been split into
            :php:`->executeQuery()` and :php:`->executeStatement()`.

Using the correct directive makes these notes easy to find and remove in later
versions.

..  index::
    reST directives; versionadded
..  _changelog-feature:

New features in the Changelog
=============================

If a feature was added in a recent TYPO3 version, readers on older versions do
not have it yet. Mark the feature with the :rst:`..  versionadded::` directive
to show which version it was added in:

..  versionadded:: 13.0
    :changelog: feature-101544-1691063522

    A PHP attribute :php:`\TYPO3\CMS\Core\Attribute\AsEventListener` is
    available to autoconfigure a class as an event listener.

The directive tells readers which version they need to use the feature. This
helps if they are reading the manual for a different version than the one they
have installed.

The Documentation Team removes the directive once all supported TYPO3 versions
include the feature.
