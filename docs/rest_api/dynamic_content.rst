.. vale off

Dynamic Content
###############

.. vale on

Use this endpoint to manipulate and obtain details on Mautic's Dynamic Content.

.. vale off

Permissions
***********

.. vale on

The Dynamic Content API uses the ``dynamiccontent:dynamiccontents`` permission set. Each endpoint requires the permission listed in its section.

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Permission
     - Description
   * - ``dynamiccontent:dynamiccontents:viewown``
     - View Dynamic Content that you created
   * - ``dynamiccontent:dynamiccontents:viewother``
     - View Dynamic Content that other Users created
   * - ``dynamiccontent:dynamiccontents:create``
     - Create new Dynamic Content
   * - ``dynamiccontent:dynamiccontents:editown``
     - Edit Dynamic Content that you created
   * - ``dynamiccontent:dynamiccontents:editother``
     - Edit Dynamic Content that other Users created
   * - ``dynamiccontent:dynamiccontents:deleteown``
     - Delete Dynamic Content that you created
   * - ``dynamiccontent:dynamiccontents:deleteother``
     - Delete Dynamic Content that other Users created
   * - ``dynamiccontent:dynamiccontents:publishown``
     - Set the publication status and dates of Dynamic Content that you created
   * - ``dynamiccontent:dynamiccontents:publishother``
     - Set the publication status and dates of Dynamic Content that other Users created
   * - ``dynamiccontent:dynamiccontents:full``
     - Full access to all Dynamic Content operations

The ``publishown`` and ``publishother`` permissions control the ``isPublished``, ``publishUp``, and ``publishDown`` values in a request:

* Without ``publishown``, a create request sets ``isPublished`` to ``false`` for the new Dynamic Content item and ignores ``publishUp`` and ``publishDown``.
* Without ``publishown`` for Dynamic Content that you created, or ``publishother`` for Dynamic Content that other Users created, an edit request ignores all three values.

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
   $initAuth          = new ApiAuth();
   $auth              = $initAuth->newAuth($settings);
   $apiUrl            = "https://example.com";
   $api               = new MauticApi();
   $dynamicContentApi = $api->newApi("dynamicContents", $auth, $apiUrl);

.. vale off

Get Dynamic Content
*******************

.. vale on

Retrieves an individual Dynamic Content item.

.. code-block:: php

   <?php

   //...
   $dynamicContent = $dynamicContentApi->get($id);

.. vale off

HTTP request
============

.. vale on

``GET /dynamiccontents/ID``

**Required permission:** ``dynamiccontent:dynamiccontents:viewown`` for Dynamic Content that you created, or ``dynamiccontent:dynamiccontents:viewother`` for Dynamic Content that other Users created.

.. _get Dynamic Content response:

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Dynamic Content.
* Returns ``404 Not Found`` when the Dynamic Content ID doesn't exist.

.. code-block:: json

   {
       "dynamicContent": {
           "id": 3,
           "name": "Homepage banner - Germany",
           "category": {
               "id": 2,
               "title": "Website",
               "alias": "website",
               "description": null,
               "color": null,
               "bundle": "dynamicContent"
           },
           "type": "html",
           "publishUp": null,
           "publishDown": null,
           "sentCount": 0,
           "variantParent": null,
           "variantChildren": [],
           "content": "<p>Free shipping on all orders to Germany.</p>",
           "utmTags": {
               "utmSource": "website",
               "utmMedium": "banner",
               "utmCampaign": "spring-sale",
               "utmContent": null
           },
           "filters": [
               {
                   "glue": "and",
                   "field": "country",
                   "object": "lead",
                   "type": "country",
                   "operator": "=",
                   "filter": "Germany",
                   "display": null
               }
           ],
           "isCampaignBased": false,
           "slotName": "homepage-banner",
           "projects": []
       }
   }

.. _get Dynamic Content properties:

.. vale off

Dynamic Content properties
--------------------------

.. vale on

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``id``
     - integer
     - **Read-only.** ID of the Dynamic Content
   * - ``name``
     - string
     - Name of the Dynamic Content
   * - ``category``
     - object/null
     - The Category assigned to the Dynamic Content. ``null`` when the Dynamic Content has no Category
   * - ``type``
     - string
     - Content type - ``html`` or ``text``
   * - ``publishUp``
     - datetime/null
     - Activation date and time for the Dynamic Content
   * - ``publishDown``
     - datetime/null
     - Deactivation date and time for the Dynamic Content
   * - ``sentCount``
     - integer
     - **Read-only.** Number of times Mautic sent the Dynamic Content to Contacts
   * - ``variantParent``
     - object/null
     - **Read-only.** The parent Dynamic Content when this item is a variant. ``null`` for an item that isn't a variant
   * - ``variantChildren``
     - array
     - **Read-only.** List of the variants of this Dynamic Content
   * - ``content``
     - string/null
     - The content that Mautic returns for the slot. It can't contain another Dynamic Content token, such as ``{dwc=homepage-banner}``
   * - ``utmTags``
     - object/array
     - UTM tags for the Dynamic Content, with the ``utmSource``, ``utmMedium``, ``utmCampaign``, and ``utmContent`` keys. An empty array ``[]`` when the Dynamic Content has no UTM tags
   * - ``filters``
     - array
     - Contact filters that decide which Contacts see the content when ``isCampaignBased`` is ``false``. Each filter has the ``glue``, ``field``, ``object``, ``type``, ``operator``, and ``filter`` keys
   * - ``isCampaignBased``
     - boolean
     - Campaign-based status - ``true`` when a Campaign decides which Contacts see the content, ``false`` when the ``filters`` decide
   * - ``slotName``
     - string/null
     - Name of the slot that requests the content. An empty string when ``isCampaignBased`` is ``true``
   * - ``projects``
     - array
     - Projects assigned to the Dynamic Content, each with its ``id`` and ``name``

.. vale off

List Dynamic Content
********************

.. vale on

Retrieves a list of Dynamic Content items.

.. code-block:: php

   <?php

   //...
   $dynamicContents = $dynamicContentApi->getList($searchFilter, $start, $limit, $orderBy, $orderByDir, $publishedOnly, $minimal);

.. vale off

HTTP request
============

.. vale on

``GET /dynamiccontents``

**Required permission:** ``dynamiccontent:dynamiccontents:viewown``. Without ``dynamiccontent:dynamiccontents:viewother``, the list contains only the Dynamic Content that you created.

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
     - String or search command to filter Dynamic Content, such as ``is:published``, ``category:website``, or ``lang:de``
   * - ``start``
     - integer
     - Starting row for the returned Dynamic Content - defaults to 0
   * - ``limit``
     - integer
     - Maximum number of Dynamic Content items to return - defaults to the list limit set in Mautic's Configuration
   * - ``orderBy``
     - string
     - Column to sort by, such as ``id`` or ``name``
   * - ``orderByDir``
     - string
     - Order direction - ``asc`` or ``desc``
   * - ``published``
     - boolean
     - Returns only Dynamic Content whose ``isPublished`` value is ``true``
   * - ``minimal``
     - boolean
     - Returns only the ``id``, ``name``, ``category``, and ``type`` properties of each Dynamic Content item

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Dynamic Content list.

.. code-block:: json

   {
       "total": 2,
       "dynamicContents": [
           {
               "id": 3,
               "name": "Homepage banner - Germany",
               "category": {
                   "id": 2,
                   "title": "Website",
                   "alias": "website",
                   "description": null,
                   "color": null,
                   "bundle": "dynamicContent"
               },
               "type": "html",
               "publishUp": null,
               "publishDown": null,
               "sentCount": 0,
               "variantParent": null,
               "variantChildren": [],
               "content": "<p>Free shipping on all orders to Germany.</p>",
               "utmTags": [],
               "filters": [
                   {
                       "glue": "and",
                       "field": "country",
                       "object": "lead",
                       "type": "country",
                       "operator": "=",
                       "filter": "Germany",
                       "display": null
                   }
               ],
               "isCampaignBased": false,
               "slotName": "homepage-banner",
               "projects": []
           },
           {
               "id": 4,
               "name": "Onboarding tip",
               "category": null,
               "type": "text",
               "publishUp": null,
               "publishDown": null,
               "sentCount": 12,
               "variantParent": null,
               "variantChildren": [],
               "content": "Finish setting up your account to get started.",
               "utmTags": [],
               "filters": [],
               "isCampaignBased": true,
               "slotName": "",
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
     - Total count of Dynamic Content items
   * - ``dynamicContents``
     - array
     - List of Dynamic Content items

For the other properties, refer to :ref:`Dynamic Content properties <get Dynamic Content properties>`.

.. vale off

Create Dynamic Content
**********************

.. vale on

Creates a new Dynamic Content item.

.. code-block:: php

   <?php

   $data = [
       'name'            => 'Homepage banner - Germany', // Required
       'type'            => 'html',
       'content'         => '<p>Free shipping on all orders to Germany.</p>',
       'isCampaignBased' => false,
       'slotName'        => 'homepage-banner',
       'filters'         => [
           [
               'glue'     => 'and',
               'field'    => 'country',
               'object'   => 'lead',
               'type'     => 'country',
               'operator' => '=',
               'filter'   => 'Germany',
           ],
       ],
   ];

   $dynamicContent = $dynamicContentApi->create($data);

.. vale off

HTTP request
============

.. vale on

``POST /dynamiccontents/new``

**Required permission:** ``dynamiccontent:dynamiccontents:create``

.. _create Dynamic Content POST parameters:

POST parameters
---------------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``name``
     - string
     - **Required.**

       Name of the Dynamic Content
   * - ``type``
     - string
     - Content type - ``html`` or ``text``. Defaults to ``html``. All Dynamic Content items that aren't Campaign-based and share a ``slotName`` must have the same ``type``
   * - ``content``
     - string
     - The content that Mautic returns for the slot. It can't contain another Dynamic Content token, such as ``{dwc=homepage-banner}``
   * - ``isCampaignBased``
     - boolean
     - Campaign-based status - set to ``false`` to use ``filters`` instead of a Campaign to decide which Contacts see the content. Defaults to ``true``
   * - ``slotName``
     - string
     - Name of the slot that requests the content. Required when ``isCampaignBased`` is ``false``
   * - ``filters``
     - array
     - Contact filters that decide which Contacts see the content. Requires at least one filter when ``isCampaignBased`` is ``false``. Each filter takes the ``glue``, ``field``, ``object``, ``type``, ``operator``, and ``filter`` keys
   * - ``description``
     - string
     - Description of the Dynamic Content. The response doesn't include this property
   * - ``isPublished``
     - boolean
     - Publication status. Defaults to ``true``. The response doesn't include this property
   * - ``publishUp``
     - datetime
     - Activation date and time for the Dynamic Content, in the ``yyyy-MM-dd HH:mm`` format, such as ``2026-12-01 09:00``
   * - ``publishDown``
     - datetime
     - Deactivation date and time for the Dynamic Content, in the ``yyyy-MM-dd HH:mm`` format, such as ``2026-12-31 23:59``
   * - ``category``
     - integer
     - ID of the Category to assign to the Dynamic Content
   * - ``language``
     - string
     - Language code for the Dynamic Content, such as ``en`` or ``de``. The response doesn't include this property
   * - ``translationParent``
     - integer
     - ID of the Dynamic Content that this item translates. The response doesn't include this property
   * - ``utmTags``
     - object
     - UTM tags for the Dynamic Content, with the ``utmSource``, ``utmMedium``, ``utmCampaign``, and ``utmContent`` keys
   * - ``projects``
     - array
     - IDs of the Projects to assign to the Dynamic Content. Requires the ``project:project:associate`` permission

Response
========

* Returns ``201 Created`` when the request successfully creates a Dynamic Content item.
* Returns ``400 Bad Request`` when the request fails validation, such as when ``name`` is missing, or when ``isCampaignBased`` is ``false`` and ``slotName`` or ``filters`` is missing.

The response is a JSON object similar to :ref:`Get Dynamic Content <get Dynamic Content response>`.

Properties
----------

Refer to :ref:`Dynamic Content properties <get Dynamic Content properties>`.

.. vale off

Create batch Dynamic Content
****************************

.. vale on

Creates multiple Dynamic Content items in a single request.

.. code-block:: php

   <?php

   $data = [
       [
           'name'    => 'Onboarding tip',
           'type'    => 'text',
           'content' => 'Finish setting up your account to get started.',
       ],
       [
           'name'    => 'Upgrade offer',
           'content' => '<p>Upgrade today and save 20%.</p>',
       ],
   ];

   $dynamicContents = $dynamicContentApi->createBatch($data);

.. vale off

HTTP request
============

.. vale on

``POST /dynamiccontents/batch/new``

**Required permission:** ``dynamiccontent:dynamiccontents:create``

POST parameters
---------------

Pass an array of Dynamic Content objects. Each object accepts the same parameters as those described in :ref:`Create Dynamic Content <create Dynamic Content POST parameters>`. The request always creates new items and ignores any ``id`` in the objects.

Response
========

* Returns ``201 Created`` when the request completes. The ``statusCodes`` array holds the result for each Dynamic Content item, in the order of the request.
* Each status code is ``201`` for a created item, or the error code for an item that failed.

The response contains a ``dynamicContents`` array of Dynamic Content objects similar to :ref:`Get Dynamic Content <get Dynamic Content response>` and a ``statusCodes`` array. When any item in the batch fails, it also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Dynamic Content properties <get Dynamic Content properties>`.

.. _edit Dynamic Content:

.. vale off

Edit Dynamic Content
********************

.. vale on

Edits a Dynamic Content item.

This operation supports ``PUT`` or ``PATCH`` depending on the desired behavior:

* ``PUT``: **full replacement**. The request creates a new Dynamic Content item if the ID doesn't exist. If the ID exists, the request clears the properties that the request leaves out and sets the provided values.
* ``PATCH``: **partial update**. The request only updates the properties in the request. The request fails when the Dynamic Content ID doesn't exist.

.. code-block:: php

   <?php

   $id   = 3;
   $data = [
       'content' => '<p>Free shipping on all orders to Germany and Austria.</p>',
   ];

   // Set to true to create a new Dynamic Content item if ID 3 isn't found
   $createIfNotFound = false;

   $dynamicContent = $dynamicContentApi->edit($id, $data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /dynamiccontents/ID/edit``: updates an existing Dynamic Content item or creates a new one when the ID doesn't exist.
* ``PATCH /dynamiccontents/ID/edit``: updates an existing Dynamic Content item. The request fails when the ID doesn't exist.

**Required permission:** ``dynamiccontent:dynamiccontents:editown`` for Dynamic Content that you created, or ``dynamiccontent:dynamiccontents:editother`` for Dynamic Content that other Users created. When ``PUT`` creates a new item, the request also requires ``dynamiccontent:dynamiccontents:create``.

POST parameters
---------------

Accepts the same parameters as those described in :ref:`Create Dynamic Content <create Dynamic Content POST parameters>`. All parameters are optional for ``PATCH``.

Response
========

* ``PUT``: returns ``200 OK`` when the request successfully updates the Dynamic Content or ``201 Created`` when the request creates a Dynamic Content item.
* ``PATCH``: returns ``200 OK`` when the request successfully updates the Dynamic Content or ``404 Not Found`` error when the Dynamic Content ID doesn't exist.

The response is a JSON object similar to :ref:`Get Dynamic Content <get Dynamic Content response>`.

Properties
----------

Refer to :ref:`Dynamic Content properties <get Dynamic Content properties>`.

.. vale off

Edit batch Dynamic Content
**************************

.. vale on

Edits multiple Dynamic Content items in a single request. Like :ref:`Edit Dynamic Content <edit Dynamic Content>`, this operation supports ``PUT`` or ``PATCH``.

.. code-block:: php

   <?php

   $data = [
       [
           'id'      => 3,
           'content' => '<p>Free shipping on all orders to Germany and Austria.</p>',
       ],
       [
           'id'          => 4,
           'publishDown' => '2026-12-31 23:59',
       ],
   ];

   // Set to true to create new Dynamic Content items for IDs that aren't found
   $createIfNotFound = false;

   $dynamicContents = $dynamicContentApi->editBatch($data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /dynamiccontents/batch/edit``: updates existing Dynamic Content items or creates new ones when an ID doesn't exist.
* ``PATCH /dynamiccontents/batch/edit``: updates existing Dynamic Content items. The request fails for each ID that doesn't exist.

**Required permission:** ``dynamiccontent:dynamiccontents:editown`` or ``dynamiccontent:dynamiccontents:editother``, depending on who created each item. When ``PUT`` creates a new item, the request also requires ``dynamiccontent:dynamiccontents:create``.

POST parameters
---------------

Pass an array of Dynamic Content objects. Each object requires an ``id`` and accepts the same parameters as those described in :ref:`Create Dynamic Content <create Dynamic Content POST parameters>`.

Response
========

* Returns ``200 OK`` when the request completes. The ``statusCodes`` array holds the result for each Dynamic Content item, in the order of the request.
* Each status code is ``200`` for an updated item, ``201`` for an item that ``PUT`` created, or ``404`` for an ID that ``PATCH`` didn't find.

The response contains a ``dynamicContents`` array of Dynamic Content objects similar to :ref:`Get Dynamic Content <get Dynamic Content response>` and a ``statusCodes`` array. When any item in the batch fails, it also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Dynamic Content properties <get Dynamic Content properties>`.

.. vale off

Delete Dynamic Content
**********************

.. vale on

Deletes a Dynamic Content item.

.. code-block:: php

   <?php

   $dynamicContent = $dynamicContentApi->delete($id);

.. vale off

HTTP request
============

.. vale on

``DELETE /dynamiccontents/ID/delete``

**Required permission:** ``dynamiccontent:dynamiccontents:deleteown`` for Dynamic Content that you created, or ``dynamiccontent:dynamiccontents:deleteother`` for Dynamic Content that other Users created.

Response
========

* Returns ``200 OK`` when the request successfully deletes the Dynamic Content.
* Returns ``404 Not Found`` when the Dynamic Content ID doesn't exist.

The response is a JSON object containing the data of the deleted Dynamic Content, similar to :ref:`Get Dynamic Content <get Dynamic Content response>`.

Properties
----------

Refer to :ref:`Dynamic Content properties <get Dynamic Content properties>`.

.. vale off

Delete batch Dynamic Content
****************************

.. vale on

Deletes multiple Dynamic Content items in a single request.

.. code-block:: php

   <?php

   $ids             = [3, 4];
   $dynamicContents = $dynamicContentApi->deleteBatch($ids);

.. vale off

HTTP request
============

.. vale on

``DELETE /dynamiccontents/batch/delete?ids=3,4``

**Required permission:** ``dynamiccontent:dynamiccontents:deleteown`` or ``dynamiccontent:dynamiccontents:deleteother``, depending on who created each item.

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

       Comma-separated list of the IDs of the Dynamic Content items to delete

Response
========

* Returns ``200 OK`` when the request completes.

The response contains a ``dynamicContents`` array with the data of the deleted Dynamic Content items, similar to :ref:`Get Dynamic Content <get Dynamic Content response>`. When the request can't delete an item, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Dynamic Content properties <get Dynamic Content properties>`.
