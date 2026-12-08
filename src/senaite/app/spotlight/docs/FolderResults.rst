Top level folders in the results
================================

The top level folders (Clients, Worksheets, the setup folders like Analysis
Services or Sample Types) are not indexed in any of the SENAITE catalogs.
The search matches them directly against the term and mixes them into the
results of an unscoped search, labeled "Folders".

Running this test from the buildout directory::

    bin/test -m senaite.app.spotlight -t FolderResults

Test Setup
----------

Needed imports:

    >>> from bika.lims import api
    >>> from plone.app.testing import setRoles
    >>> from plone.app.testing import TEST_USER_ID
    >>> from senaite.app.spotlight.adapters import FOLDERS
    >>> from senaite.app.spotlight.adapters import get_brain_info
    >>> from senaite.app.spotlight.adapters import search_folders

    >>> portal = self.portal
    >>> setRoles(portal, TEST_USER_ID, ["LabManager", "Manager"])

    >>> def found(term):
    ...     return [api.get_path(folder) for folder in search_folders(term)]


Matching folders
----------------

The folders are matched by title and id:

    >>> "/plone/clients" in found("clients")
    True

    >>> "/plone/bika_setup/bika_analysisservices" in found("analysis serv")
    True

    >>> "/plone/setup/sampletypes" in found("sample types")
    True

Folders that do not match are left out:

    >>> "/plone/clients" in found("sample types")
    False


Result items
------------

A folder renders as a regular result item of the "Folders" pseudo catalog:

    >>> folder = portal.bika_setup.bika_analysisservices
    >>> info = get_brain_info(folder, FOLDERS)
    >>> info["url"] == api.get_url(folder)
    True
    >>> info["catalog"], info["catalog_label"]
    (u'folders', u'Folders')
    >>> info["secondary_id"]
    ''


Permissions
-----------

Folders the user cannot view are left out, e.g. for an anonymous user:

    >>> from plone.app.testing import logout
    >>> logout()
    >>> "/plone/bika_setup/bika_analysisservices" in found("analysis serv")
    False
