Contributing to matrix-spec
===========================

Everyone is welcome to contribute to the Matrix specification!

Please ensure that you sign off your contributions. See `Sign off`_ below.

Code style
----------

The documentation style is described at
https://github.com/matrix-org/matrix-spec/blob/main/meta/documentation_style.rst.

Matrix-spec workflows
---------------------

Specification changes
~~~~~~~~~~~~~~~~~~~~~

The Matrix specification documents the APIs which Matrix clients and servers use.
For this to be effective, the APIs need to be present and working correctly in a
server before they can be documented in the specification. This process can take
some time to complete.

Changes to the protocol (new endpoints, ideas, etc) need to go through the
`proposals process <https://matrix.org/docs/spec/proposals>`_.

Other changes
~~~~~~~~~~~~~

The above process is unnecessary for smaller changes, and those which do not
put new requirements on servers. This category of changes includes the
following:

* Changes to the scripts used to generate the specification.

* Addition of features which have been in use in practice for some time, but
  have never made it into the spec (including anything with the `spec-omission
  <https://github.com/matrix-org/matrix-spec/labels/spec-omission>`_ label).

* Likewise, corrections to the specification, to fix situations where, in
  practice, servers and clients behave differently to the specification,
  including anything with the `spec-bug
  <https://github.com/matrix-org/matrix-spec/labels/spec-bug>`_ label.

  (If there is any doubt about whether it is the spec or the implementations
  that need fixing, please discuss it with us first in `#matrix-spec:matrix.org`_.)

* Clarifications to the specification which do not change the behaviour of
  Matrix servers or clients in a way which might introduce compatibility
  problems for existing deployments. This includes anything with the
  `clarification <https://github.com/matrix-org/matrix-spec/labels/clarification>`_
  label.

  For example, areas where the specification is unclear do not require a proposal
  to fix. On the other hand, introducing new behaviour is best represented by a
  proposal.

* Design or aesthetic changes, such as improving accessibility, colour schemes,
  etc. Please check in with us at `#matrix-docs:matrix.org`_ with your proposed
  design change before opening a PR so we can work with you on it.

For such changes, please do just open a `pull request`_. If you're not sure if
your change is covered by the above, please visit `#matrix-spec:matrix.org` and
ask.

.. _`pull request`: https://help.github.com/articles/about-pull-requests
.. _`#matrix-spec:matrix.org`: https://matrix.to/#/#matrix-spec:matrix.org
.. _`#matrix-docs:matrix.org`: https://matrix.to/#/#matrix-docs:matrix.org


Adding to the changelog
~~~~~~~~~~~~~~~~~~~~~~~

All changes to the contents of this repository require a changelog entry. Adding to the changelog can only
be done after you've opened your pull request, so be sure to do that first.

The changelog is managed by `Towncrier <https://github.com/twisted/towncrier>`_ in the
form of "news fragments". A news fragment should be added to the relevant areas of the
spec you changed. A directory for each area exists under ``changelogs/``. Any changes
which don't affect the spec content itself, such as the build script, formatting, CSS,
etc. should be documented under the ``internal`` area. Refer to later in this section
for more examples.

To create a changelog entry, create a file named in the format ``prNumber.type`` in
the ``newsfragments`` directory within the relevant area. If a single PR needs several entries of the same
``type`` in one directory, append a numeric counter, e.g. ``prNumber.type.1`` and
``prNumber.type.2``. The ``type`` can be one of the following:

* ``new`` - Used when adding new endpoints. Please match the following example
  format, being sure to use the full ``/_matrix/...`` path and method:

  .. code-block::

    Add `GET /_matrix/client/v3/account/whoami` as per [MSC1063](https://github.com/matrix-org/matrix-spec-proposals/pull/1063).

* ``feature`` - Used when adding backwards-compatible changes to the API. Reference
  the MSC which introduced the changes by suffixing the news fragment with "as per"
  and a link:

  .. code-block::

    Add the `m.preview_url` capability, as per [MSC4452](https://github.com/matrix-org/matrix-spec-proposals/pull/4452).

* ``clarification`` - Used when an area of the spec is being improved upon and does
  not change or introduce any functionality.

* ``breaking`` - Used when the change is not backwards compatible.

* ``deprecation`` - Used when deprecating something.

* ``removal`` - Used when removing something that was unused or previously deprecated.
  Note that some cases might prefer to use ``breaking`` to draw more attention to them,
  such as removing previously-deprecated query string support for access tokens.

All news fragments must be a brief one sentence summary explaining the changes
introduced in the PR. The sentence must end in a full stop, and can use Markdown
for any formatting.

The intended audience of the spec is primarily authors of implementations in direct
contact with the protocol (SDK maintainers, server implementation authors, etc.).
News fragments should be descriptive for that audience's understanding. ``internal``
news fragments should primarily be written for this repo's maintainers and contributors
to read.

When referring to an endpoint in the spec, use the HTTP method and full path of
that endpoint in a single inline code block. For example:

.. code-block::

  `PUT /_matrix/federation/v1/3pid/onbind` is actually a `POST` endpoint.

instead of

.. code-block::

  Fix `/onbind` from `PUT` to `POST`.

Changes which span multiple PRs should use the same news fragment contents. For
example, ``Fix various typos throughout the specification.`` is the preferred text
for typo fixes.

Please feel free to credit yourself in your news fragment with "Contributed by @your_github_username."
suffixed to the end.

Sign off
--------

We ask that everybody who contributes to this project signs off their
contributions, as explained below.

We follow a simple 'inbound=outbound' model for contributions: the act of
submitting an 'inbound' contribution means that the contributor agrees to
license their contribution under the same terms as the project's overall 'outbound'
license - in our case, this is Apache Software License v2 (see LICENSE).

In order to have a concrete record that your contribution is intentional
and you agree to license it under the same terms as the project's license, we've adopted the
same lightweight approach used by the `Linux Kernel <https://www.kernel.org/doc/html/latest/process/submitting-patches.html>`_,
`Docker <https://github.com/docker/docker/blob/master/CONTRIBUTING.md>`_, and many other
projects: the `Developer Certificate of Origin <http://developercertificate.org/>`_
(DCO). This is a simple declaration that you wrote
the contribution or otherwise have the right to contribute it to Matrix::

    Developer Certificate of Origin
    Version 1.1

    Copyright (C) 2004, 2006 The Linux Foundation and its contributors.
    660 York Street, Suite 102,
    San Francisco, CA 94110 USA

    Everyone is permitted to copy and distribute verbatim copies of this
    license document, but changing it is not allowed.

    Developer's Certificate of Origin 1.1

    By making a contribution to this project, I certify that:

    (a) The contribution was created in whole or in part by me and I
        have the right to submit it under the open source license
        indicated in the file; or

    (b) The contribution is based upon previous work that, to the best
        of my knowledge, is covered under an appropriate open source
        license and I have the right under that license to submit that
        work with modifications, whether created in whole or in part
        by me, under the same open source license (unless I am
        permitted to submit under a different license), as indicated
        in the file; or

    (c) The contribution was provided directly to me by some other
        person who certified (a), (b) or (c) and I have not modified
        it.

    (d) I understand and agree that this project and the contribution
        are public and that a record of the contribution (including all
        personal information I submit with it, including my sign-off) is
        maintained indefinitely and may be redistributed consistent with
        this project or the open source license(s) involved.

If you agree to this for your contribution, then all that's needed is to
include the line in your commit or pull request comment::

    Signed-off-by: Your Name <your@email.example.org>

Git allows you to add this signoff automatically when using the ``-s``
flag to ``git commit``, which uses the name and email set in your
``user.name`` and ``user.email`` git configs.