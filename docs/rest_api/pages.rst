.. vale off

Pages
#####

.. vale on

Use this endpoint to manipulate and obtain details on Mautic's Landing Pages.

.. vale off

Permissions
***********

.. vale on

The Landing Pages API uses the ``page:pages`` permission set. The ``own`` levels apply to Landing Pages that the User created, and the ``other`` levels apply to Landing Pages that other Users created. Each endpoint requires the permissions listed in its section.

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Permission
     - Description
   * - ``page:pages:viewown``
     - View your own Landing Pages
   * - ``page:pages:viewother``
     - View Landing Pages that other Users created
   * - ``page:pages:create``
     - Create new Landing Pages
   * - ``page:pages:editown``
     - Edit your own Landing Pages
   * - ``page:pages:editother``
     - Edit Landing Pages that other Users created
   * - ``page:pages:deleteown``
     - Delete your own Landing Pages
   * - ``page:pages:deleteother``
     - Delete Landing Pages that other Users created
   * - ``page:pages:publishown``
     - Set the availability and the activation dates of your own Landing Pages
   * - ``page:pages:publishother``
     - Set the availability and the activation dates of Landing Pages that other Users created
   * - ``page:pages:full``
     - Full access to all Landing Page operations

Using the Mautic API library
****************************

.. vale off

You can interact with this API using the :xref:`Mautic API Library` as below, or the various HTTP endpoints described in this document.

.. vale on

.. code-block:: php

   <?php
   use Mautic\MauticApi;
   use Mautic\Auth\ApiAuth;

   // ...
   $initAuth = new ApiAuth();
   $auth     = $initAuth->newAuth($settings);
   $apiUrl   = "https://example.com";
   $api      = new MauticApi();
   $pageApi  = $api->newApi("pages", $auth, $apiUrl);

.. vale off

Get Landing Page
****************

.. vale on

Retrieves an individual Landing Page.

.. code-block:: php

   <?php

   //...
   $page = $pageApi->get($id);

.. vale off

HTTP request
============

.. vale on

``GET /pages/ID``

**Required permission:** ``page:pages:viewown`` for a Landing Page you created, or ``page:pages:viewother`` for a Landing Page that another User created.

.. _get Landing Page response:

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Landing Page.
* Returns ``404 Not Found`` when the Landing Page ID doesn't exist.

.. code-block:: json

   {
       "page": {
           "isPublished": true,
           "dateAdded": "2026-03-02T09:15:21+00:00",
           "dateModified": "2026-03-04T14:02:47+00:00",
           "createdBy": 1,
           "createdByUser": "Admin Mautic",
           "modifiedBy": 1,
           "modifiedByUser": "Admin Mautic",
           "id": 3,
           "title": "Spring webinar registration",
           "alias": "spring-webinar-registration",
           "category": {
               "createdByUser": "Admin Mautic",
               "modifiedByUser": null,
               "id": 2,
               "title": "Events",
               "alias": "events",
               "description": null,
               "color": null,
               "bundle": "page"
           },
           "language": "en",
           "publishUp": null,
           "publishDown": null,
           "hits": 42,
           "uniqueHits": 37,
           "variantHits": 0,
           "revision": 3,
           "metaDescription": "Register for the spring product webinar.",
           "redirectType": null,
           "redirectUrl": null,
           "isPreferenceCenter": false,
           "noIndex": false,
           "variantSettings": [],
           "variantStartDate": null,
           "variantParent": null,
           "variantChildren": [],
           "translationParent": null,
           "translationChildren": [],
           "template": "blank",
           "customHtml": "<!DOCTYPE html><html><head><title>Spring webinar registration</title></head><body><h1>Spring webinar</h1></body></html>",
           "projects": []
       }
   }

.. _get Landing Page properties:

.. vale off

Landing Page properties
-----------------------

.. vale on

.. vale off

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``isPublished``
     - boolean
     - Landing Page availability status
   * - ``dateAdded``
     - datetime
     - Landing Page record creation date and time
   * - ``dateModified``
     - datetime
     - Landing Page record last modification date and time
   * - ``createdBy``
     - integer
     - ID of the User who created the Landing Page
   * - ``createdByUser``
     - string
     - Name of the User who created the Landing Page
   * - ``modifiedBy``
     - integer
     - ID of the User who last modified the Landing Page
   * - ``modifiedByUser``
     - string
     - Name of the User who last modified the Landing Page
   * - ``id``
     - integer
     - ID of the Landing Page
   * - ``title``
     - string
     - Title of the Landing Page
   * - ``alias``
     - string
     - Alias that Mautic uses to build the Landing Page URL
   * - ``category``
     - object/null
     - The Category assigned to the Landing Page. ``null`` when the Landing Page has no Category
   * - ``language``
     - string
     - Language code of the Landing Page, such as ``en`` or ``fr``
   * - ``publishUp``
     - datetime/null
     - Activation date and time for the Landing Page
   * - ``publishDown``
     - datetime/null
     - Deactivation date and time for the Landing Page
   * - ``hits``
     - integer
     - **Read-only.** Total number of visits to the Landing Page
   * - ``uniqueHits``
     - integer
     - **Read-only.** Number of unique visits to the Landing Page
   * - ``variantHits``
     - integer
     - **Read-only.** Number of visits since ``variantStartDate``
   * - ``revision``
     - integer
     - **Read-only.** Revision number of the Landing Page. Each edit increases it by one
   * - ``metaDescription``
     - string/null
     - Meta description for the ``<head>`` of the Landing Page
   * - ``redirectType``
     - string/null
     - HTTP status code that Mautic uses to redirect visitors when the Landing Page is unavailable - ``301``, ``302``, ``303``, ``307``, or ``308``. ``null`` when the Landing Page has no redirect
   * - ``redirectUrl``
     - string/null
     - URL that Mautic redirects visitors to when ``redirectType`` is set
   * - ``isPreferenceCenter``
     - boolean/null
     - Preference center status - ``true`` if the Landing Page is a preference center page that Emails can link to for managing Contact preferences
   * - ``noIndex``
     - boolean/null
     - Search indexing status - ``true`` adds a ``noindex`` robots meta tag to the Landing Page
   * - ``variantSettings``
     - object/array
     - A/B test settings of the Landing Page, such as ``weight`` - the percentage of traffic the variant receives - and ``winnerCriteria``, such as ``page.dwelltime``. An empty array ``[]`` when the Landing Page has no A/B test settings
   * - ``variantStartDate``
     - datetime/null
     - **Read-only.** Date and time when the A/B test started
   * - ``variantParent``
     - object/null
     - The parent Landing Page when this Landing Page is an A/B test variant
   * - ``variantChildren``
     - array
     - **Read-only.** A/B test variants of this Landing Page
   * - ``translationParent``
     - object/null
     - The parent Landing Page when this Landing Page is a translation
   * - ``translationChildren``
     - array
     - **Read-only.** Translations of this Landing Page
   * - ``template``
     - string/null
     - Theme that the Landing Page uses, such as ``blank``
   * - ``customHtml``
     - string/null
     - HTML content of the Landing Page
   * - ``projects``
     - array
     - Projects assigned to the Landing Page. Each Project contains its ``id`` and ``name``

.. vale on

.. vale off

List Landing Pages
******************

.. vale on

Retrieves a list of Landing Pages. The list contains only top-level Landing Pages, so it doesn't include A/B test variants or translations. To get those, use the ``variantChildren`` and ``translationChildren`` properties of their parent Landing Page.

.. code-block:: php

   <?php

   //...
   $pages = $pageApi->getList($searchFilter, $start, $limit, $orderBy, $orderByDir, $publishedOnly, $minimal);

.. vale off

HTTP request
============

.. vale on

``GET /pages``

**Required permission:** ``page:pages:viewown`` or ``page:pages:viewother``. With only ``page:pages:viewown``, the list contains only the Landing Pages you created.

Query parameters
----------------

.. list-table::
   :widths: 20 20 60
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``search``
     - string
     - String or search command to filter Landing Pages, such as ``is:published`` or ``lang:en``. A plain string matches the title and alias
   * - ``start``
     - integer
     - Starting row for the returned Landing Pages - defaults to 0
   * - ``limit``
     - integer
     - Maximum number of Landing Pages to return - defaults to the list limit set in Mautic's Configuration
   * - ``orderBy``
     - string
     - Property to sort by, such as ``title`` or ``dateAdded``. Defaults to ``title``
   * - ``orderByDir``
     - string
     - Order direction - ``asc`` or ``desc``. Defaults to ``asc``
   * - ``published``
     - boolean
     - Returns only Landing Pages whose ``isPublished`` value is ``true``
   * - ``minimal``
     - boolean
     - Returns only the ``id``, ``title``, ``alias``, ``category``, availability, date, and User properties of each Landing Page

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Landing Pages list.

.. code-block:: json

   {
       "total": 1,
       "pages": [
           {
               "isPublished": true,
               "dateAdded": "2026-03-02T09:15:21+00:00",
               "dateModified": "2026-03-04T14:02:47+00:00",
               "createdBy": 1,
               "createdByUser": "Admin Mautic",
               "modifiedBy": 1,
               "modifiedByUser": "Admin Mautic",
               "id": 3,
               "title": "Spring webinar registration",
               "alias": "spring-webinar-registration",
               "category": {
                   "createdByUser": "Admin Mautic",
                   "modifiedByUser": null,
                   "id": 2,
                   "title": "Events",
                   "alias": "events",
                   "description": null,
                   "color": null,
                   "bundle": "page"
               },
               "language": "en",
               "publishUp": null,
               "publishDown": null,
               "hits": 42,
               "uniqueHits": 37,
               "variantHits": 0,
               "revision": 3,
               "metaDescription": "Register for the spring product webinar.",
               "redirectType": null,
               "redirectUrl": null,
               "isPreferenceCenter": false,
               "noIndex": false,
               "variantSettings": [],
               "variantStartDate": null,
               "variantParent": null,
               "variantChildren": [],
               "translationParent": null,
               "translationChildren": [],
               "template": "blank",
               "customHtml": "<!DOCTYPE html><html><head><title>Spring webinar registration</title></head><body><h1>Spring webinar</h1></body></html>",
               "projects": []
           }
       ]
   }

Properties
----------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``total``
     - integer
     - Total count of Landing Pages
   * - ``pages``
     - array
     - List of Landing Pages

For the other properties, refer to :ref:`Landing Page properties <get Landing Page properties>`.

.. vale off

Create Landing Page
*******************

.. vale on

Creates a new Landing Page.

.. code-block:: php

   <?php

   $data = [
       'title'           => 'Spring webinar registration', // Required
       'language'        => 'en',
       'template'        => 'blank',
       'customHtml'      => '<!DOCTYPE html><html><head><title>Spring webinar registration</title></head><body><h1>Spring webinar</h1></body></html>',
       'metaDescription' => 'Register for the spring product webinar.',
       'category'        => 2,
       'isPublished'     => true,
   ];

   $page = $pageApi->create($data);

.. vale off

HTTP request
============

.. vale on

``POST /pages/new``

**Required permission:** ``page:pages:create``. To set ``isPublished``, ``publishUp``, or ``publishDown``, the request also requires ``page:pages:publishown`` or ``page:pages:publishother``. Without either, Mautic creates the Landing Page as unavailable and ignores the activation dates.

.. _create Landing Page POST parameters:

POST parameters
---------------

.. vale off

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``title``
     - string
     - **Required.**

       Title of the Landing Page
   * - ``alias``
     - string
     - Alias that Mautic uses to build the Landing Page URL. When you leave it out, Mautic generates the alias from the title. Mautic adds a number to the end of the alias when another Landing Page already uses it
   * - ``language``
     - string
     - Language code of the Landing Page, such as ``en`` or ``fr``. Defaults to ``en``
   * - ``template``
     - string
     - Name of the Theme that the Landing Page uses, such as ``blank``
   * - ``customHtml``
     - string
     - HTML content of the Landing Page
   * - ``category``
     - integer
     - ID of the Category to assign to the Landing Page
   * - ``projects``
     - array
     - IDs of the Projects to assign to the Landing Page. Requires the ``project:project:associate`` permission - without it, Mautic ignores this parameter
   * - ``isPublished``
     - boolean
     - Landing Page availability status. Defaults to ``true``
   * - ``publishUp``
     - datetime
     - Activation date and time for the Landing Page
   * - ``publishDown``
     - datetime
     - Deactivation date and time for the Landing Page
   * - ``metaDescription``
     - string
     - Meta description for the ``<head>`` of the Landing Page
   * - ``headScript``
     - string
     - Script to add inside the ``<head>`` of the Landing Page, enclosed in ``<script>`` tags. The API doesn't return this value
   * - ``footerScript``
     - string
     - Script to add before the end of the ``<body>`` of the Landing Page, enclosed in ``<script>`` tags. The API doesn't return this value
   * - ``redirectType``
     - integer
     - HTTP status code that Mautic uses to redirect visitors when the Landing Page is unavailable - ``301``, ``302``, ``303``, ``307``, or ``308``
   * - ``redirectUrl``
     - string
     - URL to redirect visitors to. Required when you set ``redirectType``, and must be a valid URL
   * - ``isPreferenceCenter``
     - boolean
     - Preference center status - set to ``true`` to make the Landing Page a preference center page that Emails can link to for managing Contact preferences
   * - ``noIndex``
     - boolean
     - Search indexing status - set to ``true`` to add a ``noindex`` robots meta tag to the Landing Page
   * - ``translationParent``
     - integer
     - ID of the parent Landing Page when this Landing Page is a translation
   * - ``variantParent``
     - integer
     - ID of the parent Landing Page when this Landing Page is an A/B test variant
   * - ``variantSettings``
     - object
     - A/B test settings for a variant. Applies only when ``variantParent`` is set, and requires both of these keys:

       * ``weight``: percentage of traffic the variant receives. The weights of all variants in the test can't add up to more than 100
       * ``winnerCriteria``: how Mautic chooses the winning variant, such as ``page.dwelltime`` or ``page.bouncerate``

.. vale on

Response
========

* Returns ``201 Created`` when the request successfully creates a Landing Page.

The response is a JSON object similar to :ref:`Get Landing Page <get Landing Page response>`.

Properties
----------

Refer to :ref:`Landing Page properties <get Landing Page properties>`.

.. vale off

Create batch Landing Pages
**************************

.. vale on

Creates multiple Landing Pages in a single request.

.. code-block:: php

   <?php

   $data = [
       [
           'title'    => 'Spring webinar registration',
           'language' => 'en',
       ],
       [
           'title'    => 'Inscription au webinaire de printemps',
           'language' => 'fr',
       ],
   ];

   $pages = $pageApi->createBatch($data);

.. vale off

HTTP request
============

.. vale on

``POST /pages/batch/new``

**Required permission:** ``page:pages:create``. To set ``isPublished``, ``publishUp``, or ``publishDown``, the request also requires ``page:pages:publishown`` or ``page:pages:publishother``.

POST parameters
---------------

Pass an array of Landing Page objects. Each Landing Page object accepts the same parameters as those described in :ref:`Create Landing Page <create Landing Page POST parameters>`.

Response
========

* Returns ``201 Created`` when the request completes. The ``statusCodes`` array holds the result for each Landing Page, in the order of the request.
* Each status code is ``201`` for a created Landing Page, or the error code for a Landing Page that Mautic couldn't create.

The response contains a ``pages`` array of Landing Page objects similar to :ref:`Get Landing Page <get Landing Page response>` and a ``statusCodes`` array. When any Landing Page in the batch fails, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Landing Page properties <get Landing Page properties>`.

.. vale off

.. _edit Landing Page:

Edit Landing Page
*****************

.. vale on

Edits a Landing Page. Each edit increases the ``revision`` of the Landing Page by one.

This operation supports ``PUT`` or ``PATCH`` depending on the desired behavior:

* ``PUT``: **full replacement**. The request creates a new Landing Page if the ID is missing. The new Landing Page gets the next available ID, not the ID in the URL. If the ID exists, the request clears all existing data and replaces it with the provided values. Fields you leave out of the request reset - for example, ``metaDescription`` becomes ``null``.
* ``PATCH``: **partial update**. The request only updates field values based on the request data. The request fails when the Landing Page ID doesn't exist.

.. code-block:: php

   <?php

   $id   = 3;
   $data = [
       'title'           => 'Spring webinar registration',
       'language'        => 'en',
       'metaDescription' => 'Register for the spring product webinar on April 15.',
   ];

   // Create a new Landing Page if ID 3 isn't found
   $createIfNotFound = true;

   $page = $pageApi->edit($id, $data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /pages/ID/edit``: updates an existing Landing Page or creates a new one when the ID doesn't exist.
* ``PATCH /pages/ID/edit``: updates an existing Landing Page. The request fails when the ID doesn't exist.

**Required permission:** ``page:pages:editown`` for a Landing Page you created, or ``page:pages:editother`` for a Landing Page that another User created. When ``PUT`` creates a new Landing Page, the request also requires ``page:pages:create``. To change ``isPublished``, ``publishUp``, or ``publishDown``, the request also requires ``page:pages:publishown`` for a Landing Page you created, or ``page:pages:publishother`` for a Landing Page that another User created. Without it, Mautic ignores those parameters.

POST parameters
---------------

Accepts the same parameters as those described in :ref:`Create Landing Page <create Landing Page POST parameters>`. All parameters are optional for ``PATCH``. A ``PUT`` request that updates an existing Landing Page must include ``title`` and ``language``, and ``variantSettings`` when the Landing Page is an A/B test variant.

.. note::

   When an edit changes a Landing Page that's part of an A/B test, Mautic restarts the test. It resets ``variantHits`` to ``0`` and sets ``variantStartDate`` to the current date and time for every Landing Page in the test.

Response
========

* ``PUT``: returns ``200 OK`` when the request successfully updates the Landing Page or ``201 Created`` when the request creates a Landing Page.
* ``PATCH``: returns ``200 OK`` when the request successfully updates the Landing Page or ``404 Not Found`` error when the Landing Page ID doesn't exist.

The response is a JSON object similar to :ref:`Get Landing Page <get Landing Page response>`.

Properties
----------

Refer to :ref:`Landing Page properties <get Landing Page properties>`.

.. vale off

Edit batch Landing Pages
************************

.. vale on

Edits multiple Landing Pages in a single request. Like :ref:`Edit Landing Page <edit Landing Page>`, this operation supports ``PUT`` or ``PATCH``.

.. code-block:: php

   <?php

   $data = [
       [
           'id'              => 3,
           'metaDescription' => 'Register for the spring product webinar on April 15.',
       ],
       [
           'id'      => 4,
           'noIndex' => true,
       ],
   ];

   // Set to true to create new Landing Pages for IDs that aren't found
   $createIfNotFound = false;

   $pages = $pageApi->editBatch($data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /pages/batch/edit``: updates existing Landing Pages or creates new ones when an ID doesn't exist.
* ``PATCH /pages/batch/edit``: updates existing Landing Pages. The request fails for each ID that doesn't exist.

**Required permission:** ``page:pages:editown`` or ``page:pages:editother``, depending on who created each Landing Page. When ``PUT`` creates a new Landing Page, the request also requires ``page:pages:create``.

POST parameters
---------------

Pass an array of Landing Page objects. Each Landing Page object requires an ``id`` and accepts the same parameters as those described in :ref:`Edit Landing Page <edit Landing Page>`, including the ``PUT`` requirements for ``title`` and ``language``.

Response
========

* Returns ``200 OK`` when the request completes. The ``statusCodes`` array holds the result for each Landing Page, in the order of the request.
* Each status code is ``200`` for an updated Landing Page, ``201`` for a Landing Page that ``PUT`` created, or ``404`` for an ID that ``PATCH`` didn't find.

The response contains a ``pages`` array of Landing Page objects similar to :ref:`Get Landing Page <get Landing Page response>` and a ``statusCodes`` array. When any Landing Page in the batch fails, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Landing Page properties <get Landing Page properties>`.

.. vale off

Delete Landing Page
*******************

.. vale on

Deletes a Landing Page. When you delete an available A/B test variant, Mautic restarts the test for the remaining Landing Pages in it.

.. code-block:: php

   <?php

   $page = $pageApi->delete($id);

.. vale off

HTTP request
============

.. vale on

``DELETE /pages/ID/delete``

**Required permission:** ``page:pages:deleteown`` for a Landing Page you created, or ``page:pages:deleteother`` for a Landing Page that another User created.

Response
========

* Returns ``200 OK`` when the request successfully deletes the Landing Page.
* Returns ``404 Not Found`` when the Landing Page ID doesn't exist.

The response is a JSON object containing the data of the deleted Landing Page, similar to :ref:`Get Landing Page <get Landing Page response>`. The ``id`` in the response is ``null`` because the Landing Page no longer exists.

Properties
----------

Refer to :ref:`Landing Page properties <get Landing Page properties>`.

.. vale off

Delete batch Landing Pages
**************************

.. vale on

Deletes multiple Landing Pages in a single request.

.. code-block:: php

   <?php

   $ids   = [3, 4];
   $pages = $pageApi->deleteBatch($ids);

.. vale off

HTTP request
============

.. vale on

``DELETE /pages/batch/delete?ids=3,4``

**Required permission:** ``page:pages:deleteown`` or ``page:pages:deleteother``, depending on who created each Landing Page.

Query parameters
----------------

.. list-table::
   :widths: 20 20 60
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``ids``
     - string
     - **Required.**

       Comma-separated list of the IDs of the Landing Pages to delete

Response
========

* Returns ``200 OK`` when the request completes.

The response contains a ``pages`` array with the data of the deleted Landing Pages, similar to :ref:`Get Landing Page <get Landing Page response>`. When the request can't delete a Landing Page, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Landing Page properties <get Landing Page properties>`.
