.. vale off

Point Actions
#############

.. vale on

Use this endpoint to manipulate and obtain details on Mautic's Point Actions. A Point Action changes a Contact's Points when the Contact performs an action, such as opening an Email or submitting a Form.

.. vale off

Permissions
***********

.. vale on

The Point Actions API uses the ``point:points`` permission set. Each endpoint requires the permission listed in its section.

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Permission
     - Description
   * - ``point:points:view``
     - View Point Actions and the available Point Action types
   * - ``point:points:create``
     - Create new Point Actions
   * - ``point:points:edit``
     - Edit Point Actions
   * - ``point:points:delete``
     - Delete Point Actions
   * - ``point:points:publish``
     - Set ``isPublished``, ``publishUp``, and ``publishDown`` in a create or edit request
   * - ``point:points:full``
     - Full access to all Point Action operations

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
   $pointApi = $api->newApi("points", $auth, $apiUrl);

.. vale off

Get Point Action
****************

.. vale on

Retrieves an individual Point Action.

.. code-block:: php

   <?php

   //...
   $point = $pointApi->get($id);

.. vale off

HTTP request
============

.. vale on

``GET /points/ID``

**Required permission:** ``point:points:view``

.. _get Point Action response:

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Point Action.
* Returns ``404 Not Found`` when the Point Action ID doesn't exist.

.. code-block:: json

   {
       "point": {
           "isPublished": true,
           "dateAdded": "2026-11-18T09:12:45+00:00",
           "dateModified": "2026-11-18T09:20:03+00:00",
           "createdBy": 1,
           "createdByUser": "Admin Mautic",
           "modifiedBy": 1,
           "modifiedByUser": "Admin Mautic",
           "id": 1,
           "name": "Opens the welcome Email",
           "category": {
               "createdByUser": "Admin Mautic",
               "modifiedByUser": null,
               "id": 4,
               "title": "Engagement",
               "alias": "engagement",
               "description": null,
               "color": null,
               "bundle": "point"
           },
           "type": "email.open",
           "description": null,
           "publishUp": null,
           "publishDown": null,
           "delta": 10,
           "properties": {
               "emails": [
                   3
               ]
           },
           "repeatable": false,
           "projects": []
       }
   }

.. _get Point Action properties:

.. vale off

Point Action properties
-----------------------

.. vale on

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``isPublished``
     - boolean
     - Point Action publication status. Mautic changes Points only for Point Actions whose ``isPublished`` value is ``true``
   * - ``dateAdded``
     - datetime
     - Point Action record creation date and time
   * - ``dateModified``
     - datetime/null
     - Point Action record last modification date and time
   * - ``createdBy``
     - integer
     - ID of the User who created the Point Action
   * - ``createdByUser``
     - string
     - Name of the User who created the Point Action
   * - ``modifiedBy``
     - integer/null
     - ID of the User who last modified the Point Action
   * - ``modifiedByUser``
     - string/null
     - Name of the User who last modified the Point Action
   * - ``id``
     - integer
     - **Read-only.** ID of the Point Action
   * - ``name``
     - string
     - Name of the Point Action
   * - ``category``
     - object/null
     - The Category assigned to the Point Action. ``null`` when the Point Action has no Category
   * - ``type``
     - string
     - The action the Contact performs, such as ``email.open`` or ``form.submit``. Refer to :ref:`Get Point Action types <get Point Action types>` for the available types
   * - ``description``
     - string/null
     - Description of the Point Action
   * - ``publishUp``
     - datetime/null
     - Activation date and time for the Point Action
   * - ``publishDown``
     - datetime/null
     - Deactivation date and time for the Point Action
   * - ``delta``
     - integer
     - Number of Points the Point Action adds to the Contact's Points. A negative number subtracts Points
   * - ``properties``
     - object/array
     - Settings for the Point Action's type, such as the Emails that count for ``email.open``. Refer to :ref:`Point Action type properties <Point Action type properties>`. The value is an empty array ``[]`` when the Point Action has no settings
   * - ``repeatable``
     - boolean
     - Repeat status - ``true`` changes the Contact's Points each time the Contact performs the action. ``false`` changes them only the first time
   * - ``projects``
     - array
     - Projects linked to the Point Action, each with its ``id`` and ``name``

.. vale off

List Point Actions
******************

.. vale on

Retrieves a list of Point Actions.

.. code-block:: php

   <?php

   //...
   $points = $pointApi->getList($searchFilter, $start, $limit, $orderBy, $orderByDir, $publishedOnly, $minimal);

.. vale off

HTTP request
============

.. vale on

``GET /points``

**Required permission:** ``point:points:view``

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
     - String or search command to filter Point Actions, such as ``is:published`` or ``category:{category alias}``. A search string without a command matches the ``name`` and ``description`` of the Point Action
   * - ``start``
     - integer
     - Starting row for the returned Point Actions - defaults to 0
   * - ``limit``
     - integer
     - Maximum number of Point Actions to return - defaults to the list limit set in Mautic's Configuration
   * - ``orderBy``
     - string
     - Property to sort by, such as ``name``, ``delta``, or ``dateAdded``
   * - ``orderByDir``
     - string
     - Order direction - ``asc`` or ``desc``
   * - ``published``
     - boolean
     - Returns only Point Actions whose ``isPublished`` value is ``true``
   * - ``minimal``
     - boolean
     - Returns each Point Action without its ``publishUp``, ``publishDown``, ``delta``, ``properties``, ``repeatable``, and ``projects`` properties

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Point Actions list.

.. code-block:: json

   {
       "total": 2,
       "points": [
           {
               "isPublished": true,
               "dateAdded": "2026-11-18T09:12:45+00:00",
               "dateModified": "2026-11-18T09:20:03+00:00",
               "createdBy": 1,
               "createdByUser": "Admin Mautic",
               "modifiedBy": 1,
               "modifiedByUser": "Admin Mautic",
               "id": 1,
               "name": "Opens the welcome Email",
               "category": null,
               "type": "email.open",
               "description": null,
               "publishUp": null,
               "publishDown": null,
               "delta": 10,
               "properties": {
                   "emails": [
                       3
                   ]
               },
               "repeatable": false,
               "projects": []
           },
           {
               "isPublished": true,
               "dateAdded": "2026-11-18T09:15:10+00:00",
               "dateModified": "2026-11-18T09:15:10+00:00",
               "createdBy": 1,
               "createdByUser": "Admin Mautic",
               "modifiedBy": 1,
               "modifiedByUser": "Admin Mautic",
               "id": 2,
               "name": "Submits the demo request Form",
               "category": null,
               "type": "form.submit",
               "description": "Scores demo requests",
               "publishUp": null,
               "publishDown": null,
               "delta": 25,
               "properties": {
                   "forms": [
                       2
                   ]
               },
               "repeatable": false,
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
     - Total count of Point Actions that match the request
   * - ``points``
     - array
     - List of Point Actions

For the other properties, refer to :ref:`Point Action properties <get Point Action properties>`.

.. vale off

Create Point Action
*******************

.. vale on

Creates a new Point Action.

.. code-block:: php

   <?php

   $data = [
       'name'        => 'Opens the welcome Email', // Required
       'type'        => 'email.open',              // Required
       'delta'       => 10,
       'description' => 'Scores Contacts who open the welcome Email',
       'repeatable'  => false,
   ];

   $point = $pointApi->create($data);

.. vale off

HTTP request
============

.. vale on

``POST /points/new``

**Required permission:** ``point:points:create``

.. _create Point Action POST parameters:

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

       Name of the Point Action
   * - ``type``
     - string
     - **Required.**

       The action the Contact performs. Must be one of the types that :ref:`Get Point Action types <get Point Action types>` returns
   * - ``delta``
     - integer
     - Number of Points to add to the Contact's Points. Use a negative number to subtract Points. Must be between -2147483648 and 2147483647. Defaults to ``0``
   * - ``description``
     - string
     - Description of the Point Action
   * - ``repeatable``
     - boolean
     - Repeat status - set to ``true`` to change the Contact's Points each time the Contact performs the action. Defaults to ``false``
   * - ``isPublished``
     - boolean
     - Point Action publication status. Defaults to ``true``
   * - ``publishUp``
     - datetime
     - Activation date and time for the Point Action
   * - ``publishDown``
     - datetime
     - Deactivation date and time for the Point Action
   * - ``category``
     - integer
     - ID of the Category to assign to the Point Action
   * - ``group``
     - integer
     - ID of the Point Group whose Points the Point Action changes. When you leave it out, the Point Action changes the Contact's main Points. Responses don't include this value
   * - ``projects``
     - array
     - IDs of the Projects to link to the Point Action

.. note::

   Mautic ignores ``properties`` in a create request, because it reads them using the type that the Point Action already has. To set ``properties``, create the Point Action, then send them in an :ref:`Edit Point Action <edit Point Action>` request.

Without the ``point:points:publish`` permission, Mautic sets ``isPublished`` to ``false`` and ignores ``publishUp`` and ``publishDown``.

Response
========

* Returns ``201 Created`` when the request successfully creates a Point Action.
* Returns ``400 Bad Request`` when ``name`` or ``type`` is missing, or when ``type`` isn't an available Point Action type.

The response is a JSON object similar to :ref:`Get Point Action <get Point Action response>`.

Properties
----------

Refer to :ref:`Point Action properties <get Point Action properties>`.

.. vale off

Create batch Point Actions
**************************

.. vale on

Creates multiple Point Actions in a single request.

.. code-block:: php

   <?php

   $data = [
       [
           'name'  => 'Opens the welcome Email',
           'type'  => 'email.open',
           'delta' => 10,
       ],
       [
           'name'  => 'Submits the demo request Form',
           'type'  => 'form.submit',
           'delta' => 25,
       ],
   ];

   $points = $pointApi->createBatch($data);

.. vale off

HTTP request
============

.. vale on

``POST /points/batch/new``

**Required permission:** ``point:points:create``

POST parameters
---------------

Pass an array of Point Action objects. Each Point Action object accepts the same parameters as those described in :ref:`Create Point Action <create Point Action POST parameters>`. Mautic creates a new Point Action for every object, even when the object includes an ``id``.

Response
========

* Returns ``201 Created`` when the request completes. The ``statusCodes`` array holds the result for each Point Action, in the order of the request.
* Each status code is ``201`` for a created Point Action, or an error code, such as ``400``, for a Point Action that Mautic couldn't create.

The response contains a ``points`` array of Point Action objects similar to :ref:`Get Point Action <get Point Action response>` and a ``statusCodes`` array. When any Point Action in the batch fails, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Point Action properties <get Point Action properties>`.

.. vale off

.. _edit Point Action:

Edit Point Action
*****************

.. vale on

Edits a Point Action.

This operation supports ``PUT`` or ``PATCH`` depending on the desired behavior:

* ``PUT``: **full replacement**. The request creates a new Point Action if the ID is missing. The new Point Action gets the next available ID, not the ID in the URL. If the ID exists, the request clears all existing data and replaces it with the provided values. Fields you leave out of the request reset - for example, ``description`` and ``category`` become ``null`` and ``delta`` becomes ``0``.
* ``PATCH``: **partial update**. The request only updates field values based on the request data. The request fails when the Point Action ID doesn't exist.

.. code-block:: php

   <?php

   $id   = 1;
   $data = [
       'delta'      => 15,
       'properties' => [
           'emails' => [3, 5],
       ],
   ];

   // Set to true to create a new Point Action if ID 1 isn't found
   $createIfNotFound = false;

   $point = $pointApi->edit($id, $data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /points/ID/edit``: updates an existing Point Action or creates a new one when the ID doesn't exist.
* ``PATCH /points/ID/edit``: updates an existing Point Action. The request fails when the ID doesn't exist.

**Required permission:** ``point:points:edit``. When ``PUT`` creates a new Point Action, the request also requires ``point:points:create``.

POST parameters
---------------

Accepts the same parameters as those described in :ref:`Create Point Action <create Point Action POST parameters>`, plus ``properties``. All parameters are optional for ``PATCH``. A ``PUT`` request must include ``name`` and ``type``.

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``properties``
     - object
     - Settings for the Point Action's type. The keys depend on the type the Point Action already has - refer to :ref:`Point Action type properties <Point Action type properties>`

Mautic reads ``properties`` using the type that the Point Action has before the request, so a ``PUT`` request that creates a Point Action ignores them. To change both ``type`` and ``properties``, send ``type`` in one edit request, then send the new ``properties`` in a second request.

Without the ``point:points:publish`` permission, Mautic ignores ``isPublished``, ``publishUp``, and ``publishDown`` in an edit request.

Response
========

* ``PUT``: returns ``200 OK`` when the request successfully updates the Point Action or ``201 Created`` when the request creates a Point Action.
* ``PATCH``: returns ``200 OK`` when the request successfully updates the Point Action or ``404 Not Found`` error when the Point Action ID doesn't exist.

The response is a JSON object similar to :ref:`Get Point Action <get Point Action response>`.

Properties
----------

Refer to :ref:`Point Action properties <get Point Action properties>`.

.. vale off

Edit batch Point Actions
************************

.. vale on

Edits multiple Point Actions in a single request. Like :ref:`Edit Point Action <edit Point Action>`, this operation supports ``PUT`` or ``PATCH``.

.. code-block:: php

   <?php

   $data = [
       [
           'id'    => 1,
           'delta' => 15,
       ],
       [
           'id'         => 2,
           'repeatable' => true,
       ],
   ];

   // Set to true to create new Point Actions for IDs that aren't found
   $createIfNotFound = false;

   $points = $pointApi->editBatch($data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /points/batch/edit``: updates existing Point Actions or creates new ones when an ID doesn't exist.
* ``PATCH /points/batch/edit``: updates existing Point Actions. The request fails for each ID that doesn't exist.

**Required permission:** ``point:points:edit``. When ``PUT`` creates a new Point Action, the request also requires ``point:points:create``.

POST parameters
---------------

Pass an array of Point Action objects. Each Point Action object requires an ``id`` and accepts the same parameters as those described in :ref:`Edit Point Action <edit Point Action>`.

Response
========

* Returns ``200 OK`` when the request completes. The ``statusCodes`` array holds the result for each Point Action, in the order of the request.
* Each status code is ``200`` for an updated Point Action, ``201`` for a Point Action that ``PUT`` created, or ``404`` for an ID that ``PATCH`` didn't find.

The response contains a ``points`` array of Point Action objects similar to :ref:`Get Point Action <get Point Action response>` and a ``statusCodes`` array. When any Point Action in the batch fails, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Point Action properties <get Point Action properties>`.

.. vale off

Delete Point Action
*******************

.. vale on

Deletes a Point Action.

.. code-block:: php

   <?php

   $point = $pointApi->delete($id);

.. vale off

HTTP request
============

.. vale on

``DELETE /points/ID/delete``

**Required permission:** ``point:points:delete``

Response
========

* Returns ``200 OK`` when the request successfully deletes the Point Action.
* Returns ``404 Not Found`` when the Point Action ID doesn't exist.

The response is a JSON object containing the data of the deleted Point Action, similar to :ref:`Get Point Action <get Point Action response>`. The ``id`` in the response is ``null`` because the Point Action no longer exists.

Properties
----------

Refer to :ref:`Point Action properties <get Point Action properties>`.

.. vale off

Delete batch Point Actions
**************************

.. vale on

Deletes multiple Point Actions in a single request.

.. code-block:: php

   <?php

   $ids    = [1, 2];
   $points = $pointApi->deleteBatch($ids);

.. vale off

HTTP request
============

.. vale on

``DELETE /points/batch/delete?ids=1,2``

**Required permission:** ``point:points:delete``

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

       Comma-separated list of the IDs of the Point Actions to delete

Response
========

* Returns ``200 OK`` when the request completes.

The response contains a ``points`` array with the data of the deleted Point Actions, similar to :ref:`Get Point Action <get Point Action response>`. When the request can't delete a Point Action, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Point Action properties <get Point Action properties>`.

.. vale off

.. _get Point Action types:

Get Point Action types
**********************

.. vale on

Retrieves the Point Action types available in your Mautic instance. Use these values for the ``type`` property. Plugins can register more types - refer to :doc:`/plugin_extensions/points`.

.. code-block:: php

   <?php

   $types = $pointApi->getPointActionTypes();

.. vale off

HTTP request
============

.. vale on

``GET /points/actions/types``

**Required permission:** ``point:points:view``

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Point Action types.

.. code-block:: json

   {
       "pointActionTypes": {
           "asset.download": "Downloads an asset",
           "email.send": "Is sent an email",
           "email.open": "Opens an email",
           "form.submit": "Submits a form",
           "page.hit": "Visits a landing page",
           "url.hit": "Visits specific URL"
       }
   }

Properties
----------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``pointActionTypes``
     - object
     - Available Point Action types. Each key is a type, such as ``email.open``, and each value is the type's label in the Mautic interface

.. _Point Action type properties:

.. vale off

Point Action type properties
----------------------------

.. vale on

The ``properties`` object of a Point Action holds the settings for its type. The types in a standard Mautic installation use these keys:

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Type
     - Key
     - Description
   * - ``asset.download``
     - ``assets``
     - IDs of the Assets that count
   * - ``email.open``, ``email.send``
     - ``emails``
     - IDs of the Emails that count
   * - ``form.submit``
     - ``forms``
     - IDs of the Forms that count
   * - ``page.hit``
     - ``pages``
     - IDs of the Landing Pages that count. When empty, any Landing Page counts
   * - ``url.hit``
     - ``page_url``, ``page_hits``
     - URL that the Contact visits, which can include the ``*`` wildcard, and the minimum number of visits before the Contact's Points change
