Setup folders in the results
============================

The setup folders listed in the LIMS setup (Analysis Services, Sample Types,
...) are not indexed in any of the SENAITE catalogs, only in the
`portal_catalog`. The search looks them up there, matches them against the
term without waking any object, and mixes them into the results of an
unscoped search, labeled "Setup Folders".

Running this test from the buildout directory::

    bin/test -m senaite.app.spotlight -t FolderResults

Test Setup
----------

Needed imports:

    >>> from bika.lims import api
    >>> from plone.app.testing import setRoles
    >>> from plone.app.testing import TEST_USER_ID
    >>> from senaite.app.spotlight.adapters import SETUP_FOLDERS
    >>> from senaite.app.spotlight.adapters import get_brain_info
    >>> from senaite.app.spotlight.adapters import search_setup_folders

    >>> portal = self.portal
    >>> setRoles(portal, TEST_USER_ID, ["LabManager", "Manager"])

    >>> def found(term):
    ...     return [brain.getPath() for brain in search_setup_folders(term)]


Matching folders
----------------

The folders of both setup objects are matched by title and id:

    >>> "/plone/bika_setup/bika_analysisservices" in found("analysis serv")
    True

    >>> "/plone/setup/sampletypes" in found("sample types")
    True

Folders that do not match are left out:

    >>> "/plone/setup/sampletypes" in found("analysis serv")
    False

Only the folders inside the setup objects are searched, not other top level
folders of the portal:

    >>> found("clients")
    []


Result items
------------

A folder renders as a regular result item of the "Setup Folders" pseudo
catalog:

    >>> brain = [b for b in search_setup_folders("analysis serv")
    ...          if b.getPath() == "/plone/bika_setup/bika_analysisservices"][0]
    >>> info = get_brain_info(brain, SETUP_FOLDERS)
    >>> info["url"] == api.get_url(portal.bika_setup.bika_analysisservices)
    True
    >>> info["catalog"], info["catalog_label"]
    (u'setup_folders', u'Setup Folders')


Permissions
-----------

The catalog search is restricted, so folders the user cannot view are left
out, e.g. for an anonymous user:

    >>> from plone.app.testing import logout
    >>> logout()
    >>> "/plone/bika_setup/bika_analysisservices" in found("analysis serv")
    False
