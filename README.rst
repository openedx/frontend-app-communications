frontend-app-communications
###########################

|license-badge| |status-badge| |ci-badge| |codecov-badge|


Purpose
********

A tool used by course teams to communicate with their learners. The interface for anything related to instructor-to-learner communications. Instructor bulk email, for example.

Branches and Releases
*********************

This app is published to NPM as ``@openedx/frontend-app-communications`` by
``semantic-release``. Its branches follow `OEP-10 ADR 0002`_:

``master``
  Unstable. Every merge publishes a prerelease, which goes out on the
  ``latest`` dist-tag until ``stable`` first publishes. Breaking changes land
  here with no DEPR process and no warning, so it is not supported in
  production. All changes, including bug fixes, should target this branch
  first.

``stable``
  Will carry the newest stable major and own the ``latest`` dist-tag. It is
  cut, but has not published yet.

``n.x`` and ``n.m.x``
  Maintenance branches for majors and minors that ``stable`` has moved past.
  Each owns the dist-tag matching its own name.

Both ``.releaserc`` and the ``Release CI`` workflow already know the whole
layout, so a new line starts publishing as soon as its branch is pushed.

This repository is no longer branched or tagged for Open edX releases in its
own right. It participates by published version instead, per
`OEP-10 ADR 0003`_.

The legacy micro-frontend lives on in the `legacy-mfe`_ branch, cut from the
last commit before this conversion. Open edX releases that still ship the
micro-frontend are cut from there.

.. _OEP-10 ADR 0002: https://docs.openedx.org/projects/openedx-proposals/en/latest/processes/oep-0010/decisions/0002-frontend-stable-branches.html
.. _OEP-10 ADR 0003: https://docs.openedx.org/projects/openedx-proposals/en/latest/processes/oep-0010/decisions/0003-frontend-release-strategy.html
.. _legacy-mfe: https://github.com/openedx/frontend-app-communications/tree/legacy-mfe

Getting Started
***************

Prerequisites
=============

`Tutor`_ is recommended as the development environment for your new frontend
app.  You can refer to the `relevant tutor-mfe documentation`_ to get started
using it.

.. _Tutor: https://github.com/overhangio/tutor

.. _relevant tutor-mfe documentation: https://github.com/overhangio/tutor-mfe?tab=readme-ov-file#mfe-development


Cloning and Startup
===================

1. Clone your new repo:

.. code-block:: bash

   git clone https://github.com/openedx/frontend-app-communications.git

2. Use the version of Node specified in the ``.nvmrc`` file.

   The current version of the frontend-base build scripts supports the version of Node found in ``.nvmrc``.
   Using other major versions of node *may* work, but this is unsupported.  For
   convenience, this repository includes a ``.nvmrc`` file to help in setting the
   correct node version via `nvm <https://github.com/nvm-sh/nvm>`_.

3. Install npm dependencies:

.. code-block:: bash

   cd frontend-app-communications && npm install

4. Update the application port to use for local development:

   The default port is 1984. If this does not work for you, update
   ``PORT=1984`` in the ``dev`` script of ``package.json``.

5. Start the dev server:

   .. code-block:: bash

      npm run dev

   The app will be running at
   ``http://apps.local.openedx.io:1984/communications/courses/<course-id>/bulk_email``,
   or whatever port you set up.

Configuration
=============

This frontend app is built on `frontend-base`_ and is configured through the
site config rather than ``.env`` files.  For local development, the site config
lives in ``site.config.dev.tsx``.

App-specific settings are passed in the ``config`` of the app entry and read at
runtime with ``getAppConfig(appId)``:

.. code-block:: tsx

   apps: [
     shellApp,
     headerApp,
     footerApp,
     {
       ...communicationsApp,
       config: {
         ...communicationsApp.config,
         SCHEDULE_EMAIL_SECTION: true,
       },
     },
   ],

.. _frontend-base: https://github.com/openedx/frontend-base

Developing against a local frontend-base
========================================

This frontend app supports `npm workspaces <https://docs.npmjs.com/cli/using-npm/workspaces>`_
so you can develop against a local ``frontend-base`` checkout and see changes
reflected automatically.  See the ``dev:packages`` script in ``package.json``
and the workspace-related targets in the ``Makefile``.

Running Tests
=============

Tests use `jest` and `react-testing-library`. To run all the tests for this repo:

.. code-block:: bash

   npm test

Production Build
================

This frontend app is published as a library to be consumed by a frontend-base
site.  The build is created in ``dist/`` with ``npm run build``.

Internationalization
====================

Please refer to the `frontend-base i18n howto`_ for documentation on
internationalization.

.. _frontend-base i18n howto: https://github.com/openedx/frontend-base/blob/main/docs/how_tos/i18n.rst

Getting Help
************

If you're having trouble, we have discussion forums at
https://discuss.openedx.org where you can connect with others in the community.

Our real-time conversations are on Slack. You can request a `Slack
invitation`_, then join our `community Slack workspace`_.  Because this is a
frontend repository, the best place to discuss it would be in the `#wg-frontend
channel`_.

For anything non-trivial, the best path is to open an issue in this repository
with as many details about the issue you are facing as you can provide.

https://github.com/openedx/frontend-app-communications/issues

For more information about these options, see the `Getting Help`_ page.

.. _Slack invitation: https://openedx.org/slack
.. _community Slack workspace: https://openedx.slack.com/
.. _#wg-frontend channel: https://openedx.slack.com/archives/C04BM6YC7A6
.. _Getting Help: https://openedx.org/community/connect

License
*******

The code in this repository is licensed under the AGPLv3 unless otherwise
noted.

Please see `LICENSE <LICENSE>`_ for details.

Contributing
************

Contributions are very welcome.  Please read `How To Contribute`_ for details.

.. _How To Contribute: https://openedx.org/r/how-to-contribute

This project is currently accepting all types of contributions, bug fixes,
security fixes, maintenance work, or new features.  However, please make sure
to have a discussion about your new feature idea with the maintainers prior to
beginning development to maximize the chances of your change being accepted.
You can start a conversation by creating a new issue on this repo summarizing
your idea.

The Open edX Code of Conduct
****************************

All community members are expected to follow the `Open edX Code of Conduct`_.

.. _Open edX Code of Conduct: https://openedx.org/code-of-conduct/

People
******

The assigned maintainers for this component and other project details may be
found in `Backstage`_. Backstage pulls this data from the ``catalog-info.yaml``
file in this repo.

.. _Backstage: https://open-edx-backstage.herokuapp.com/catalog/default/component/frontend-app-communications

Reporting Security Issues
*************************

Please do not report security issues in public, and email security@openedx.org instead.

.. |license-badge| image:: https://img.shields.io/github/license/openedx/frontend-app-communications.svg
    :target: https://github.com/openedx/frontend-app-communications/blob/master/LICENSE
    :alt: License

.. |status-badge| image:: https://img.shields.io/badge/Status-Maintained-brightgreen

.. |ci-badge| image:: https://github.com/openedx/frontend-app-communications/actions/workflows/ci.yml/badge.svg
    :target: https://github.com/openedx/frontend-app-communications/actions/workflows/ci.yml
    :alt: Continuous Integration

.. |codecov-badge| image:: https://codecov.io/github/openedx/frontend-app-communications/coverage.svg?branch=master
    :target: https://codecov.io/github/openedx/frontend-app-communications?branch=master
    :alt: Codecov
